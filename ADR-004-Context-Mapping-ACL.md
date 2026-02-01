# ADR 004: Implementação de Camada Anticorrupção (ACL)

* **Status:** Aceito
* **Data:** 02/02/2026
* **Contexto:** Com a separação dos contextos de Sales e Fulfillment (Cap 3), surgiu a necessidade de integração. O modelo de Sales é focado em campanhas e comissões, o que é irrelevante para a Logística.

## Decisão
Decidimos utilizar o padrão **Anticorruption Layer (ACL)** para a comunicação. Criamos a interface `ISalesIntegration` dentro do domínio de Fulfillment para atuar como um Gateway de tradução.

## Consequências
* **Positivas:**
    * Isolamento do modelo de Logística contra mudanças em Vendas;
    * Autonomia de design para ambos os times;
    * Facilidade em criar Mocks para testes unitários.

<spam></spam>
* **Negativas:** 
    * Pequeno overhead na criação de objetos de tradução entre as camadas.