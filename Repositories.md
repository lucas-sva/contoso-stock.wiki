# Repositórios

Seguindo o Capítulo 9 do Vladik Khononov, implementamos a abstração que permite ao Domínio permanecer agnóstico à persistência.

## A Necessidade de Abstração

Agregados como o **StockLot** possuem uma estrutura complexa de objetos na memória (Entities, ValueObjects, Event Lists). Bancos de dados relacionais possuem uma estrutura plana de tabelas. O Repositório atua como o mediador dessa tradução.

## Ignorância de Persistência

O Domínio define **o que** precisa (ex: `GetById`), mas não **como** isso é feito. Isso nos permite:

* Trocar o banco de dados sem tocar na lógica de negócio.
* Facilitar testes unitários usando implementações em memória.
* Proteger o Agregado, garantindo que ele seja carregado por completo para validar suas invariantes.

## Implementação Técnica

A interface do repositório reside na camada de **Domínio**, enquanto a implementação reside na camada de **Infraestrutura**, respeitando a Regra de Dependência do Clean Architecture.
