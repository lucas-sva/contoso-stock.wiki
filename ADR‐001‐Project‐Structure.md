# ADR 001: Estrutura de Pastas Orientada a Subdomínios

* **Status:** Aceito
* **Data:** 01/02/2026
* **Contexto:** Iniciando o projeto Contoso Stock seguindo as orientações do Capítulo 1 do livro "Learning Domain-Driven Design".

## Decisão
Decidimos organizar o projeto de Domínio (`ContosoStock.Domain`) não por tipos técnicos (Interfaces, Services), mas por Subdomínios de negócio.

## Consequências
* **Positivas:** 
* * Isolamento de regras de negócio;
* * Facilidade em identificar o que é Core Domain;
* * Estrutura pronta para futura evolução para Contextos Delimitados (Capítulo 3).
<spam></spam>
* **Negativas:**
* * Requer maior rigor nos Namespaces para evitar dependências circulares entre subdomínios.