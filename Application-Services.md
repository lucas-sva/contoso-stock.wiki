# Application Services

Como mostrado no cap 10 do livro, a Camada de Aplicação (App Layer) atua como a fronteira transacional da aplicação. Ela não contém regras de negócio ("Logística"), mas contém regras de orquestração ("Passo a passo da operação").

## Responsabilidades

1. **Orquestração:** Carregar Agregados do Repositório -> Chamar método do Domínio -> Salvar alterações.
2. **Conversão:** Transformar DTOs (Data Transfer Objects) em Value Objects e vice-versa.
3. **Transação:** Garantir que todas as mudanças em um caso de uso sejam commitadas atomicamente (Unit of Work).

## Fluxo de Controle

`API (Controller)` -> `Application Service (Handler)` -> `Domain Model` -> `Infrastructure (Persistência)`
