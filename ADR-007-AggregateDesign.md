# ADR 007: Definição de Agregados e Consistência Transacional

* **Status:** Aceito
* **Data:** 04/02/2026
* **Contexto:** Em um sistema de alta concorrência, múltiplas reservas podem ocorrer simultaneamente para o mesmo lote, gerando risco de estoque negativo.

## Decisão
Definimos o `StockLot` como um **Aggregate Root**. Ele detém a responsabilidade total sobre a regra de saldo (invariante). Para suportar concorrência sem sacrificar performance com travas de banco (locks), adotamos o padrão **Optimistic Concurrency Control** através de um campo `Version`.

## Consequências
* **Positivas:** 
    * Garantia de integridade atômica nas reservas.
    * Alta performance em ambientes distribuídos.
    * Detecção clara de conflitos de estado.

<spam></spam>
* **Negativas:** 
   * A camada de aplicação deve estar preparada para tratar exceções de concorrência e, se necessário, realizar novas tentativas (retries).
   * Introduz a necessidade de tratativa de erros complexa no AllocationService para garantir que o estado do Agregado reflita a realidade caso integrações externas falhem (Ações Compensatórias).