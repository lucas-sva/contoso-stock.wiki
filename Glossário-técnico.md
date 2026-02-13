# Glossário da Linguagem Ubíqua

Termos técnicos e de negócio utilizados no código e nas conversas.

| Termo | Definição | Contexto |
| :--- | :--- | :--- |
| **SKU** | *Stock Keeping Unit*. O identificador único de um produto comercializável. | Catálogo / Fulfillment |
| **StockLot (Lote)** | Uma quantidade de um SKU específico, armazenado em um local, com data de validade e custo definidos. É a unidade atômica de estoque. | Fulfillment |
| **Fulfillment** | O processo completo de receber um pedido, reservar o estoque, embalar e despachar. | Fulfillment |
| **CQRS** | Padrão arquitetural que separa os modelos de leitura e escrita para otimizar performance e segurança. | Arquitetura |
| **Aggregate Root** | Uma entidade que agrupa outras entidades e objetos de valor, garantindo a consistência das mudanças. Ex: `StockLot`. | Domínio |
| **Distribution Center (CD)** | Agregado que representa um centro logístico físico. Possui capacidade, status e é o único responsável por saber quais regiões (CEPs) consegue atender. | Fulfillment |
| **RAO (Reserva de Alocação Otimizada)** | O algoritmo central da Contoso. Filtra geograficamente os CDs baseados no CEP destino e aplica a regra FEFO (First Expired, First Out) nos lotes disponíveis. | Core Domain |
| **Event Sourcing** | Padrão onde o estado do sistema não é salvo diretamente, mas sim calculado através de um histórico imutável de fatos (Eventos) ocorridos no passado. | Arquitetura |
| **MediatR** | Biblioteca utilizada na camada de Application para implementar o padrão Mediator, roteando `Commands` e `Queries` para seus respectivos `Handlers` sem acoplamento direto. | Arquitetura |