# 🦟 Dengue Data Intelligence Brazil
### Análise de dados epidemiológicos da dengue no Brasil | 2000–2025

![Status](https://img.shields.io/badge/Status-Em_desenvolvimento-yellow)
![Database](https://img.shields.io/badge/Database-MySQL-blue)
![Language](https://img.shields.io/badge/SQL-MySQL-orange)
![Data Source](https://img.shields.io/badge/Data-DATASUS%20%7C%20SINAN-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## 1. Sobre o projeto

O **Dengue Data Intelligence Brazil** é um projeto de desenvolvimento de banco de dados e análise de dados epidemiológicos, com foco na ocorrência da dengue no território brasileiro.

O projeto utiliza dados públicos disponibilizados pelo Departamento de Informação e Informática do Sistema Único de Saúde (DATASUS), tendo como principal base de investigação os registros de notificações de dengue do Sistema de Informação de Agravos de Notificação (SINAN).

A proposta é construir uma estrutura de banco de dados relacional capaz de organizar, armazenar, consultar e analisar informações epidemiológicas, permitindo investigar a distribuição temporal e geográfica da dengue no Brasil.

O projeto contempla desde a obtenção e preparação dos dados até a modelagem conceitual, lógica e física do banco de dados, implementação em MySQL, importação dos registros, validação da integridade e desenvolvimento de consultas analíticas.

A iniciativa também busca demonstrar como ferramentas de Banco de Dados e Ciência de Dados podem contribuir para a interpretação de fenômenos epidemiológicos e apoiar a produção de informações em saúde pública.

## 2. Objetivos

### 2.1 Objetivo geral

Desenvolver um banco de dados relacional para organizar e analisar registros epidemiológicos de dengue no Brasil, utilizando dados públicos e ferramentas de gerenciamento de bancos de dados.

### 2.2 Objetivos específicos

- Obter dados epidemiológicos públicos provenientes do DATASUS/SINAN.
- Organizar os registros históricos de dengue.
- Investigar a disponibilidade e a comparabilidade dos dados entre os anos.
- Realizar o tratamento e a padronização das informações.
- Desenvolver o Modelo Entidade-Relacionamento (MER).
- Construir o modelo lógico do banco de dados.
- Implementar o modelo físico utilizando MySQL.
- Estabelecer chaves primárias e estrangeiras.
- Aplicar restrições de integridade e normalização.
- Importar e armazenar aproximadamente 100.000 registros ou mais, conforme a disponibilidade da fonte.
- Desenvolver consultas SQL para exploração epidemiológica.
- Identificar padrões temporais e diferenças geográficas.
- Produzir indicadores, tabelas e visualizações.
- Documentar todo o processo para garantir reprodutibilidade.

## 3. Escopo do projeto

| Característica | Definição |
|---|---|
| Tema | Epidemiologia da dengue |
| Abrangência | Brasil |
| Unidade geográfica | Brasil, regiões e estados |
| Período histórico planejado | 2000–2025 |
| Atualização | 2026 em diante |
| Meta de registros | Aproximadamente 100.000 ou mais |
| Fonte principal | DATASUS / SINAN |
| Tipo de dados | Registros epidemiológicos públicos |
| Banco de dados | MySQL |
| Linguagem de consulta | SQL |
| Aplicação | Análise epidemiológica e exploração de dados |

**Observação:** o período de 2000 a 2025 é o escopo pretendido. Sua cobertura efetiva dependerá da disponibilidade dos arquivos históricos, da consistência das variáveis e da comparabilidade entre os anos.

A quantidade final de registros será informada após a importação e validação da base.

## 4. Fonte de dados

A fonte principal será o DATASUS, vinculado ao Ministério da Saúde, por meio dos dados de notificações de dengue disponibilizados pelo SINAN.

Fontes institucionais:

- DATASUS: https://datasus.saude.gov.br/
- OpenDataSUS: https://opendatasus.saude.gov.br/
- Ministério da Saúde: https://www.gov.br/saude/

### Informações que serão documentadas na obtenção dos dados

- Nome exato do conjunto de dados.
- Sistema de origem.
- Arquivo e formato original.
- Ano de referência.
- Abrangência geográfica.
- Data de obtenção.
- Dicionário de dados.
- Quantidade de registros.
- Variáveis disponíveis.
- Limitações identificadas.

Os arquivos originais serão preservados separadamente dos arquivos tratados, permitindo rastrear as transformações realizadas.

## 5. Metodologia de desenvolvimento

O desenvolvimento será organizado em etapas sequenciais.

### Etapa 1 — Obtenção dos dados

- Identificação da base oficial.
- Consulta ao dicionário de dados.
- Download dos arquivos históricos.
- Verificação dos formatos.
- Inspeção inicial dos registros.
- Registro da procedência dos arquivos.

### Etapa 2 — Análise e preparação dos dados

- Identificação das variáveis.
- Verificação de valores ausentes.
- Identificação de registros duplicados.
- Verificação de inconsistências.
- Padronização de datas.
- Padronização de códigos geográficos.
- Avaliação de mudanças históricas no preenchimento.
- Documentação das transformações.

### Etapa 3 — Modelagem conceitual

Construção do Modelo Entidade-Relacionamento (MER).

Nesta etapa serão identificadas:

- Entidades.
- Atributos.
- Relacionamentos.
- Cardinalidades.
- Regras de negócio.

O modelo será construído a partir da estrutura efetivamente encontrada nos dados e de seu dicionário.

### Etapa 4 — Modelagem lógica

Transformação do modelo conceitual em estrutura relacional.

Serão definidos:

- Tabelas.
- Colunas.
- Chaves primárias (PK).
- Chaves estrangeiras (FK).
- Relacionamentos.
- Normalização.
- Restrições de integridade.

### Etapa 5 — Modelagem física

Implementação da estrutura no MySQL.

Serão definidos:

- Tipos de dados.
- Tamanho dos campos.
- Restrições NOT NULL.
- Restrições UNIQUE.
- Restrições CHECK, quando aplicáveis.
- Chaves primárias e estrangeiras.
- Índices.
- Relacionamentos.
- Scripts de criação do banco.

### Etapa 6 — Importação dos dados

- Preparação dos arquivos para importação.
- Conversão dos formatos, quando necessária.
- Carregamento dos registros.
- Verificação da quantidade importada.
- Validação das chaves.
- Verificação de duplicidades.
- Conferência da integridade dos dados.

### Etapa 7 — Consultas SQL

Desenvolvimento de consultas para:

- Contagem de notificações.
- Distribuição por ano.
- Distribuição por região.
- Comparação entre unidades federativas.
- Identificação de tendências temporais.
- Identificação de sazonalidade.
- Agrupamentos e sumarizações.
- Cálculo de indicadores epidemiológicos, quando os denominadores adequados estiverem disponíveis.

### Etapa 8 — Análise e visualização

Produção de tabelas, gráficos e indicadores para interpretar os resultados.

### Etapa 9 — Atualização progressiva

Incorporação dos dados de 2026 e dos anos seguintes, mantendo a padronização e documentando eventuais mudanças na estrutura das bases.

## 6. Estrutura preliminar do banco de dados

A estrutura definitiva será estabelecida após a inspeção dos arquivos originais.

As dimensões que serão investigadas incluem:

| Dimensão | Informações de interesse |
|---|---|
| Temporal | Ano, mês e data de notificação |
| Geográfica | Município, estado e região |
| Epidemiológica | Classificação e evolução dos casos |
| Demográfica | Faixa etária e sexo, quando disponíveis |
| Assistencial | Hospitalização e evolução, quando disponíveis |

A definição das tabelas dependerá da análise das variáveis existentes e das regras de negócio.

## 7. Tecnologias e ferramentas

| Tecnologia | Aplicação |
|---|---|
| MySQL | Gerenciamento do banco de dados |
| SQL | Criação, manipulação e consulta dos dados |
| GitHub | Versionamento e documentação |
| DATASUS/SINAN | Fonte dos dados epidemiológicos |
| Planilhas eletrônicas | Inspeção e preparação inicial |
| Ferramentas de análise | Exploração e validação dos dados |

Ferramentas adicionais poderão ser incorporadas conforme as necessidades do desenvolvimento.

## 8. Estrutura do repositório

```text
dengue-data-intelligence/
│
├── README.md
│
├── documentacao/
│   ├── fonte_dos_dados.md
│   ├── dicionario_de_dados.md
│   ├── metodologia.md
│   └── limitacoes.md
│
├── modelagem/
│   ├── modelo_conceitual/
│   │   └── mer.png
│   │
│   ├── modelo_logico/
│   │   └── modelo_logico.png
│   │
│   └── modelo_fisico/
│       └── modelo_fisico.png
│
├── dados/
│   ├── README.md
│   ├── brutos/
│   └── tratados/
│
├── sql/
│   ├── 01_create_database.sql
│   ├── 02_create_tables.sql
│   ├── 03_constraints.sql
│   ├── 04_indexes.sql
│   ├── 05_import_data.sql
│   └── 06_validation.sql
│
├── consultas/
│   ├── 01_consultas_basicas.sql
│   ├── 02_consultas_intermediarias.sql
│   ├── 03_consultas_avancadas.sql
│   └── 04_indicadores_epidemiologicos.sql
│
├── scripts/
│   ├── tratamento_dados/
│   └── importacao/
│
├── analises/
│   ├── analise_temporal/
│   ├── analise_geografica/
│   └── relatorios/
│
└── visualizacoes/
    ├── graficos/
    └── dashboards/
```

## 9. Indicadores e análises previstas

O banco de dados deverá permitir desenvolver análises como:

1. Distribuição anual das notificações de dengue.
2. Comparação da ocorrência entre as regiões brasileiras.
3. Comparação entre unidades federativas.
4. Identificação dos períodos de maior ocorrência.
5. Análise de sazonalidade.
6. Evolução histórica das notificações.
7. Distribuição por faixa etária.
8. Distribuição por sexo.
9. Análise da classificação dos casos.
10. Análise dos registros de hospitalização e evolução, quando disponíveis.

**Importante:** notificações não devem ser automaticamente interpretadas como incidência populacional. Para calcular taxas de incidência, serão necessários denominadores populacionais compatíveis com o período e a unidade geográfica analisada.

## 10. Qualidade e validação dos dados

A qualidade da base será avaliada considerando:

- Completude dos registros.
- Consistência dos campos.
- Unicidade dos registros.
- Validade das datas.
- Coerência geográfica.
- Integridade referencial.
- Valores ausentes.
- Possíveis duplicidades.
- Mudanças de classificação ao longo do tempo.

As inconsistências identificadas serão documentadas, sem excluir registros automaticamente apenas por apresentarem campos ausentes.

## 11. Segurança e responsabilidade no uso dos dados

O projeto utilizará exclusivamente dados obtidos de fontes públicas e oficiais.

Serão observados os princípios de proteção de dados e as disposições aplicáveis da Lei Geral de Proteção de Dados Pessoais (LGPD).

Não serão publicados dados pessoais identificáveis ou informações que permitam a identificação indevida de indivíduos.

Os arquivos disponibilizados no repositório deverão respeitar as condições de uso e redistribuição das respectivas fontes.

## 12. Resultados esperados

Ao final do desenvolvimento, espera-se obter:

- Banco de dados relacional estruturado em MySQL.
- Modelo conceitual documentado.
- Modelo lógico documentado.
- Modelo físico implementado.
- Base epidemiológica histórica organizada.
- Processo documentado de importação.
- Scripts SQL reproduzíveis.
- Consultas para exploração dos dados.
- Indicadores epidemiológicos.
- Gráficos e visualizações.
- Documentação técnica e metodológica.
- Processo de atualização dos dados.

## 13. Status do projeto

| Etapa | Situação |
|---|---|
| Definição do tema | Concluída |
| Definição do escopo | Concluída |
| Identificação da fonte | Definida |
| Obtenção dos arquivos | Pendente |
| Inspeção dos dados | Pendente |
| Modelo conceitual | Pendente |
| Modelo lógico | Pendente |
| Modelo físico | Pendente |
| Implementação MySQL | Pendente |
| Importação dos registros | Pendente |
| Validação | Pendente |
| Consultas SQL | Pendente |
| Análise epidemiológica | Pendente |
| Visualizações | Pendente |

O status será atualizado conforme cada etapa for concluída.

## 14. Licença e atribuição

O código desenvolvido neste projeto poderá ser disponibilizado sob a licença MIT, desde que respeitadas as condições de utilização das bases de dados de terceiros.

Os dados epidemiológicos permanecem sujeitos às condições de disponibilização e uso estabelecidas pelos respectivos órgãos responsáveis.

## 15. Autor

**Luiz Paulo José da Silva**

Projeto desenvolvido para fins de aprendizagem, construção de portfólio e aplicação de conhecimentos em Banco de Dados, Ciência de Dados e análise de informações epidemiológicas.

**Área de interesse:**
- Ciência de Dados.
- Banco de Dados.
- Bioestatística.
- Epidemiologia.
- Informática em Saúde.
- Análise de Dados Ambientais e Biológicos.

---

### Dengue Data Intelligence Brazil

*Transformando dados epidemiológicos em informação para compreender a saúde pública.*

**Repositório:** `dengue-data-intelligence`

**Desenvolvimento:** 2026–2027 (previsão inicial).

