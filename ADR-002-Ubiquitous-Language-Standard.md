# ADR 002: Adoção da Linguagem Ubíqua no Domínio

* **Status:** Aceito
* **Data:** 01/02/2026
* **Contexto:** Após o briefing com o Especialista de Negócio (Diretor de Operações), ficou claro que termos como `Warehouse` e `Product` eram genéricos demais e não representavam os processos reais da **Contoso Stock**.

## Decisão

Decidimos refatorar o Core Domain para utilizar estritamente os termos da operação:

1. `Warehouse` torna-se `DistributionCenter` (ou CD).
2. `Product` (no contexto de estoque) torna-se `StockLot` (Lote).
3. `DetermineBest` torna-se `Allocate` (Alocação).

## Consequências

* **Positivas:**
*  * Alinhamento total entre a fala do especialista e o código.
*  * Redução drástica de erros de interpretação em novas funcionalidades.
*  * O código passa a ser a documentação viva do negócio.


* **Negativas:**
*  * Esforço imediato de refatoração de código e atualização de testes existentes.
