# Uso do Padrão Repository para Persistência**

* **Status:** Aceito
* **Data:** 06/02/2026
* **Contexto:** O Agregado `StockLot` precisa ter seu estado persistido. Acoplar lógica de banco de dados (EF Core/SQL) diretamente no Domínio dificultaria a manutenção, os testes e futuras migrações tecnológicas.

## Decisão

Decidimos utilizar o padrão **Repository**. Definiremos interfaces no Domínio que operam exclusivamente sobre o Aggregate Root. A implementação técnica será isolada no projeto de Infraestrutura. Não utilizaremos repositórios para entidades que não sejam raízes de agregados.

## Consequências

* **Positivas:**
   * Desacoplamento total entre lógica de negócio e banco de dados;
   * Facilidade de mockar a persistência em testes de integração;
   * Centralização do acesso aos dados, evitando duplicação de queries.

<spam></spam>

* **Negativas:** 
   * Introdução de uma camada adicional de abstração (mapeamento);
   * Possível overhead de performance se o mapeamento entre Agregado e Tabela for muito complexo.