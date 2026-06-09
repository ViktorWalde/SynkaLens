# Synka Lens — Arquitetura

Este documento descreve a arquitetura de software do Synka Lens: as fronteiras entre os módulos, a regra de dependência e o porquê de cada decisão estrutural. Descreve o que existe na V1.0 e a estrutura preparada para crescer.

---

## Princípio organizador: separar por taxa de mudança

Os módulos do Synka Lens não são separados por tipo de tecnologia, mas por **responsabilidade que muda por uma razão independente**. Três responsabilidades mudam por motivos distintos:

- **Ingestão** muda quando a fonte muda — schema do TimescaleDB, nova tag, nova máquina. Não muda quando uma fórmula de métrica é ajustada.
- **Transformação** muda quando uma regra de negócio muda — a definição de "máquina parada", a fórmula de disponibilidade. Não muda quando o dashboard ganha um gráfico novo.
- **Apresentação** muda quando uma pergunta visual muda — novo gráfico, novo filtro. Não muda quando a query de ingestão é corrigida.

Manter essas responsabilidades em módulos separados garante que uma mudança em uma não force a abertura do código das outras. É onde bugs nascem quando a separação não existe.

---

## Monólito modular

Synka Lens é um único processo, um único deploy. Não há rede entre as partes; tudo roda na mesma máquina, coeso.

A alternativa — microsserviços, com ingestão e transformação em processos separados conversando por rede — adicionaria latência, falhas parciais e complexidade de orquestração para separar componentes que rodam no mesmo lugar. O custo operacional não se justifica para o problema.

"Modular" significa que, dentro desse processo único, as responsabilidades têm fronteiras. A modularidade entrega o benefício (testabilidade, mudança isolada) sem o custo do microsserviço.

### Fronteira por disciplina, não por compilador

Em linguagens compiladas com referências de projeto explícitas, a fronteira entre camadas é imposta pelo compilador: um módulo de domínio não compila se importar a infraestrutura. Em Python, essa imposição não existe — nada impede que a camada de apresentação importe diretamente a ingestão, furando a transformação.

A consequência prática: no Synka Lens, a regra de dependência é mantida por **disciplina consciente**, não por verificação automática. A linguagem permite a violação; cabe ao desenvolvedor não cometê-la. Menos cerimônia de código, mais responsabilidade de design.

---

## Regra de dependência

As dependências apontam para dentro:

```
apresentação  →  transformação  →  domínio
```

- A **apresentação** (dashboard) depende da transformação para obter métricas prontas.
- A **transformação** depende do domínio para conhecer as regras de negócio.
- O **domínio** não depende de nada externo — nem de DuckDB, nem de Streamlit, nem do driver de banco. Contém apenas o vocabulário e as regras do negócio.

A razão de a seta apontar para dentro: o significado do negócio (o que é "máquina rodando", como se calcula disponibilidade) é a parte mais estável e mais crítica do sistema. Ele não pode depender de detalhes que mudam com frequência, como a ferramenta de exibição ou o formato de armazenamento.

---

## As três camadas de dados

O dado é processado em três estágios persistidos, cada um com uma responsabilidade única.

### Bronze — cópia fiel

Os dados brutos extraídos da fonte, sem transformação, persistidos em Parquet.

Existe para servir de **ponto de recuperação**. Se a lógica de transformação tiver um defeito, o reprocessamento parte do bronze, sem necessidade de reextrair da fonte. O custo é duplicação de armazenamento; o benefício é desacoplar a ingestão da transformação no tempo e proteger contra reextração custosa.

### Silver — dados confiáveis

A camada onde mora a lógica de qualidade e enriquecimento:

- Limpeza e normalização
- Detecção de **gaps de conexão** — períodos sem leitura, identificados pela diferença entre timestamps consecutivos. Ausência de dado é tratada como informação, não como erro: uma máquina parada e um coletor offline são situações diferentes.
- Classificação de **status** por leitura — para cada ponto no tempo, a máquina estava rodando ou parada, segundo a regra de domínio.

A separação entre bronze e silver existe porque a limpeza é uma interpretação que pode mudar, enquanto o dado bruto é um fato que não muda.

### Gold — métricas para consumo

Agregações prontas para a apresentação. Na V1.0, a **disponibilidade**: o percentual do tempo em que a máquina esteve rodando, calculado a partir do status produzido no silver.

A separação entre silver e gold existe porque o consumo precisa de dados moldados para perguntas de negócio, com granularidade e propósito diferentes do silver.

---

## A regra de fronteira da apresentação

O dashboard **nunca calcula métrica**. Ele lê a camada gold já calculada e a exibe.

Se uma fórmula de métrica fosse calculada dentro do dashboard, ela ficaria presa na camada de apresentação: não testável isoladamente, e reexecutada a cada interação do usuário. A responsabilidade de calcular é da camada gold, que é testada. A apresentação é vidro, não cérebro.

---

## O domínio como fonte única de regra

Regras de negócio críticas — como o limiar que distingue "rodando" de "parado" — não são valores espalhados pelo código. São conhecimento de domínio, isolado no módulo de domínio, configurável e testável a partir de uma fonte única.

Um limiar repetido dentro de uma query de transformação acopla uma regra de negócio a um detalhe de implementação. Quando o limiar muda — máquina diferente, sensor diferente, recalibração — a mudança deve ocorrer em um único lugar.

---

## Estrutura de diretórios

A estrutura materializa conforme o código de cada camada passa a existir. Não se criam pastas vazias antecipando um futuro não construído.

```
SynkaLens/
├── pyproject.toml
├── README.md
├── docs/
├── src/
│   └── synka_lens/
│       ├── config.py              configuração validada na inicialização
│       ├── ingestion/             fronteira com a fonte (TimescaleDB)
│       ├── transformation/        bronze, silver, gold
│       └── domain/                regras e vocabulário do negócio
├── app/                           dashboard Streamlit
├── data/                          artefatos locais (não versionado)
└── tests/                         testes da lógica de domínio e métricas
```