# Agregados

No Design Tático, o Agregado é a unidade básica de alteração de dados. Ele define uma fronteira onde as regras de negócio devem ser garantidas de forma atômica.

<spam></spam>

### StockLot como Aggregate Root
Identificamos que o `StockLot` deve ser uma raiz de agregado independente porque sua principal regra de negócio (reserva de saldo) não depende do estado de outros lotes ou do Centro de Distribuição no momento da transação.

<br/>

### Invariantes e Consistência
As invariantes são protegidas dentro da raiz:
1. **Regra de Saldo:** `Quantity` nunca pode ser menor que zero.
2. **Regra de Validade:** Lotes vencidos não podem sofrer reserva.

O uso do campo `Version` permite que o sistema identifique se o objeto foi alterado por outro processo entre o momento da leitura e a gravação, garantindo a consistência transacional.

<br/>

### Ações Compensatórias
Quando uma operação envolve um Agregado e uma chamada externa (ACL), o serviço de domínio deve garantir que o estado do Agregado seja revertido (Release) caso a chamada externa falhe, mantendo a integridade do inventário.## 