# Contextos Delimitados

Seguindo o Capítulo 3 do Vladik Khononov, identificamos que a **Contoso Stock** não pode ter um modelo único.

## O Problema da Ambiguidade
O termo **Lote** possui significados diferentes:
* **Fulfillment (Logística):** Foca em validade, fragilidade e posição no armazém.
* **Sales (Vendas):** Foca em preço, descontos e comissões.

## Fronteiras Definidas
Para gerenciar a complexidade, dividimos o domínio em dois contextos:

1. **Contexto de Fulfillment:** Onde garantimos a integridade física e o despacho.
2. **Contexto de Sales:** Onde gerenciamos a oferta comercial.



## Implementação Técnica
Cada contexto possui seu próprio Namespace e modelos isolados, evitando a "Classe Deus" (uma classe que faz tudo).
