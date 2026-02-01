# Architecture Decision Records (ADR)

## ADR 001: Estrutura de Pastas Orientada a Domínio
* **Status:** Aceito
* **Data:** 01-02-26
* **Contexto:** Precisamos organizar o código de forma que os subdomínios fiquem isolados.
* **Decisão:** Usar `src/ContosoStock.Domain/[Subdomain Name]`.
* **Consequência:** Facilita a transição futura para microsserviços, caso necessário.
