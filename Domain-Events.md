## Eventos de domínio

No cap 8 do Learning DDD, aprendemos que um Evento de Domínio representa algo que **já aconteceu** no passado e que é relevante para os especialistas de negócio.

### Comando vs. Evento

* **Comando:** Uma intenção de fazer algo (`ReserveStock`). Pode ser rejeitado.
* **Evento:** Um fato consumado (`StockReserved`). Não pode ser desfeito, apenas compensado.


### O papel do AggregateRoot

Para garantir a consistência, o Agregado não dispara o evento para o mundo externo imediatamente. Ele o armazena em uma coleção interna. O evento só deve ser despachado após a persistência do Agregado no banco de dados ser confirmada, garantindo que não notificaremos o sistema sobre algo que falhou ao ser salvo.

