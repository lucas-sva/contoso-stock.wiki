# Contoso Stock: A Prática do "Learning Domain-Driven Design"

Este projeto tem um propósito único e explícito: **materializar, capítulo a capítulo**, o conhecimento adquirido na obra seminal **"Learning Domain-Driven Design"**, de Vladik Khononov.

Não se trata apenas de um sistema de logística. É um **diário de bordo técnico** onde a teoria de DDD colide com a realidade de problemas de negócio complexos.

<br></br>

## A Dinâmica do Projeto: Teoria vs. Realidade

Para garantir que o aprendizado não seja apenas teórico, adotamos uma metodologia baseada em **simulação de cenário real**. O desenvolvimento segue um ciclo rigoroso:

1. **O Estudo (Teoria):** Leitura de um capítulo específico do livro (ex: *Aggregates*, *CQRS*).
2. **O Desafio (O Especialista Fictício):** Um "Diretor de Operações" fictício apresenta uma **dor de negócio** ou um gargalo operacional que só pode ser resolvido com os conceitos daquele capítulo.
3. **A Solução (Prática):** A implementação da arquitetura ou padrão de design para resolver o problema, gerando código, testes e documentação (ADRs).

```mermaid
graph LR
    A[Leitura do Cap. Vladik] --> B[ Briefing do Especialista]
    B --> C[ Implementação]
    C --> D[ Código & Documentação]

```


## A Jornada: Capítulo a Capítulo

A evolução do código reflete a estrutura do livro. Você pode navegar pela documentação seguindo a mesma ordem de leitura:

### **Parte I: Design Estratégico (O "Porquê")**

*Focada em entender o problema antes de escrever código.*

* **Strategic Mapping** (Cap 1): Definindo o que é Core, Suporte e Genérico.
* **Linguagem Ubíqua** (Cap 2): O glossário vivo do negócio.
* **Context Mapping** (Cap 4): Como os módulos conversam e se protegem.

<br></br>

### **Parte II: Design Tático (O "Como")**

*Focada em construir um modelo de domínio rico e seguro.*

* **Value Objects & Entities** (Cap 5-6): Combatendo a anemia do modelo.
* **Agregados** (Cap 7): Garantindo consistência transacional forte.
* **Domain Events** (Cap 8): Desacoplando efeitos colaterais.

<br></br>

### **Parte III: Design Arquitetural (A Estrutura)**

*Focada em conectar o domínio ao mundo real.*

* **Repositories** (Cap 9): Isolando o domínio do banco de dados.
* **Application Services** (Cap 10): Orquestração e Unit of Work.
* **CQRS** (Cap 11): Segregação de Leitura e Escrita para performance.

<br></br>

### **Parte IV: Contexto e Dados (A Evolução)**

*Focada em arquitetura distribuída e persistência baseada em fatos.*

* **Event Sourcing** (Cap 12): Persistência baseada em histórico imutável.
* **Microsserviços** (Cap 13): Desacoplamento físico dos Bounded Contexts.
* **Data Mesh** (Cap 14): Tratamento de dados analíticos e projeções.

<br></br>

## Navegação Rápida

* **Entenda as Decisões:** Leia os [[Briefings do Negócio]] (Decisões de Design) para ver os problemas que o especialista trouxe.
* **Veja as Escolhas Técnicas:** Consulte o [[ADR-Index]] (Architecture Decision Records).
* **Prepare seu Ambiente:** Configure o [[Ambiente de Desenvolvimento]] com Docker e DevContainers.
* **Dicionário:** Consulte o [[Glossário Técnico]] para entender os termos da Linguagem Ubíqua.