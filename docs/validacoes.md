# Validações técnicas — LoyaltyBI

## 1. Objetivo

Documentar os controles de qualidade dos dados, integridade referencial, modelagem dimensional e consistência dos indicadores utilizados no LoyaltyBI.

As validações foram realizadas utilizando Power Query, consultas DAX e inspeção dos relatórios no Power BI Desktop.

## 2. Validação do processo ETL

A consulta `auditoria_etl` foi desenvolvida em linguagem M para comparar a quantidade esperada de registros com a quantidade obtida após o processamento dos dados.

| Tabela | Esperado | Obtido | Status |
|---|---:|---:|---|
| dim_cliente | 12.001 | 12.001 | OK |
| dim_loja | 8 | 8 | OK |
| dim_categoria | 12 | 12 | OK |
| dim_campanha | 1 | 1 | OK |
| dim_recompensa | 4 | 4 | OK |
| fato_vendas | 150.000 | 150.000 | OK |
| fato_selos | 38.499 | 38.499 | OK |
| fato_resgates | 472 | 472 | OK |
| **Total** | **201.001** | **201.001** | **OK** |

### Resultado

Todas as oito tabelas de origem apresentaram a quantidade esperada de registros.

A validação de volumetria não apresentou divergências entre os valores esperados e obtidos.

Esse controle não substitui testes de duplicidade, integridade referencial ou consistência das regras de negócio.

## 3. Integridade referencial

Foram realizados controles para identificar registros órfãos entre as tabelas do modelo.

| Controle | Registros órfãos | Status |
|---|---:|---|
| Vendas — Cliente | 0 | OK |
| Vendas — Loja | 0 | OK |
| Vendas — Categoria | 0 | OK |
| Selos — Cliente | 0 | OK |
| Resgates — Cliente | 0 | OK |
| Resgates — Recompensa | 0 | OK |
| Selos — Venda | 0 | OK |

### Evidência

![Auditoria do modelo](../assets/model/auditoria_modelo.png)

### Resultado

Não foram identificados registros órfãos nos sete controles executados.

## 4. Modelagem dimensional

O modelo dimensional foi estruturado com tabelas fato e dimensão, permitindo o compartilhamento de dimensões entre diferentes processos de negócio.

### Tabelas dimensão

- dim_calendario
- dim_cliente
- dim_loja
- dim_categoria
- dim_campanha
- dim_recompensa

### Tabelas fato

- fato_vendas
- fato_selos
- fato_resgates

### Características do modelo

- Relacionamentos predominantemente de um para muitos.
- Direção de filtro das dimensões para as tabelas fato.
- Dimensão calendário compartilhada.
- Separação dos processos de vendas, emissão de selos e resgates.
- Ocultação de chaves técnicas desnecessárias para o usuário final.

### Evidência

![Modelo dimensional](../assets/model/modelo_dimensional.png)

## 5. Validação dos indicadores DAX

As medidas foram executadas na exibição de consultas DAX do Power BI Desktop para verificar seus resultados consolidados.

### 5.1. Indicadores comerciais

| Indicador | Resultado obtido |
|---|---:|
| Faturamento | R$ 14.975.485,06 |
| Total de compras | 150.000 |
| Ticket médio | R$ 99,84 |
| Clientes ativos | 11.852 |
| CMV | R$ 11.379.850,00 |
| Lucro bruto | R$ 3.595.635,06 |
| Margem bruta | 24,01% |

### 5.2. Indicadores de fidelização

| Indicador | Resultado obtido |
|---|---:|
| Clientes elegíveis | 11.139 |
| Participantes | 7.937 |
| Clientes que atingiram a meta | 1.446 |
| Clientes que realizaram resgate | 472 |
| Taxa de adesão | 71,25% |
| Taxa de conclusão | 18,22% |
| Taxa de resgate | 32,64% |
| Conversão da campanha | 5,95% |
| Selos emitidos | 91.917 |
| Selos utilizados | 10.080 |
| Taxa de utilização de selos | 10,97% |

### 5.3. Indicadores de retenção

| Indicador | Resultado obtido |
|---|---:|
| Participantes | 7.937 |
| Clientes retidos | 5.630 |
| Clientes que não retornaram | 2.307 |
| Taxa de retenção | 70,93% |

### 5.4. Indicadores financeiros

| Indicador | Resultado obtido |
|---|---:|
| Custo operacional | R$ 45.000,00 |
| Custo das recompensas | R$ 12.086,00 |
| Receita dos resgates | R$ 5.002,80 |
| Investimento líquido | R$ 52.083,20 |
| Lucro bruto esperado | R$ 1.656.824,68 |
| Lucro bruto realizado | R$ 1.996.756,89 |
| Lucro incremental estimado | R$ 339.932,21 |
| Resultado incremental estimado | R$ 287.849,01 |
| ROI estimado | 552,67% |

## 6. Reconciliação dos indicadores

Os controles abaixo verificam a consistência aritmética dos resultados consolidados.

