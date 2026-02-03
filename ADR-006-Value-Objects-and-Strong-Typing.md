# ADR 006: Adoção de Value Objects e Identificadores Fortes

* **Status:** Aceito
* **Data:** 03/02/2026
* **Contexto:** O uso de tipos primitivos (string, int) para representar conceitos de negócio como SKUs e CEPs permitia a passagem acidental de valores incorretos entre métodos e a criação de objetos em estados inválidos.

## Decisão
Decidimos implementar Value Objects imutáveis para `Sku` e `ZipCode`. Além disso, padronizamos o uso de `Guid` para identificadores únicos em vez de strings genéricas.

## Consequências
* **Positivas:** 
    * Erros de inversão de parâmetros são detectados em tempo de compilação.
    * As regras de validação (ex: formato de SKU) ficam centralizadas no próprio tipo.
    * Garantia de que um objeto de domínio só existe se for válido.

<spam></spam>
* **Negativas:**
    * Ligeiro aumento na verbosidade do código ao instanciar objetos.
    * Necessidade de adaptadores para serialização/persistência no futuro.