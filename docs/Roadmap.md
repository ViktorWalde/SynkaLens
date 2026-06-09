# Synka Lens — Roadmap

As versões abaixo descrevem a evolução planejada. Apenas o escopo marcado como concluído existe de fato; o restante é planejamento e pode mudar conforme a necessidade real.

A filosofia de versionamento: cada versão adiciona uma capacidade encaixando na estrutura existente, sem reescrever o que veio antes. A base é mantida robusta nas fronteiras para sustentar esse crescimento.

---

## V1.0 — O dado atravessa o túnel

**Status:** em desenvolvimento

O menor corte vertical completo: o dado percorre todas as camadas, da fonte ao dashboard, para uma máquina e uma métrica derivada. O objetivo é provar o fluxo inteiro com fundação sólida, não cobrir muitos casos.

- Ingestão das leituras do TimescaleDB
- Camada bronze (cópia fiel em Parquet)
- Camada silver: limpeza, detecção de gaps de conexão, classificação de status
- Camada gold: cálculo de disponibilidade
- Dashboard Streamlit: status atual, disponibilidade, gráfico temporal, tabela de leituras
- Uma máquina (tag única)
- Testes da lógica de status e disponibilidade

---

## V1.1 — Ingestão incremental

**Status:** planejada

- Extração incremental por marca de progresso (high-water mark): ler apenas leituras novas desde a última execução
- Idempotência: reexecução não duplica dados
- Resolve o principal limite de escalabilidade da V1.0

---

## V1.2 — Múltiplas máquinas

**Status:** planejada

- Suporte a múltiplas tags / máquinas simultâneas
- Dashboard com seleção de máquina
- Métricas calculadas por máquina

---

## V1.3 — Orquestração

**Status:** planejada

- Orquestração do pipeline (bronze → silver → gold) com agendamento, retry e observabilidade
- Healthcheck antes de ler a fonte: não consultar o banco antes de ele estar pronto
- Schema versionado e criado automaticamente na subida do ambiente

---

## Além

**Status:** ideias, não comprometidas

- Métricas adicionais conforme dados disponíveis: MTBF, tendências
- OEE completo (disponibilidade × performance × qualidade), que depende de dados operacionais do SynkaStudio (ordens, peças produzidas, refugos) — só viável quando houver integração de dados com o Studio por camada compartilhada
- Demonstração da pipeline em ambiente de nuvem