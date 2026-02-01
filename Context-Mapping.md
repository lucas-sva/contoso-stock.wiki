# Mapa de Contextos

O mapeamento de contextos define como os Bounded Contexts interagem e o nível de dependência entre eles.

## Relação: Sales (Upstream) -> Fulfillment (Downstream)
Identificamos uma relação de **Customer-Supplier**:
- **Sales (Upstream):** É o contexto que dita o ritmo. Quando uma venda ocorre, ela gera uma demanda.
- **Fulfillment (Downstream):** Precisa reagir às ações de Vendas, mas deve proteger seu modelo de integridade de estoque.



## Padrão de Integração: Anticorruption Layer (ACL)
Para evitar que o modelo de Logística seja "corrompido" pelos conceitos mutáveis de Vendas (campanhas, descontos), implementamos uma **ACL**.

### Componentes da ACL
- **Interface:** `ISalesIntegration` (Define o contrato que a Logística precisa).
- **Tradução:** A implementação converterá IDs de Venda em comandos de Reserva de Lote.

## Tipo de Comunicação
- **Assíncrona (Previsão):** Futuramente utilizaremos eventos de domínio para que Vendas não trave se a Logística estiver lenta.