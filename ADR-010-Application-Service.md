# ADR 010: Camada de Aplicação, Unit of Work e OpenAPI

* **Status:** Aceito
* **Data:** 08/02/2026
* **Contexto:**
    1. Precisamos expor a lógica de reserva via API. Acoplar o Controller ao Repositório viola o SRP.
    2. Necessidade de documentação interativa para a API. O padrão antigo (Swashbuckle) não é mais o nativo no .NET 9.

## Decisão
1. **Application Layer:** Criaremos um projeto `ContosoStock.Application` isolado usando o padrão **Handler** para cada caso de uso.
2. **Transação:** O controle de commit será feito via padrão **Unit of Work**, garantindo atomicidade.
3. **Documentação:** Utilizaremos a biblioteca nativa `Microsoft.AspNetCore.OpenApi` combinada com **Scalar UI** para interface visual.

## Consequências
* **Positivas:**
    * Controllers ficam "magros" (apenas traduzem HTTP).
    * Isolamento total do Domínio.
    * Interface de documentação (Scalar) mais moderna e performática que o Swagger UI antigo.

<spam></spam>

* **Negativas:**
    * Aumento no número de classes (DTOs, Commands, Handlers).
    * Necessidade de mapeamento de objetos (boilerplate).