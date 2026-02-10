## **ADR 011: Adoção de CQRS e Dapper para Leituras**

* **Status:** Aceito
* **Data:** 10/02/2026
* **Contexto:** Relatórios e listagens estavam performando mal ao carregar Agregados completos via EF Core.

## Decisão: 
Adotaremos **CQRS**. Para a pilha de leitura, utilizaremos **Dapper** (Micro-ORM) executando SQL puro contra a base de leitura. O Domínio (Write Model) permanece inalterado.

## Consequências:

* **Positivas:** 
   * Performance drástica em leituras
   * flexibilidade para criar DTOs específicos para cada tela.

<spam></spam>

* **Negativas:**
   * Necessidade de manter consultas SQL manuais (maior risco de erro de sintaxe se o schema mudar).
