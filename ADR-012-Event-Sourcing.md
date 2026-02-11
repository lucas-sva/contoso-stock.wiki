## **ADR 012: Adoção de Event Sourcing para Persistência do Core**

* **Status:** Aceito
* **Data:** 11/02/2026
* **Contexto:** Necessidade crítica de auditoria retroativa e reconstrução de cenários de erro. O modelo atual (State-Based) sobrescreve o estado dos lotes, perdendo o histórico de transações e a intenção de negócio por trás das mudanças.

## Decisão:
Alteraremos a estratégia de persistência do Agregado `StockLot`.
1. O banco de dados deixará de armazenar o estado atual do objeto.
2. Passaremos a armazenar apenas os **Eventos de Domínio** (Append-Only) que ocorreram no ciclo de vida do agregado.
3. O estado será reconstruído em memória (Rehydration) aplicando a sequência de eventos salva.

## Consequências:

* **Positivas:**
   * **Audit Log Nativo:** O banco de dados é o próprio log de auditoria.
   * **Time Travel:** Capacidade de projetar o estado do estoque em qualquer data passada.
   * **Análise de Comportamento:** Facilita a extração de métricas de negócio (ex: frequência de ajustes de inventário) sem alterar a estrutura de dados.

<spam></spam>

* **Negativas:**
   * **Complexidade:** Curva de aprendizado elevada e necessidade de refatorar o Agregado para lidar com aplicação de eventos.
   * **Tooling:** Ferramentas de banco tradicionais (SQL viewers) tornam-se menos úteis para visualizar o "estado atual".
   * **Versioning:** Alterações na estrutura dos eventos exigem estratégias complexas de migração (Upcasters).