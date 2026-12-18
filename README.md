# LoyaltyBI | Business Intelligence aplicado à fidelização no varejo

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-107C41?style=flat)
![Power Query](https://img.shields.io/badge/Power%20Query-217346?style=flat)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

Projeto de Business Intelligence voltado à análise de campanhas de fidelização no varejo supermercadista, desenvolvido com Power BI, Power Query, DAX e modelagem dimensional.

## Dashboard interativo

Acesse o relatório interativo do LoyaltyBI e explore
os indicadores comerciais, operacionais e financeiros
da campanha de fidelização.

[Visualizar dashboard no Power BI](https://app.powerbi.com/view?r=eyJrIjoiNmY4YTM4ZjYtZGFkNi00NmEyLThhOGUtMmYwN2UxNmRlMGE0IiwidCI6IjY1OWNlMmI4LTA3MTQtNDE5OC04YzM4LWRjOWI2MGFhYmI1NyJ9)

## Sobre o projeto

O LoyaltyBI simula um cenário de negócio em que uma rede de supermercados utiliza campanhas de distribuição de selos e resgate de recompensas para estimular o consumo, aumentar a recorrência de compras e fortalecer o relacionamento com seus clientes.

O projeto foi desenvolvido a partir de problemas de negócio relacionados à fidelização, ao comportamento do consumidor e à mensuração de resultados comerciais.

A proposta é transformar dados transacionais em informações que apoiem as áreas de inteligência de negócios, marketing, operações e gestão comercial.

A empresa, a campanha e os dados apresentados são fictícios. Este é um projeto independente de estudo e portfólio.

## Contexto de negócio

A Rede Horizonte possui oito supermercados e realizou a campanha Colecione & Ganhe entre março e maio de 2026.

Durante a campanha, os consumidores acumularam selos por meio de suas compras, que poderiam ser utilizados para resgatar recompensas.

A análise contempla o primeiro semestre de 2026, dividido em três períodos:

| Período | Intervalo | Duração |
|---|---|---:|
| Antes | Janeiro e fevereiro | 59 dias |
| Durante | Março a maio | 92 dias |
| Depois | Junho | 30 dias |

## Problemas de negócio

O projeto busca responder às seguintes perguntas:

- O desempenho comercial melhorou durante a campanha?
- O ticket médio aumentou?
- Em qual etapa do funil ocorre a maior perda de participantes?
- Qual percentual dos selos emitidos foi utilizado?
- Quais recompensas apresentaram maior volume de resgates?
- Os participantes retornaram após o encerramento da campanha?
- Quais perfis de clientes apresentaram maior retenção?
- Quais lojas apresentaram melhor desempenho comercial e operacional?
- As unidades atingiram suas metas de adesão?
- Qual foi o retorno financeiro estimado da iniciativa?

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Power BI Desktop | Desenvolvimento dos relatórios |
| Power Query | Extração, tratamento e transformação dos dados |
| Linguagem M | Parametrização, funções e controles de qualidade |
| DAX | Desenvolvimento de medidas e indicadores |
| CSV | Armazenamento dos dados de origem |
| Git | Controle de versão |
| GitHub | Documentação e disponibilização do projeto |

## Base de dados

A base sintética contempla diferentes processos de negócio, incluindo vendas, emissão de selos e resgate de recompensas.

| Tabela | Registros |
|---|---:|
| dim_cliente | 12.001 |
| dim_loja | 8 |
| dim_categoria | 12 |
| dim_campanha | 1 |
| dim_recompensa | 4 |
| fato_vendas | 150.000 |
| fato_selos | 38.499 |
| fato_resgates | 472 |
| Total | 201.001 |

## Processo de desenvolvimento

O desenvolvimento foi organizado nas seguintes etapas:

1. Levantamento dos problemas de negócio.
2. Definição dos requisitos e indicadores.
3. Estruturação da base de dados.
4. Extração e transformação com Power Query.
5. Validação da qualidade dos dados.
6. Construção do modelo dimensional.
7. Desenvolvimento das medidas DAX.
8. Construção dos dashboards.
9. Análise dos resultados.
10. Documentação técnica e de negócio.

## ETL e qualidade dos dados

O processo de tratamento dos dados foi realizado utilizando Power Query.

Entre os recursos implementados estão:

- Parametrização do caminho dos arquivos.
- Função reutilizável para importação de CSV.
- Organização das consultas por responsabilidade.
- Definição dos tipos de dados.
- Auditoria de volumetria.
- Controles de integridade referencial.

As oito tabelas de origem apresentaram a quantidade esperada de registros.

Também foram executados sete controles de integridade referencial, sem identificação de registros órfãos nos relacionamentos auditados.

![Auditoria do modelo](assets/model/auditoria_modelo.png)

## Modelagem dimensional

O modelo foi estruturado com dimensões compartilhadas entre os processos de vendas, emissão de selos e resgates.

![Modelo dimensional](assets/model/modelo_dimensional.png)

### Tabelas fato

- fato_vendas
- fato_selos
- fato_resgates

### Tabelas dimensão

- dim_calendario
- dim_cliente
- dim_loja
- dim_categoria
- dim_campanha
- dim_recompensa

A modelagem permite analisar diferentes processos de negócio utilizando dimensões em comum, reduzindo a necessidade de relacionamentos diretos entre tabelas fato.

## Indicadores de negócio

As medidas DAX foram organizadas para atender diferentes perspectivas de análise.

| Perspectiva | Indicadores |
|---|---|
| Comercial | Faturamento, compras, ticket médio, lucro bruto e margem |
| Fidelização | Adesão, conclusão, resgate e conversão |
| Engajamento | Selos emitidos, utilizados e taxa de utilização |
| Clientes | Clientes ativos, frequência, gasto médio e retenção |
| Operacional | Ranking de lojas, metas e desvios |
| Financeira | Investimento líquido, lucro incremental e ROI estimado |

Foram utilizados recursos de contexto de filtro, agregações, contagem distinta, variáveis, cálculos temporais e comparação entre conjuntos de clientes.

## Dashboards

O relatório possui cinco páginas, organizadas de acordo com as necessidades de análise das áreas de negócio.

### 1. Visão executiva

![Visão executiva](assets/dashboard/01_visao_executiva.PNG)

Apresenta uma visão consolidada do desempenho comercial da rede, permitindo comparar os períodos anteriores, durante e posteriores à campanha.

Principais indicadores:

- Faturamento.
- Lucro bruto.
- Margem bruta.
- Total de compras.
- Ticket médio.
- Clientes ativos.

A página utiliza segmentações por período, loja e categoria.

### 2. Campanha

![Campanha](assets/dashboard/02_campanha.PNG)

Acompanha a jornada dos consumidores desde a elegibilidade até o resgate das recompensas.

Principais análises:

- Funil de fidelização.
- Taxas de adesão, conclusão, resgate e conversão.
- Evolução da emissão de selos.
- Utilização dos selos.
- Desempenho das recompensas.

### 3. Clientes e retenção

![Clientes e retenção](assets/dashboard/03_clientes.PNG)

Analisa o comportamento dos consumidores e sua recorrência de compras após o encerramento da campanha.

Principais análises:

- Retenção pós-campanha.
- Clientes que não retornaram.
- Frequência mensal normalizada.
- Evolução dos clientes ativos.
- Gasto médio por perfil.
- Retenção por perfil de cliente.

### 4. Desempenho das lojas

![Desempenho das lojas](assets/dashboard/04_lojas.PNG)

Permite comparar o desempenho comercial e operacional das oito unidades durante a campanha.

Principais análises:

- Ranking de faturamento.
- Ticket médio por unidade.
- Taxa de adesão.
- Cumprimento das metas.
- Desvio em pontos percentuais.

### 5. Impacto financeiro

![Impacto financeiro](assets/dashboard/05_financeiro.PNG)

Apresenta uma estimativa do retorno financeiro da campanha considerando os custos operacionais, as recompensas e o desempenho comercial.

Principais indicadores:

- Investimento líquido.
- Lucro incremental estimado.
- Resultado incremental estimado.
- ROI estimado.
- Lucro bruto esperado versus realizado.

## Principais resultados

| Indicador | Resultado |
|---|---:|
| Faturamento total | R$ 14.975.485,06 |
| Lucro bruto | R$ 3.595.635,06 |
| Margem bruta | 24,01% |
| Compras | 150.000 |
| Ticket médio | R$ 99,84 |
| Clientes ativos | 11.852 |
| Participantes | 7.937 |
| Taxa de adesão | 71,25% |
| Taxa de conclusão | 18,22% |
| Taxa de resgate | 32,64% |
| Conversão da campanha | 5,95% |
| Retenção pós-campanha | 70,93% |
| Utilização de selos | 10,97% |
| ROI estimado | 552,67% |

## Descobertas de negócio

### Crescimento comercial durante a campanha

O faturamento médio diário apresentou crescimento de aproximadamente 20,6% durante a campanha, enquanto o ticket médio aumentou aproximadamente 7,6%.

Após o encerramento, ambos os indicadores retornaram a patamares próximos aos observados anteriormente.

Esse comportamento indica uma associação positiva entre o período da campanha e o desempenho comercial, sem comprovar causalidade.

### Baixa conversão em resgates

Apesar da adesão de 71,25%, apenas 18,22% dos participantes atingiram a meta de selos.

A conversão final em resgates foi de 5,95%, indicando uma oportunidade de investigação na jornada de fidelização.

### Baixa utilização dos selos

Dos 91.917 selos emitidos, apenas 10.080 foram utilizados.

A taxa de utilização de 10,97% indica a necessidade de investigar possíveis barreiras entre o acúmulo e o resgate das recompensas.

### Diferenças de retenção entre os clientes

| Perfil | Retenção |
|---|---:|
| Frequente | 96,89% |
| Regular | 78,59% |
| Ocasional | 38,58% |

Os clientes ocasionais apresentaram a menor retenção, representando um segmento relevante para ações de reativação.

### Desempenho operacional

Todas as oito unidades atingiram a meta de adesão de 65%.

Entretanto, as unidades líderes em faturamento, ticket médio e adesão foram diferentes, demonstrando a importância de avaliar múltiplos indicadores.

### Retorno financeiro estimado

| Indicador | Resultado |
|---|---:|
| Investimento líquido | R$ 52.083,20 |
| Lucro incremental estimado | R$ 339.932,21 |
| Resultado incremental estimado | R$ 287.849,01 |
| ROI estimado | 552,67% |

O resultado foi estimado a partir do lucro bruto médio diário anterior à campanha, ajustado à duração do período de execução.

A metodologia não controla sazonalidade, fatores externos ou outras variáveis que possam influenciar o desempenho comercial.

## Recomendações de negócio

| Oportunidade | Recomendação |
|---|---|
| Baixa conclusão da meta | Incentivar clientes próximos da quantidade mínima de selos |
| Baixa conversão | Investigar dificuldades no processo de resgate |
| Baixa utilização de selos | Melhorar a comunicação sobre saldo e recompensas |
| Retenção dos ocasionais | Desenvolver campanhas segmentadas de reativação |
| Concentração dos resgates | Avaliar a acessibilidade das recompensas |
| Desempenho das lojas | Identificar e compartilhar boas práticas operacionais |
| Queda comercial pós-campanha | Desenvolver ações de relacionamento contínuo |

As recomendações representam hipóteses e oportunidades de melhoria que devem ser avaliadas antes de sua implementação.

## Estrutura do repositório

```text
loyaltybi/
├── assets/
│   ├── dashboard/
│   │   ├── 01_visao_executiva.PNG
│   │   ├── 02_campanha.PNG
│   │   ├── 03_clientes.PNG
│   │   ├── 04_lojas.PNG
│   │   └── 05_financeiro.PNG
│   ├── model/
│   │   ├── auditoria_modelo.png
│   │   └── modelo_dimensional.png
│   └── validacoes/
│       ├── validacao_campanha.PNG
│       ├── validacao_comercial.PNG
│       ├── validacao_financeira.PNG
│       └── validacao_temporal.PNG
├── data/
│   └── raw/
│       ├── campanhas.csv
│       ├── categorias.csv
│       ├── clientes.csv
│       ├── lojas.csv
│       ├── recompensas.csv
│       ├── resgates.csv
│       ├── selos.csv
│       └── vendas.csv
├── docs/
│   ├── analise_negocio.md
│   ├── dicionario_dados.md
│   ├── etl.md
│   ├── indicadores.md
│   ├── modelagem.md
│   ├── regras_negocio.md
│   └── validacoes.md
├── powerbi/
│   ├── LoyaltyBI.pbix
│   └── loyaltybi_theme.json
├── .gitignore
└── README.md
```

## Como executar o projeto

### Pré-requisitos

- Power BI Desktop.
- Git.

### Clonar o repositório

```bash
git clone https://github.com/rafaelporfiriobarros/loyaltybi.git
cd loyaltybi
```

### Abrir o relatório

Abra o arquivo:

```text
powerbi/LoyaltyBI.pbix
```

Para atualizar os dados:

1. Acesse Transformar dados.
2. Abra o gerenciamento de parâmetros.
3. Atualize o parâmetro `pCaminhoDados` para o diretório local correspondente aos arquivos de origem.
4. Aplique as alterações.
5. Atualize o relatório.

## Documentação

| Documento | Descrição |
|---|---|
| [Regras de negócio](docs/regras_negocio.md) | Regras e funcionamento da campanha de fidelização |
| [Dicionário de dados](docs/dicionario_dados.md) | Estrutura e descrição dos campos da base de dados |
| [ETL](docs/etl.md) | Extração, tratamento e transformação dos dados com Power Query |
| [Indicadores](docs/indicadores.md) | Definição e cálculo dos indicadores de negócio |
| [Modelagem dimensional](docs/modelagem.md) | Estrutura do modelo e relacionamentos |
| [Validações técnicas](docs/validacoes.md) | Controles de qualidade e consistência dos dados |
| [Análise de negócio](docs/analise_negocio.md) | Resultados, interpretações e recomendações |

## Limitações

- Utilização de dados sintéticos.
- Análise restrita a uma campanha.
- Períodos com diferentes durações.
- Ausência de grupo de controle.
- Ausência de controle de sazonalidade.
- Janela limitada de observação pós-campanha.
- Impossibilidade de comprovar causalidade entre a campanha e os resultados comerciais.

## Competências demonstradas

- Levantamento de requisitos de negócio.
- Definição de indicadores de desempenho.
- Extração e transformação de dados.
- Desenvolvimento em linguagem M.
- Modelagem dimensional.
- Desenvolvimento de medidas DAX.
- Validação da qualidade dos dados.
- Visualização e comunicação de informações.
- Análise de comportamento do consumidor.
- Análise de campanhas de fidelização.
- Análise financeira e operacional.
- Documentação técnica.
- Controle de versão com Git.

## Conclusão

O LoyaltyBI demonstra a aplicação de Business Intelligence na análise de campanhas de fidelização no varejo, integrando diferentes processos de negócio em um modelo analítico.

Mais do que acompanhar indicadores, o projeto busca identificar oportunidades de melhoria, formular hipóteses e apoiar decisões relacionadas ao comportamento dos consumidores, ao desempenho comercial e à rentabilidade das campanhas.

Os resultados reforçam a importância de avaliar a jornada completa de fidelização, considerando não apenas a adesão, mas também a conclusão, o resgate e a retenção dos participantes.

## Autor

**Rafael Porfirio Barros**

Projeto desenvolvido para estudo e portfólio profissional nas áreas de Business Intelligence, Analytics e Dados.

[GitHub](https://github.com/rafaelporfiriobarros)