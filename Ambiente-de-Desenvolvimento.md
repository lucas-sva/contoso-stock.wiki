# Ambiente de Desenvolvimento

Para garantir a reprodutibilidade ("Na minha máquina roda"), utilizamos **Dev Containers**.

## Stack Tecnológica
* **Runtime:** .NET 10 (Preview/RC)
* **Banco de Dados:** PostgreSQL 15 (Containerizado)
* **IDE Suportada:** VS Code, Rider ou Visual Studio com suporte a container.

## Estrutura do Docker
O ambiente é orquestrado via `docker-compose`, subindo dois serviços na mesma rede interna:
1.  `app`: O container de desenvolvimento onde o SDK e o código fonte residem.
2.  `db`: O container do PostgreSQL.

## Comandos Úteis

### Rodar Testes
```bash
# Roda todos os testes (Unitários e Integração)
dotnet test

```

### Rodar a API

```bash
dotnet run --project src/ContosoStock.Api

```