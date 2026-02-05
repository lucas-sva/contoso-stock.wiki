## ADR 008: Implementação de Domain Events e Base de Agregados


* **Status:** Aceito
* **Data:** 05/02/2026
* **Contexto:** O aumento da complexidade do domínio de Fulfillment exige que ações secundárias (notificações, auditoria, logística) ocorram após uma reserva. Acoplar essas chamadas ao AllocationService ou ao StockLot viola o SRP e dificulta a manutenção, segundo Vladik.


### Decisão

Adotaremos o padrão **Domain Events**. Criaremos uma classe base `AggregateRoot` em `Shared/BuildingBlocks/Base` para gerenciar uma coleção de eventos. As mudanças de estado significativas no `StockLot` registrarão um evento (ex: `StockReservedEvent`).
## Consequências


### Consequências
* **Positivas:** Desacoplamento entre a lógica de negócio e efeitos colaterais; facilidade em implementar consistência eventual.
* **Negativas:** Adiciona complexidade na infraestrutura, que precisará ler e disparar esses eventos após o commit da transação.
