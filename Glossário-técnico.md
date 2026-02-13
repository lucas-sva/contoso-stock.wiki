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
| **Integration Event (Evento de Integração)** | O contrato público do sistema. É um evento simplificado publicado no Message Broker para notificar outros Bounded Contexts de que algo aconteceu. Difere do Domain Event, que é interno e detalhado. | Arquitetura / Integração |
| **Message Broker** | Infraestrutura (ex: RabbitMQ) responsável por receber, rotear e entregar mensagens de forma assíncrona entre os sistemas. | Infraestrutura |
| **Outbox Pattern** | Padrão arquitetural que resolve o problema de *Dual Write*. Garante que um evento só será publicado no Message Broker se, e somente se, a transação no banco de dados for bem-sucedida. Funciona como uma caixa de saída persistente. | Arquitetura / Resiliência |
| **Coreografia** | Estilo de comunicação onde não há um orquestrador central dizendo o que cada sistema deve fazer. Os sistemas apenas reagem a eventos (Integration Events) de forma independente. | Arquitetura Distribuída |
| **Dual Write (Problema)** | O risco de inconsistência ao tentar salvar dados em dois sistemas diferentes (ex: Banco de Dados e RabbitMQ) sem uma transação distribuída. | Engenharia de Software |