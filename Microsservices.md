# Microsserviços e Mensageria (Event-Driven Architecture)

O Capítulo 13 do livro detalha a transição de monólitos modulares para microsserviços distribuídos. O foco principal não é apenas separar o código em repositórios diferentes, mas sim **como esses sistemas independentes se comunicam**.

Na Contoso Stock, o nosso Bounded Context de **Fulfillment** precisa informar outros sistemas futuros (como **Vendas** e **Envios**) que um lote de estoque foi reservado com sucesso pela nossa RAO (Reserva de Alocação Otimizada).

<br></br>
## O Problema das Chamadas Síncronas (RPC)

Se o *Fulfillment* fizesse uma requisição HTTP direta para o sistema de *Vendas* logo após reservar o estoque:
1. **Acoplamento Temporal:** Se o sistema de *Vendas* estiver fora do ar, o *Fulfillment* falha e o cliente não consegue finalizar a compra.
2. **Latência:** O *Fulfillment* ficaria esperando a resposta, tornando a API lenta.

<br></br>
## A Solução: Comunicação Assíncrona via RabbitMQ

Para resolver isso, adotamos uma arquitetura **Event-Driven**. O *Fulfillment* apenas publica um "fato" (um evento de integração) em um Message Broker (RabbitMQ) e segue sua vida. Os outros sistemas assinam esse evento e reagem no seu próprio tempo.

### Domain Events vs. Integration Events

É crucial entender a diferença conceitual que aplicamos no código:

* **Domain Events (Ex: `StockReservedEvent`):**
  * **Escopo:** Interno ao Bounded Context (*Fulfillment*).
  * **Propósito:** Registrar mudanças de estado para o Event Sourcing.
  * **Conteúdo:** Rico em detalhes de domínio.

* **Integration Events (Ex: `StockAllocatedIntegrationEvent`):**
  * **Escopo:** Externo (Public Language).
  * **Propósito:** Notificar outros Bounded Contexts.
  * **Conteúdo:** Apenas o estritamente necessário (IDs, SKUs, Quantidades). O esquema desse evento é um contrato público e deve ser versionado com cuidado.

<br></br>
## Garantindo a Entrega: O Padrão Outbox

Conhecemos um desafio técnico trazido pelo Vladik conhecido como *Dual Write*: Precisamos salvar o estado no banco de dados (Event Store/Snapshot) e publicar a mensagem no RabbitMQ. Se o banco salvar, mas a rede falhar ao publicar no Rabbit, teremos inconsistência.

Para resolver isso, implementamos o **Outbox Pattern**:

1. **A Transação SQL:** O Handler inicia uma transação no banco relacional. Ele salva o `StockLot` atualizado e, na mesma transação, insere uma linha em uma tabela chamada `Outbox` contendo o *Integration Event* serializado. Se o banco falhar, o Outbox não é gravado.
2. **O Message Relay:** Um processo em background (Worker/Polling) lê as mensagens não publicadas da tabela `Outbox` e tenta enviá-las para o RabbitMQ.
3. **Confirmação:** Quando o RabbitMQ confirma o recebimento (ACK), o Worker marca a mensagem no Outbox como "processada" (ou a deleta).

Isso garante que, se o dado foi persistido no banco, o evento *certamente* será publicado no broker, mesmo que o sistema reinicie no meio do processo.