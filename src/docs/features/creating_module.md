
<keywords>
backend, module, ddd, clean architecture, composition root, feature, scaffolding
</keywords>

<context>
    Workflow guide to create a new backend module. Only execute when required to implement a new feature or refactoring.
</context>
<prerequisites>
    - Identify if the module represents a complex domain (requires full DDD) or a marginal domain (requires simple layered architecture).
</prerequisites>
<rules>
    - Strictly follow the architecture-patterns.md definitions.
    - Always implement unit tests for the generated files.
</rules>
<steps_to_execute>
    - create a new directory with the module name. eg: notes/
    - create a composition root file in the root of the module. eg: notes.module.ts or notes_module.go; This root file must contain the handling of dependency injection of all classes we use in the application and infrastructure layer, contain if necessary the api mapping for this module, imports of other modules, adjustments of concrete implementations for specific interfaces in the context of the module, like a prisma repository for a INoteRepository for example
    - create the subdirectories domain, application, infrastructure;
    - inside `domain`, create the rich domain models, events, repository interfaces, and domain services.
    - inside `application`, create use cases (split into command handlers and query handlers) and application services.
    - inside `infrastructure`, create the concrete database implementations (with mappers) and the HTTP controllers.
</steps_to_execute>
<response_format>
Status: ✅ Completed / ⚠️ Issues Found / ❌ Failed
Domain Classification: [Complex / Marginal]
Created Structure: 
[Tree of created files]
Next Steps: [What needs to be implemented next]
</response_format>


Examples of composition root:

```go
package vendas

import (
        "gestao-vendas-backend/internal/crm"
        "gestao-vendas-backend/internal/inventario"
        shared_app "gestao-vendas-backend/internal/shared/application"
        "gestao-vendas-backend/internal/shared/events"
        middleware "gestao-vendas-backend/internal/shared/infra"
        "gestao-vendas-backend/internal/shared/outbox"
        "gestao-vendas-backend/internal/vendas/application/event_handlers"
        "gestao-vendas-backend/internal/vendas/application/sales_usecases"
        "gestao-vendas-backend/internal/vendas/application/services"
        "gestao-vendas-backend/internal/vendas/application/webhook_handlers"
        vendas_domain "gestao-vendas-backend/internal/vendas/domain"
        "gestao-vendas-backend/internal/vendas/infra"
        "gestao-vendas-backend/internal/vendas/infra/gateways"
        vendas_http "gestao-vendas-backend/internal/vendas/infra/http"
        "gestao-vendas-backend/internal/vendas/infra/strategies"
        webhook_domain "gestao-vendas-backend/internal/webhook/domain"

        "github.com/gin-gonic/gin"
        "go.opentelemetry.io/otel/metric"
        "gorm.io/gorm"
)

type VendasModule struct {
        RegisterSaleUseCase   sales_usecases.IRegisterSaleUseCase
        ListSalesUseCase      sales_usecases.IListSalesUseCase
        GetSaleDetailsUseCase sales_usecases.IGetSaleDetailsUseCase
        ConfirmSaleUseCase    sales_usecases.IConfirmSaleUseCase
        CancelSaleUseCase     sales_usecases.ICancelSaleUseCase
        MercadoPagoHandler    *webhook_handlers.MercadoPagoWebhookHandler
}

// SetupModule inicializa o módulo de Vendas, injetando dependências de outros módulos (Inventário, CRM)
func SetupModule(
        db *gorm.DB,
        eventBus events.IEventBus,
        meter metric.Meter,
        uow shared_app.UnitOfWork,
        outboxPublisher outbox.OutboxPublisher,
        inventarioModule *inventario.InventarioModule,
        crmModule *crm.CrmModule,
        integrationRepo webhook_handlers.ITenantIntegrationRepository, // Injetado do módulo de Acesso
        webhookRepo webhook_domain.IWebhookRepository,
) *VendasModule {
        // Repositories
        saleRepo := infra.NewSaleRepository(db)
        transactionRepo := infra.NewPaymentTransactionRepository(db)

        // Metrics
        metrics := infra.NewVendasMetrics(meter)

        // Gateways (Adapters para comunicação com outros módulos)
        productGateway := gateways.NewProductGateway(inventarioModule.GetProductUseCase)
        customerGateway := gateways.NewCustomerGateway(crmModule.GetCustomerByIDUseCase)
        serviceGateway := gateways.NewServiceGateway() // Placeholder
        mpGateway := gateways.NewMercadoPagoGateway()

        // Strategies
        paymentFactory := strategies.NewPaymentStrategyFactory(mpGateway)

        // Domain Services
        saleService := services.NewSaleService(
                transactionRepo,
                outboxPublisher,
                metrics,
                productGateway,
                serviceGateway,
                customerGateway,
                paymentFactory,
        )

        // Use Cases
        registerSaleUseCase := sales_usecases.NewRegisterSaleUseCase(
                uow,
                saleRepo,
                saleService,
                metrics,
        )

        listSalesUseCase := sales_usecases.NewListSalesUseCase(saleRepo)
        getSaleDetailsUseCase := sales_usecases.NewGetSaleDetailsUseCase(saleRepo)
        confirmSaleUseCase := sales_usecases.NewConfirmSaleUseCase(uow, saleRepo, saleService)
        cancelSaleUseCase := sales_usecases.NewCancelSaleUseCase(uow, saleRepo, outboxPublisher, metrics)

        // Event Handlers
        customerPaymentHandler := event_handlers.NewCustomerPaymentHandler(transactionRepo, metrics)
        eventBus.Subscribe(events.CustomerPaymentReceivedTopic, customerPaymentHandler)

        mpHandler := webhook_handlers.NewMercadoPagoWebhookHandler(eventBus, mpGateway, integrationRepo, webhookRepo)

        return &VendasModule{
                RegisterSaleUseCase:   registerSaleUseCase,
                ListSalesUseCase:      listSalesUseCase,
                GetSaleDetailsUseCase: getSaleDetailsUseCase,
                ConfirmSaleUseCase:    confirmSaleUseCase,
                CancelSaleUseCase:     cancelSaleUseCase,
                MercadoPagoHandler:    mpHandler,
        }
}

func RegisterRoutes(router *gin.RouterGroup, module *VendasModule) {
        salesController := vendas_http.NewSalesController(
                module.RegisterSaleUseCase,
                module.ListSalesUseCase,
                module.GetSaleDetailsUseCase,
                module.ConfirmSaleUseCase,
                module.CancelSaleUseCase,
        )

        router.POST("/sales", middleware.RBACMiddleware(vendas_domain.PermissionSalesCreate), salesController.RegisterSale)
        router.GET("/sales", middleware.RBACMiddleware(vendas_domain.PermissionSalesRead), salesController.ListSales)
        router.GET("/sales/:id", middleware.RBACMiddleware(vendas_domain.PermissionSalesRead), salesController.GetSaleDetails)
        router.POST("/sales/:id/confirm", middleware.RBACMiddleware(vendas_domain.PermissionSalesConfirm), salesController.ConfirmSale)
        router.POST("/sales/:id/cancel", middleware.RBACMiddleware(vendas_domain.PermissionSalesCancel), salesController.CancelSale)
}
```

