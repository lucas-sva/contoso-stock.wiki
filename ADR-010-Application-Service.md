## **Camada de Aplicação e Unit of Work**

* **Status:** Aceito
* **Data:** 08/02/2026
* **Contexto:** Precisamos expor a lógica de reserva via API. Chamar o repositório diretamente no Controller viola o SRP e espalha lógica de transação.

## Decisão

Criaremos um projeto `ContosoStock.Application` isolado. Utilizaremos o padrão **Handler/Service** para cada caso de uso (ex: `ReserveStock`). O controle de transação (Commit) será responsabilidade desta camada, utilizando a abstração de **Unit of Work**.

## Consequências

* **Positivas:**
   * Controllers ficam "magros" (apenas recebem HTTP e devolvem HTTP).
   * Domínio permanece agnóstico de transações de banco.
   * Facilidade de testar o fluxo completo sem depender do framework ASP.NET.

<spam></spam>

* **Negativas:**
   * Aumento no número de classes (DTOs, Commands, Handlers).
   * Necessidade de mapeamento de objetos (boilerplate).

