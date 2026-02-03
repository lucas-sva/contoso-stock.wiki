# Objetos de valor e entidades

No Capítulo 6, avançamos na distinção entre objetos que possuem identidade e objetos que são definidos apenas por seus valores.

## Entities
São objetos que possuem uma identidade contínua através do tempo. Mesmo que seus atributos mudem, o objeto permanece o mesmo.
* **Exemplo:** `StockLot`. Um lote pode ter sua quantidade alterada, mas sua identidade (`StockLotId`) é imutável.

## Value Objects
São objetos definidos exclusivamente pela combinação de seus atributos. Eles são imutáveis; para "mudar" um Value Object, substituímos a instância inteira.
* **Exemplo:** `Sku`, `ZipCode`. Não faz sentido alterar um dígito de um CEP; você simplesmente define um novo CEP.



## Benefícios da tipagem forte
Ao utilizarmos tipos específicos em vez de `strings` puras, protegemos o domínio:
* `public void Allocate(Sku sku)` impede que um `ZipCode` seja passado por engano.
* A validação ocorre no construtor do objeto, garantindo que o `AllocationService` nunca receba dados malformados.