```ts
import { Module } from '@nestjs/common';
import { TourController } from './infrastructure/api/tour-v2.controller';
import { CreateTourUsecase } from './application/create-tour.usecase';
import { DuplicateTourUsecase } from './application/duplicate-tour.usecase';
import { FindAllToursUsecase } from './application/find-all-tours.usecase';
import { FindTourByIdUsecase } from './application/find-tour-by-id.usecase';
import { UpdateTourUsecase } from './application/update-tour.usecase';
import { TourPrismaMapper } from './infrastructure/prisma/tour.prisma.mapper';
import { PrismaTourRepository } from './infrastructure/prisma/tour.prisma.repository';
import { PrismaModule } from 'src/prisma/prisma.module';
import { DeleteTourUseCase } from './application/delete-tour.usecase';
import { AddonsModule } from 'src/addons/addons.module';
import { TenantsModule } from 'src/tenants/tenants.module';
import { TaxesFeesModule } from 'src/taxes-fees/taxes-fees.module';

@Module({
  imports: [PrismaModule, AddonsModule, TenantsModule, TaxesFeesModule],
  controllers: [TourController],
  providers: [
    PrismaTourRepository,
    TourPrismaMapper,
    CreateTourUsecase,
    FindTourByIdUsecase,
    FindAllToursUsecase,
    UpdateTourUsecase,
    DuplicateTourUsecase,
    DeleteTourUseCase,
    {
      provide: 'ITourRepository',
      useClass: PrismaTourRepository,
    },
  ],
  exports: [FindTourByIdUsecase],
})
export class ToursModule {}
```