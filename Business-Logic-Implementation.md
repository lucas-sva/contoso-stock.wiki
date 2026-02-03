# 05. Implementação da Lógica de Negócio

No Design Tático, escolhemos como o código será estruturado para resolver os problemas mapeados na Parte I (cap 1 ao 4 do livro Learning DDD).

## Padrões Adotados na Contoso Stock

### 1. Transaction Script
* **Onde:** Contextos de Suporte (ex: Catalog).
* **Como:** Métodos procedurais que realizam operações simples de CRUD.

### 2. Domain Model (Modelo Rico)
* **Onde:** Contexto de Fulfillment (Core Domain).
* **Como:** Entidades que possuem dados e comportamento. O objeto `StockLot` agora decide se pode ou não ser alocado.



## Por que evitar o Modelo Anêmico?
Modelos anêmicos (apenas propriedades get/set) transformam os serviços em "gerenciadores de dados", violando o princípio do encapsulamento e tornando o sistema frágil a mudanças de regras de negócio.