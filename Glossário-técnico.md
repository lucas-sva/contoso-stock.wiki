# Glossário da Linguagem Ubíqua

Termos técnicos e de negócio utilizados no código e nas conversas.

| Termo | Definição | Contexto |
| :--- | :--- | :--- |
| **SKU** | *Stock Keeping Unit*. O identificador único de um produto comercializável. | Catálogo / Fulfillment |
| **StockLot (Lote)** | Uma quantidade de um SKU específico, armazenado em um local, com data de validade e custo definidos. É a unidade atômica de estoque. | Fulfillment |
| **Fulfillment** | O processo completo de receber um pedido, reservar o estoque, embalar e despachar. | Fulfillment |
| **CQRS** | Padrão arquitetural que separa os modelos de leitura e escrita para otimizar performance e segurança. | Arquitetura |
| **Aggregate Root** | Uma entidade que agrupa outras entidades e objetos de valor, garantindo a consistência das mudanças. Ex: `StockLot`. | Domínio |