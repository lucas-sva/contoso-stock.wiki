# Ambiente de Desenvolvimento

Para garantir a reprodutibilidade absoluta ("Na minha máquina roda") e eliminar o atrito de *onboarding* de novos desenvolvedores, a Contoso Stock utiliza **Dev Containers** com suporte avançado a containers aninhados.

<br></br>
## Stack Tecnológica Local
* **Runtime:** .NET 10 (LTS)
* **Banco de Dados Relacional / Event Store:** PostgreSQL 15 (Alpine)
* **Message Broker:** RabbitMQ 3 com Management Plugin
* **IDE Suportada:** VS Code, JetBrains Rider ou Visual Studio (todos com integração a Dev Containers).


<br></br>
## Topologia do Ambiente (Docker Compose)

O ambiente local é orquestrado via `docker-compose.yml` e configurado automaticamente pelo arquivo `devcontainer.json`. Ele sobe três serviços principais em uma rede interna:

1. **`app` (O Dev Container):** Contém o .NET SDK, o código-fonte mapeado via volume e as extensões da IDE. Utilizamos a *feature* **Docker-outside-of-Docker (DooD)**, mapeando o `docker.sock`. Isso permite que você inspecione e gerencie os outros containers diretamente da sua IDE (ex: aba *Services* do Rider) sem sair do container de desenvolvimento.

2. **`db` (PostgreSQL):** Onde residem nossas tabelas de leitura (Projections), a tabela Outbox e o histórico em JSONB (Event Store). Os dados são persistidos via volume local para não serem perdidos entre reinicializações.

3. **`rabbitmq` (Message Broker):** Responsável por rotear os *Integration Events* entre os módulos simulados.

<br></br>
## Acessos e Portas Úteis

Ao rodar o ambiente, o Dev Container expõe (forwarding) as seguintes portas para a sua máquina hospedeira (*Host*):

* **API REST (Swagger/Scalar):** `http://localhost:5000`
* **RabbitMQ Management UI:** `http://localhost:15672` (Usuário: `guest` | Senha: `guest`)
* **Conexão PostgreSQL:** `localhost:5432`

<br></br>
## Comandos Operacionais

### 1. Rodar a Aplicação
```bash
# Inicia a API REST na porta 5000
dotnet run --project src/ContosoStock.Api
```

### 2. Rodar a Suíte de Testes

```bash
# Executa testes unitários (Domínio) e testes de integração com banco real em memória/Testcontainers
dotnet test

```

### 3. Reset do Ambiente (Troubleshooting)

Se o banco de dados local ou as filas do RabbitMQ ficarem com dados corrompidos durante os testes, você pode recriar os serviços de infraestrutura pelo terminal da sua máquina real (fora do dev container):

```bash
docker-compose down -v  # O parâmetro -v deleta os volumes (perde os dados)
docker-compose up -d    # Sobe tudo limpo novamente

```