| Controle | Resultado esperado | Status |
|---|---:|---|
| Faturamento menos CMV | R$ 3.595.635,06 | OK |
| Faturamento dividido pelo total de compras | R$ 99,84 | OK |
| Participantes divididos pelos elegíveis | 71,25% | OK |
| Clientes que atingiram a meta divididos pelos participantes | 18,22% | OK |
| Clientes que resgataram divididos pelos participantes | 5,95% | OK |
| Clientes retidos mais clientes que não retornaram | 7.937 | OK |
| Clientes retidos divididos pelos participantes | 70,93% | OK |
| Selos emitidos menos selos utilizados | 81.837 | OK |
| Soma dos resgates por recompensa | 472 | OK |
| Custos menos receita dos resgates | R$ 52.083,20 | OK |
| Lucro realizado menos lucro esperado | R$ 339.932,21 | OK |
| Lucro incremental menos investimento líquido | R$ 287.849,01 | OK |
| Resultado incremental dividido pelo investimento líquido | 552,67% | OK |

Os resultados percentuais consideram arredondamento de duas casas decimais.

## 7. Validação temporal

A análise foi organizada em três períodos.

| Período | Intervalo | Dias |
|---|---|---:|
| Antes | Janeiro a fevereiro de 2026 | 59 |
| Durante | Março a maio de 2026 | 92 |
| Depois | Junho de 2026 | 30 |

Como os períodos possuem diferentes durações, foram utilizadas métricas normalizadas para apoiar comparações.

- Faturamento médio diário.
- Frequência mensal normalizada.
- Lucro bruto esperado ajustado pela duração da campanha.

A normalização temporal melhora a comparabilidade, mas não elimina efeitos de sazonalidade ou mudanças na composição da base de clientes.

## 8. Validação dos dashboards

### 8.1. Visão executiva

![Visão executiva](../assets/dashboard/01_visao_executiva.PNG)

Controles observados:

- Apresentação dos indicadores comerciais consolidados.
- Comparação entre os três períodos.
- Ordenação cronológica dos períodos.
- Formatação monetária e percentual.
- Disponibilidade de segmentações por período, loja e categoria.

### 8.2. Campanha

![Campanha](../assets/dashboard/02_campanha.PNG)

Controles observados:

- Apresentação das quatro etapas do funil.
- Indicadores de adesão, conclusão, resgate e conversão.
- Ordenação cronológica dos meses.
- Reconciliação dos resgates por recompensa.
- Apresentação da utilização dos selos.

### 8.3. Clientes e retenção

![Clientes](../assets/dashboard/03_clientes.PNG)

Controles observados:

- Reconciliação entre participantes, retidos e não retornantes.
- Comparação dos perfis de clientes.
- Evolução cronológica dos clientes ativos.
- Apresentação da frequência normalizada.

### 8.4. Desempenho das lojas

![Lojas](../assets/dashboard/04_lojas.PNG)

Controles observados:

- Apresentação das oito unidades.
- Ranking decrescente de faturamento.
- Comparação do ticket médio.
- Comparação entre adesão e meta.
- Apresentação do desvio da meta em pontos percentuais.

### 8.5. Impacto financeiro

![Financeiro](../assets/dashboard/05_financeiro.PNG)

Controles observados:

- Apresentação dos custos e receitas da campanha.
- Comparação entre lucro esperado e realizado.
- Reconciliação do investimento líquido.
- Apresentação do ROI estimado.
- Comunicação das limitações da metodologia financeira.

## 9. Checklist de testes funcionais

Os testes abaixo devem ser executados manualmente no Power BI Desktop antes da publicação definitiva.

| ID | Teste | Status |
|---|---|---|
| TF001 | Atualizar todas as consultas Power Query | A verificar |
| TF002 | Testar a segmentação por período | A verificar |
| TF003 | Testar a segmentação por loja | A verificar |
| TF004 | Testar a segmentação por categoria | A verificar |
| TF005 | Limpar os filtros e recuperar os totais | A verificar |
| TF006 | Testar a navegação entre as cinco páginas | A verificar |
| TF007 | Verificar o isolamento do funil em relação aos demais visuais | A verificar |
| TF008 | Verificar o contexto dos cartões globais | A verificar |
| TF009 | Validar a correspondência individual dos clientes entre as etapas do funil | A verificar |
| TF010 | Identificar a situação da recompensa sem resgates exibidos | A verificar |
| TF011 | Reabrir o arquivo PBIX após salvar | A verificar |

## 10. Limitações técnicas e analíticas

- Os dados são sintéticos.
- O modelo contempla apenas uma campanha.
- Os controles de volumetria utilizam valores esperados fixos para a base atual.
- Os controles de integridade referencial abrangem os relacionamentos auditados.
- A consistência dos totais não comprova isoladamente a correção de todos os contextos de filtro.
- A análise financeira não controla sazonalidade ou fatores externos.
- O ROI apresentado representa uma estimativa, não uma comprovação de causalidade.
- A retenção pós-campanha está limitada ao período disponível na base.

## 11. Conclusão

As validações realizadas demonstraram consistência na volumetria das tabelas, ausência de registros órfãos nos controles executados e coerência aritmética dos principais indicadores consolidados.

O projeto apresenta evidências de tratamento de dados, modelagem dimensional, desenvolvimento de medidas DAX e construção de relatórios orientados a problemas de negócio.

Os testes funcionais complementares devem ser concluídos antes da publicação definitiva.