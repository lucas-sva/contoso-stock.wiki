# CQRS (Command Query Responsibility Segregation)

CQRS, apresentado no capítulo 11, é um padrão arquitetural que separa os modelos de leitura e escrita.

## O Problema do Modelo Único

O `StockLot` foi desenhado para proteger invariantes (regras de negócio). Ele é complexo e custoso para instanciar. Usá-lo para montar uma tabela na tela do usuário é um desperdício de recursos.

## A Solução

* **Write Stack (Comandos):** Continua usando Repositories, EF Core e Domain Models. Foco em Consistência.
* **Read Stack (Queries):** Usa SQL direto (Dapper) retornando DTOs planos (View Models). Foco em Performance.

## Como implementamos (O Motor)

Utilizamos a biblioteca **MediatR** na camada de *Application*. 
* **Para Escrita:** Criamos classes `Command` (ex: `ReserveStockCommand`) que encapsulam a intenção do usuário.
* **Para Leitura:** Criamos classes `Query` (ex: `GetStockBySkuQuery`) que encapsulam os filtros de busca.
O MediatR se encarrega de rotear essas mensagens para os Handlers corretos, mantendo os Controllers da API completamente vazios e burros.
