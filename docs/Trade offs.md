# Synka Lens — Trade-offs

Documento honesto sobre as decisões que abrem mão de algo para priorizar outra coisa. Cada escolha tem custo. Este documento existe para que o custo de cada escolha seja explícito, e para dar contexto a decisões futuras de evolução.

---

## Python para a camada de dados

### A escolha
Python como linguagem do Synka Lens, em vez de C#/.NET (stack do SynkaCore e SynkaStudio).

### O que se prioriza
Alinhamento com o ecossistema de engenharia de dados. As ferramentas, bibliotecas e o vocabulário de dados — pandas, DuckDB, e o ferramental analítico em geral — vivem em Python. Código em Python é o que o mercado de engenharia de dados espera encontrar.

### Do que se abre mão
- **Coesão de stack**: o ecossistema Synka passa a ter duas linguagens. Mais carga cognitiva, dois conjuntos de ferramentas.
- **Garantias de compilação**: Python não impõe fronteiras de arquitetura nem tipos em tempo de compilação. Erros que um compilador pegaria aparecem em tempo de execução. Exige mais disciplina de design e testes.

### Quando reconsiderar
A separação por linguagem segue a natureza de cada camada: coleta e operação resiliente em C#, análise em Python. Não há motivo previsto para unificar.

---

## DuckDB como motor de transformação

### A escolha
DuckDB para as transformações das camadas silver e gold, em vez de processar tudo com pandas.

### O que se prioriza
Expressividade e desempenho. As transformações são escritas em SQL — a mesma linguagem que se usa para consultar a fonte — o que reforça o aprendizado de SQL e mantém a lógica de transformação declarativa. DuckDB é colunar e processa agregações sobre grandes volumes com eficiência, sem necessidade de servidor.

### Do que se abre mão
- **Uma dependência a mais**: para volumes triviais, pandas puro seria suficiente e teria uma peça a menos no projeto.
- **Curva de aprendizado**: exige conhecer a API do DuckDB além do SQL.

### Quando reconsiderar
Se o projeto evoluir para volumes que exijam processamento distribuído, reavaliar Spark/PySpark — com a consciência de que processamento distribuído tem custo operacional real e raramente se justifica para os volumes de uma PME.

---

## Streamlit para a apresentação

### A escolha
Streamlit para o dashboard, em vez de uma plataforma web tradicional (HTML/CSS/JS + API).

### O que se prioriza
Foco em dados e lógica, não em desenvolvimento web. Streamlit elimina a camada de front-end tradicional, permitindo construir a apresentação inteiramente em Python e concentrar o esforço na arquitetura de dados.

### Do que se abre mão
- **Controle fino de interface**: Streamlit é opinativo. Layouts muito customizados são limitados.
- **Modelo de execução**: Streamlit reexecuta o script a cada interação. Para dashboards sobre dados já agregados, é irrelevante; em volume alto sem cache, vira gargalo, mitigável com cache explícito.
- **Não serve para operação transacional**: Streamlit é adequado para analytics read-only. Entrada de dados operacional (apontamentos, ordens) é responsabilidade do SynkaStudio, não do Synka Lens. Forçar Streamlit nesse papel seria a ferramenta errada.

### Quando reconsiderar
Enquanto o Synka Lens for analítico e read-only, Streamlit é adequado. Se houvesse necessidade de operação transacional, isso pertenceria a outro sistema.

---

## Extração completa, sem leitura incremental

### A escolha
A V1.0 lê todas as leituras da fonte a cada execução, sem rastrear o que já foi lido.

### O que se prioriza
Simplicidade. Para o volume atual, extrair tudo é direto e correto, sem a complexidade de rastrear um ponto de corte.

### Do que se abre mão
- **Escalabilidade**: quando a tabela tiver grande volume, carregar tudo na memória de uma vez é um gargalo de memória e tempo.

### Quando reconsiderar
Na V1.1, implementar extração incremental por marca de progresso (high-water mark): ler apenas o que chegou desde a última execução, de forma idempotente. É o primeiro limite conhecido da V1.0.

---

## Conversão de NUMERIC para float

### A escolha
O campo `value`, armazenado como `NUMERIC` no PostgreSQL (mapeado para `Decimal` em Python), é convertido para `float` na ingestão.

### O que se prioriza
Praticidade analítica. `float` é o tipo que as ferramentas de análise numérica esperam, mais leve de processar.

### Do que se abre mão
- **Exatidão decimal**: `float` tem precisão limitada. Para dados financeiros, essa troca seria incorreta.

### Quando reconsiderar
A escolha é adequada para telemetria de sensor, que já contém ruído físico e não exige exatidão decimal. Não se aplica a dados que exijam precisão exata.

---

## Schema do banco não versionado na V1.0

### A escolha
Na V1.0, o schema do TimescaleDB é criado manualmente, fora do projeto.

### O que se prioriza
Velocidade inicial. O foco da V1.0 é o fluxo de dados, não a automação de infraestrutura.

### Do que se abre mão
- **Reprodutibilidade**: criar o ambiente do zero exige executar comandos de schema manualmente, com risco de esquecer e obter erros de tabela inexistente.

### Quando reconsiderar
Ao introduzir o `docker-compose.yml` do projeto, incluir um script de inicialização que cria o schema automaticamente na primeira subida do banco, eliminando o passo manual.