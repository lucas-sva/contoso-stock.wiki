# ADR 005: Escolha do Padrão Domain Model para Fulfillment

* **Status:** Aceito
* **Data:** 03/02/2026
* **Contexto:** O subdomínio de Fulfillment (Core) exige regras complexas como FEFO (First Expired, First Out) e validação de fragilidade. Modelos anêmicos resultariam em lógica espalhada e difícil de manter.

## Decisão
Decidimos utilizar o padrão **Domain Model** para o contexto de Fulfillment. As entidades deixarão de ser meros sacos de dados e passarão a encapsular o comportamento e as invariantes de negócio. Para contextos de suporte, manteremos o uso de **Transaction Scripts** visando simplicidade.

## Consequências
* **Positivas:**
    * Proteção do estado da entidade; 
    * Lógica centralizada e fácil de testar; 
    * Alinhamento real com o "Modelo Rico" proposto pelo DDD.
* **Negativas:** 
    * Maior complexidade inicial na criação das classes; 
    * Necessidade de mapeamento manual se utilizarmos ORMs futuramente.