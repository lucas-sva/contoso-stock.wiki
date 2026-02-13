# Histórico de Briefings e Decisões

Esta página documenta a evolução do sistema **Contoso Stock** sob a ótica das necessidades de negócio. Cada decisão arquitetural tomada (DDD, CQRS, Arquitetura Hexagonal) foi uma resposta direta a uma demanda ou "dor" trazida pelo especialista de domínio (fictício).

<br></br>

## Fase 1: Estratégia e Descoberta

### Capítulos 1-4: O Caos do Monólito

**O Problema:**

> *"Nossa operação cresceu e o sistema antigo virou um 'Espaguete'. Quando mexemos no cadastro de produtos, o módulo de entregas quebra. O time de Logística não consegue trabalhar porque o time de Vendas está sempre pedindo alterações que travam o banco."*

**A Solução (Design Estratégico):**
Decidimos não reescrever o sistema como um único bloco. Aplicamos **Strategic Design** para quebrar o problema em **Bounded Contexts** (Contextos Delimitados):

1. **Fulfillment (Core):** Onde focaremos nosso esforço (Alocação de Estoque).
2. **Catalog (Supporting):** Apenas gestão de dados técnicos.
3. **Identity (Generic):** Terceirizado/Padronizado.

<br></br>

## Fase 2: O Coração do Software (Domínio)

### Capítulos 5-6: A Obsessão por Primitivos

**O Problema:**

> *"Tivemos um prejuízo enorme ontem. O sistema permitiu cadastrar um SKU com espaço em branco no final ('IPHONE-13 '), e o estoque não bateu. Além disso, o pessoal do armazém está conseguindo criar lotes com quantidade negativa (-50)."*

**A Solução (Value Objects & Entities):**
Abandonamos o uso de tipos primitivos (`string`, `int`) para conceitos de negócio.

* Criamos **Value Objects** (`Sku`, `ZipCode`, `Quantity`) que se autovalidam. Se o objeto existe, ele é válido.
* Implementamos **Riqueza de Comportamento** nas Entidades, impedindo estados inválidos.

### Capítulo 7: Concorrência e Consistência

**O Problema:**

> *"Dois clientes compraram o último lote ao mesmo tempo. O sistema vendeu o mesmo item duas vezes porque a verificação de saldo ocorreu antes da baixa. Precisamos de consistência transacional forte."*

**A Solução (Aggregates):**
Definimos o `StockLot` como nossa **Raiz de Agregado**. Ninguém mexe no saldo de um lote diretamente; tudo passa por métodos controlados (`RemoveStock`, `AddStock`) que garantem a consistência imediata dentro da transação.

<br></br>

## Fase 3: Arquitetura e Performance

### Capítulo 9: O Acoplamento com o Banco

**O Problema:**

> *"A lógica de 'como salvar no banco' está misturada com a regra de 'quanto de imposto calcular'. Queremos trocar o banco de dados no futuro sem ter que reescrever as regras de negócio."*

**A Solução (Repositories):**
Implementamos o padrão **Repository**. O Domínio define a interface (`IStockLotRepository`), e a Infraestrutura implementa. O Domínio desconhece SQL ou EF Core.

### Capítulo 10: Orquestração

**O Problema:**

> *"Nossos Controllers estão gigantes. Eles validam dados, buscam no banco, fazem cálculos e salvam. É impossível testar isso sem subir a API inteira."*

**A Solução (Application Layer):**
Criamos a camada de **Aplicação** com o padrão **Handler**. O Controller agora é "burro": apenas repassa a requisição. O Handler orquestra o fluxo (Carregar -> Executar -> Salvar) dentro de uma **Unit of Work**.

### Capítulo 11: O Gargalo de Leitura

**O Problema:**

> *"O Dashboard da diretoria está lento. Para mostrar uma lista simples de estoques a vencer, o sistema está carregando milhares de objetos complexos na memória, aplicando regras de validação desnecessárias para quem só quer 'ler' dados."*

**A Solução (CQRS e Dapper):**
Separamos a aplicação em duas pilhas:

* **Escrita (Command):** Continua segura e rigorosa com EF Core.
* **Leitura (Query):** Agora usa **Dapper** com SQL puro no PostgreSQL, projetando dados direto para a tela sem overhead. Performance aumentou drasticamente.

<br></br>

## Fase 4: A Necessidade de Auditoria Total

### Capítulo 12: O Mistério do Estoque Fantasma
**O Problema:**
> *"Tivemos um incidente de segurança. Um lote de produtos de alto valor sumiu do sistema (saldo zero). O log de auditoria tradicional diz apenas 'Atualizado por João'. Mas o João diz que apenas moveu o lote de lugar. Não sabemos se foi roubo, erro de sistema ou falha operacional. Precisamos saber EXATAMENTE o que aconteceu, passo a passo, como um replay de vídeo."*

**A Solução (Event Sourcing):**
Decidimos parar de sobrescrever dados.
A partir de agora, o banco de dados será um **Livro Razão (Ledger)** imutável.
* Em vez de salvar: `Lote { Qty: 0 }`
* Salvaremos:
    1. `LoteCriado { Qty: 100 }`
    2. `VendaRealizada { Qty: -20 }`
    3. `AjusteInventario { Qty: -80, Motivo: "Avaria" }`

Isso permite reconstruir o estado e auditar cada milímetro da operação.

<br></br>

## Fase 5: Integração e Escala (O Mundo Distribuído)

### Capítulo 13: O Silêncio do Fulfillment

**O Problema:**

> *"A RAO está funcionando perfeitamente! Mas temos um problema crítico na operação. Quando a reserva do lote é confirmada, o sistema de Vendas (Sales) não fica sabendo. O cliente fica olhando para a tela de 'Processando Pedido' indefinidamente. A equipe tentou fazer o Fulfillment chamar a API de Vendas diretamente (HTTP), mas na Black Friday, a API de Vendas ficou lenta e acabou derrubando o Fulfillment junto. Precisamos que o Fulfillment avise a empresa inteira sobre a reserva, mas sem depender de ninguém estar online."*

**A Solução (Microsserviços e Mensageria Assíncrona):**
Abandonamos a orquestração centralizada (RPC/HTTP) em favor de uma **Coreografia Reativa**.

* Introduzimos o **RabbitMQ** como nosso Message Broker.
* Criamos o conceito de **Integration Events** (Eventos de Integração), que são os contratos públicos do sistema. O Fulfillment agora apenas "grita" no RabbitMQ: *"Lote Reservado!"*.
* Para garantir que nenhuma mensagem seja perdida se a rede falhar logo após salvarmos no banco, implementamos o **Outbox Pattern**. O evento de integração é salvo na mesma transação do banco de dados e um processo em background (Relay) garante a entrega para o RabbitMQ.