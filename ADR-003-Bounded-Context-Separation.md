# ADR 003: Separação de Contextos Delimitados (Fulfillment e Sales)

* **Status:** Aceito
* **Data:** 01/02/2026
* **Contexto:** Identificamos que o termo "Lote" possui significados conflitantes entre os departamentos de Logística e Vendas, gerando ambiguidade no modelo de domínio.

## Decisão

Decidimos implementar **Bounded Contexts** distintos. Cada contexto terá seu próprio subdiretório e modelos específicos, evitando a criação de entidades compartilhadas (Shared Kernel) desnecessariamente.

## Consequências

* **Positivas:**
*  * Modelos mais simples e focados no problema de cada área.
*  * Independência para evoluir regras de vendas sem quebrar a logística.
*  * Linguagem Ubíqua preservada dentro de cada fronteira.


* **Negativas:**
*  * Pequena duplicação de dados (ID do produto existirá em ambos os contextos).
*  * Necessidade de integração futura para sincronizar a "venda" com a "reserva".
