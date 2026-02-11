# Arquitetura do Sistema

A Contoso Stock segue o estilo arquitetural **Onion Architecture** (ou Clean Architecture), onde as dependências apontam para dentro, em direção ao Domínio.

## Camadas

### Domain (Core)
* **Responsabilidade:** Contém a lógica de negócios pura, regras invariantes e modelos mentais do problema.
* **Componentes:** Entities, Value Objects, Aggregates, Domain Events, Repository Interfaces (Ports).
* **Dependências:** Nenhuma. Zero referências a banco de dados ou frameworks externos.

### Application (Orquestração)
* **Responsabilidade:** Coordena os casos de uso. Recebe inputs do mundo externo, carrega agregados, executa ações e salva.
* **Padrões:**
    * **CQRS:** Separação explicita entre `Commands` (Escrita) e `Queries` (Leitura).
    * **Use Cases:** Implementados como Handlers isolados.

* **Dependências:** Projeto `Domain`.

### Infrastructure (Adaptadores)
* **Responsabilidade:** Implementar as interfaces definidas pelo Domínio e Aplicação. É onde a tecnologia real reside.
* **Componentes:**
    * **Persistence:** EF Core (PostgreSQL) para escrita, Dapper para leitura.
    * **ACL (Anti-Corruption Layers):** Clientes HTTP para sistemas externos.

### API (Entrada)
* **Responsabilidade:** Expor os casos de uso via HTTP/REST.
* **Componentes:** Controllers, Middlewares de Tratamento de Erro, Configuração de DI.