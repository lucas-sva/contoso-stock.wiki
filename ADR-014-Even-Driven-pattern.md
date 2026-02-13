# ADR-014: Adoção de Mensageria Assíncrona (RabbitMQ) e Outbox Pattern

* **Status:** Aceito
* **Data:** 13-02-2026

## Contexto e Problema

Com a conclusão da RAO no Bounded Context de *Fulfillment*, precisamos comunicar o sucesso da reserva para outros sistemas da empresa. 

A abordagem inicial de realizar chamadas HTTP diretas (RPC) entre os microsserviços apresentou riscos inaceitáveis de acoplamento temporal e falhas em cascata. Precisávamos de um mecanismo que permitisse ao *Fulfillment* operar de forma independente, resiliente e reativa.

## Decisão

1. **Adoção de Comunicação Assíncrona:** Substituímos chamadas RPC por publicação de mensagens em um Message Broker (RabbitMQ).
2. **Diferenciação de Eventos:** Estabelecemos uma distinção clara entre *Domain Events* (usados internamente para Event Sourcing) e *Integration Events* (contratos públicos publicados no broker para consumo externo).
3. **Implementação do Outbox Pattern:** Para evitar o problema de *Dual Write* e garantir a consistência (At-Least-Once delivery), as mensagens destinadas ao RabbitMQ serão primeiramente persistidas em uma tabela `Outbox` no banco de dados do *Fulfillment*, na mesma transação SQL que atualiza as entidades de domínio. Um processo *Relay* (Worker) será responsável por ler o Outbox e publicar no broker.

## Consequências

### Positivas:
* **Desacoplamento Temporal:** O *Fulfillment* não depende mais da disponibilidade dos sistemas de *Vendas* ou *Envios* para completar suas operações.
* **Resiliência Aumentada:** O padrão Outbox garante que nenhuma mensagem de integração seja perdida em caso de falhas de rede ou interrupções do broker.
* **Escalabilidade Reativa:** Permite a implementação de novos consumidores (coreografia) sem necessidade de alterar o código do produtor (*Fulfillment*).

### Negativas:
* **Complexidade Operacional:** Introduz novos componentes na infraestrutura (RabbitMQ, Message Relay Worker) que precisam ser monitorados e mantidos.
* **Consistência Eventual:** Os sistemas consumidores estarão sempre um pouco "atrasados" em relação ao estado real do *Fulfillment*, exigindo que as interfaces de usuário e lógicas de negócio sejam desenhadas para lidar com essa eventualidade.