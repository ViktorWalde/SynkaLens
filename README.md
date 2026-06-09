# Synka Lens

Camada analítica do ecossistema Synka. Lê séries temporais industriais coletadas pelo SynkaCore, transforma esses dados em métricas de chão de fábrica e as expõe em um dashboard para a gestão.

Synka Lens é uma aplicação de analytics **read-only**: ele observa e mede o chão de fábrica, não o controla.

---

## O problema que resolve

Pequenas e médias indústrias geram dados de chão de fábrica continuamente — temperatura de equipamentos, estados de máquina, ciclos de produção — mas na prática esses dados raramente viram informação útil para decisão. Ficam presos em CLPs, planilhas e mensagens de WhatsApp.

O SynkaCore resolve a primeira metade do problema: coleta esses dados com resiliência e os persiste de forma confiável em um banco de séries temporais. Mas dado bruto persistido não responde às perguntas que a gestão faz:

- A máquina está produzindo agora, ou está parada?
- Que percentual do tempo ela passou efetivamente rodando?
- Houve interrupções? Quando? Por quanto tempo?

Synka Lens preenche essa lacuna. Ele lê os dados que o SynkaCore grava, aplica tratamento e regras de domínio, e transforma medições brutas em métricas que respondem a essas perguntas — apresentadas em um dashboard que a gestão consegue ler sem conhecimento técnico.

---

## Onde o Synka Lens se encaixa no ecossistema

O ecossistema Synka separa três responsabilidades em três sistemas independentes:

- **SynkaCore** — middleware que integra OT/TI. Coleta dados de sensores e CLPs do chão de fábrica e os persiste no TimescaleDB. É a fonte de dados.
- **SynkaStudio** — plataforma operacional (MES). É a ferramenta do operador: ordens de produção, apontamentos, execução. Produz dados operacionais.
- **Synka Lens** — camada analítica. Lê dados das fontes, calcula métricas e as apresenta para a gestão. Consome dados; não os produz.

Os três sistemas são **independentes em tempo de execução**. Nenhum chama o outro diretamente. Eles se comunicam por dado compartilhado, lendo das fontes — nunca por dependência direta. Se o Synka Lens estiver fora do ar, a coleta (Core) e a operação (Studio) continuam funcionando normalmente. Essa independência protege a operação contínua: a parte crítica (coleta) nunca depende da parte adiável (análise).

---

## Arquitetura

Synka Lens é um **monólito modular**: um único processo, com responsabilidades separadas por fronteiras internas claras. A regra de dependência aponta para dentro — a apresentação depende da transformação, que depende do domínio. O domínio não depende de nenhuma tecnologia externa.

O dado percorre três camadas, padrão consagrado em engenharia de dados:

```
TimescaleDB (fonte, read-only)
      │  extração
      ▼
  bronze        cópia fiel dos dados brutos — ponto de recuperação
      │  limpeza, detecção de gaps, classificação de status
      ▼
  silver        dados confiáveis e enriquecidos
      │  agregação
      ▼
  gold          métricas prontas para consumo
      │  leitura
      ▼
  dashboard     apresentação (Streamlit) — só exibe, nunca calcula
```

Cada camada tem uma responsabilidade única e muda por uma razão independente das outras. A documentação detalhada de arquitetura está em [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md).

---

## Stack tecnológica

| Componente | Tecnologia | Papel |
|---|---|---|
| Linguagem | Python | Orquestração do fluxo de dados |
| Fonte de dados | TimescaleDB (PostgreSQL) | Origem das séries temporais |
| Driver de banco | psycopg 3 | Conexão com o TimescaleDB |
| Transformação | DuckDB | Motor SQL das camadas silver e gold |
| Formato intermediário | Parquet | Persistência colunar das camadas |
| Apresentação | Streamlit | Dashboard analítico |
| Gerenciador de pacotes | uv | Ambiente e dependências |

As decisões por trás dessas escolhas, com seus trade-offs, estão em [`docs/TRADE-OFFS.md`](docs/TRADE-OFFS.md).

---

## Estado atual: V1.0

A V1.0 entrega o menor corte vertical completo — o dado atravessando todas as camadas, da fonte ao dashboard, para uma máquina e uma métrica derivada.

Escopo da V1.0:

- Ingestão das leituras do TimescaleDB para a camada bronze
- Camada silver com limpeza, detecção de gaps de conexão e classificação de status da máquina
- Camada gold com cálculo de disponibilidade
- Dashboard Streamlit com status atual, disponibilidade, gráfico temporal e tabela de leituras
- Uma máquina (tag única) por enquanto

O roadmap das versões seguintes está em [`docs/ROADMAP.md`](docs/ROADMAP.md).

---

## Autor

Vitor Hugo da Silva