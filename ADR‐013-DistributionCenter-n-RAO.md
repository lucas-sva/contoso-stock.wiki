# ADR-013: Elevação do DistributionCenter a Aggregate Root e Reestruturação da RAO

* **Status:** Aceito
* **Data:** 13 de Fevereiro de 2026

## Contexto e Problema

O grande diferencial competitivo da Contoso Stock é a **RAO (Reserva de Alocação Otimizada)**. O sistema deve decidir, com base no CEP do cliente, qual o melhor Centro de Distribuição (CD) e o melhor Lote de Estoque (aplicando FEFO - First Expired, First Out) para atender o pedido.

No design tático inicial, focamos fortemente no Agregado `StockLot` (Lote de Estoque) para implementar o Event Sourcing. Isso gerou uma distorção grave no modelo de domínio:
1. **Modelo Irreal:** O `StockLot` carregava uma propriedade `ZipCode` (CEP de destino). Fisicamente, um lote não tem destino; ele está guardado em uma prateleira. Quem tem destino é o *Pedido (Order)*.
2. **Modelo Anêmico:** O `DistributionCenter` era apenas um `record` simples (DTO), ignorando o fato de que, no mundo real, é o CD que possui regras rígidas sobre quais regiões do país ele consegue atender.
3. **Complexidade Indesejada:** A lógica de roteamento estava espalhada na camada de aplicação, dificultando a testabilidade da nossa principal regra de negócio (RAO).

## Decisão

Para alinhar o software com o mundo real e proteger a RAO, decidimos:

1. **Elevar o `DistributionCenter` a Aggregate Root:** Ele agora possui identidade própria, ciclo de vida e encapsula a regra de negócio `CanFulfill(ZipCode)`, determinando se atende ou não uma região (ex: "SP", "CE").
2. **Remover o `ZipCode` do `StockLot`:** O Lote agora possui apenas o `DistributionCenterId`, representando o local físico onde está armazenado. O evento `StockLotCreatedEvent` foi purgado dessa informação irrelevante.
3. **Encapsular a RAO em um Domain Service puro:** O `AllocationService` foi reescrito para receber o CEP do cliente, a lista de CDs ativos e a lista de Lotes disponíveis. Ele filtra os CDs pela região, cruza com os lotes daquele CD e aplica a regra FEFO em memória.



## 3. Consequências

### Positivas:
* **Alta Fidelidade ao Negócio:** O código agora fala a mesma língua do especialista logístico. CDs têm áreas de cobertura; Lotes pertencem a CDs.
* **Isolamento e Testabilidade:** A regra mais complexa do sistema (RAO) agora vive no `AllocationService`, um serviço de domínio puro que não depende de banco de dados, facilitando a criação de Testes Unitários ultrarrápidos.
* **Event Sourcing Limpo:** Os eventos do `StockLot` ficaram menores e focados apenas em mutações de estoque, reduzindo a carga de reidratação.

### Negativas:
* **Orquestração mais complexa no Handler:** A camada de Aplicação (`ReserveStockHandler`) agora tem a responsabilidade extra de buscar os CDs no `IDistributionCenterRepository` antes de chamar o `AllocationService`, o que adiciona uma ida a mais ao banco (ou cache) por requisição.