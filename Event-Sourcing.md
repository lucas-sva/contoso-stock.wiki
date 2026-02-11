# Event Sourcing

Como detalhado no Capítulo 12 do livro, o Event Sourcing altera fundamentalmente a maneira como o estado do sistema é persistido. Em vez de armazenar o "estado atual" de um objeto, armazenamos a "sequência de eventos" que levaram a esse estado.

## Responsabilidades

1. **Persistência de Fatos:** O banco de dados torna-se um *Append-Only Log* (Livro Razão). Nenhuma informação é sobrescrita ou deletada.
2. **Rehidratação (Replay):** O estado atual de um Agregado é reconstruído em memória lendo todos os seus eventos passados e aplicando-os sequencialmente.
3. **Auditabilidade:** Permite saber exatamente o estado do sistema em qualquer ponto do tempo ("Time Travel").

## Fluxo de Controle

`API` -> `CommandHandler` -> `Aggregate (Gera Evento)` -> `EventStore Repository (Salva Evento)`

## Mudança no Modelo Mental

* **Antes (State-Based):**
  * Tabela `StockLots`: `| Id: 1 | Qty: 40 |`
  * Operação: 
       ```sql
       UPDATE StockLots 
       SET Qty = 35
       WHERE Id = 1
       ```

* **Agora (Event-Sourced):**
  * Tabela `Events`:
    * `| Id: 1 | Event: Created | Qty: 50 |`
    * `| Id: 1 | Event: Reserved | Qty: 10 |`
    * `| Id: 1 | Event: Shipped  | Qty: 05 |`
  * Cálculo: 50 - 10 - 5 = 35.

## Estrutura de Implementação
A infraestrutura agora inclui um `EventStore` (implementado sobre PostgreSQL JSONB) e Projeções para alimentar o modelo de leitura (CQRS).