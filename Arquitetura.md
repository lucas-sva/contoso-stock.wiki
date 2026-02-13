# Arquitetura do Sistema

A Contoso Stock utiliza uma combinação de **Clean Architecture** e **CQRS** para garantir que a lógica de negócios da alocação de estoque permaneça isolada e testável, ao mesmo tempo em que a aplicação pode escalar suas leituras e escritas de forma independente.


## A Jornada de uma Requisição

Para entender a arquitetura, é mais fácil seguir o caminho que um dado percorre ao entrar no sistema. Nós usamos o padrão **Mediator (via MediatR)** para desacoplar a entrada da execução.

### 1. O Fluxo de Escrita (Commands & Event Sourcing)
Quando o sistema precisa *alterar* um estado (ex: Reservar Estoque):

1. **API (Controller):** Recebe o JSON, converte em um `ReserveStockCommand` e despacha para o `IMediator`. O Controller não sabe como a reserva é feita.

2. **Application (Handler):** O `ReserveStockHandler` intercepta o comando. Ele valida os *Value Objects* (ex: `Sku`, `ZipCode`), carrega as entidades do banco através de interfaces e chama o **Domain Service**.

3. **Domain (Service & Aggregates):** * O `AllocationService` executa a **RAO** (Reserva de Alocação Otimizada), decidindo qual `DistributionCenter` e qual `StockLot` devem ser usados.
   * O `StockLot` escolhido executa o método `Reserve()`. **Atenção:** Ele não altera o banco, ele apenas gera um `StockReservedEvent` em memória.

4. **Infrastructure (Repository):** O `StockLotRepository` pega o Agregado, extrai o evento gerado e faz duas coisas atomicamente:
   * Salva o evento no **Event Store** (tabela de histórico em JSONB).
   * Atualiza o Snapshot na tabela relacional.

### 2. O Fluxo de Leitura (Queries)
Quando o sistema precisa *ler* dados para exibir na tela:

1. **API:** Despacha uma `GetStockBySkuQuery` no MediatR.
2. **Application:** O Handler recebe a query e **ignora o modelo de Domínio**.
3. **Infrastructure:** Chama uma classe `StockQueries` que executa uma consulta **Dapper** (SQL puro) diretamente no banco, retornando DTOs leves. Nada de instanciar Aggregates pesados para leitura!

## Mapa de Responsabilidades

* **`Domain/Models`**: Onde moram as entidades (`DistributionCenter`, `StockLot`). Só eles mudam o próprio estado.
* **`Domain/Services`**: Onde moram as regras que cruzam vários agregados (Ex: `AllocationService` orquestrando a RAO).
* **`Domain/Repositories` e `Gateways`**: Apenas as *interfaces*. O domínio dita as regras de como quer ser salvo ou como quer falar com outros sistemas.
* **`Application/UseCases`**: A "cola". Pega coisas do mundo externo, orquestra com o domínio e manda salvar.