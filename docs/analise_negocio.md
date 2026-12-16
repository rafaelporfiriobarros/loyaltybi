# Análise de negócio — LoyaltyBI

## 1. Contexto

A Rede Horizonte é uma rede fictícia de supermercados composta por oito unidades, que realizou a campanha de fidelização Colecione & Ganhe entre março e maio de 2026.

A campanha teve como objetivo estimular a recorrência de compras, aumentar o ticket médio e fortalecer o relacionamento com os consumidores por meio da distribuição de selos e do resgate de recompensas.

O LoyaltyBI foi desenvolvido para acompanhar o desempenho comercial, operacional e financeiro dessa iniciativa.

Os dados utilizados são sintéticos e foram elaborados exclusivamente para fins de estudo e portfólio.

## 2. Objetivos da análise

- Avaliar o comportamento comercial antes, durante e depois da campanha.
- Identificar gargalos no funil de fidelização.
- Avaliar a utilização dos selos e o desempenho das recompensas.
- Analisar a retenção dos participantes.
- Comparar o desempenho das unidades.
- Estimar o retorno financeiro da campanha.
- Identificar oportunidades de melhoria para futuras iniciativas.

## 3. Resumo executivo

| Indicador | Resultado |
|---|---:|
| Faturamento total | R$ 14.975.485,06 |
| Lucro bruto | R$ 3.595.635,06 |
| Margem bruta | 24,01% |
| Total de compras | 150.000 |
| Ticket médio | R$ 99,84 |
| Clientes ativos | 11.852 |
| Participantes da campanha | 7.937 |
| Taxa de adesão | 71,25% |
| Taxa de conversão | 5,95% |
| Taxa de retenção | 70,93% |
| ROI estimado | 552,67% |

Os resultados indicam uma melhora no desempenho comercial durante a campanha e um retorno financeiro estimado positivo. Entretanto, a baixa conversão em resgates representa uma oportunidade relevante de melhoria.

## 4. Desempenho comercial

![Visão executiva](../assets/dashboard/01_visao_executiva.PNG)

### 4.1. Comparativo entre períodos

| Indicador | Antes | Durante | Depois |
|---|---:|---:|---:|
| Faturamento | R$ 4.426.989,28 | R$ 8.324.976,72 | R$ 2.223.519,06 |
| Faturamento médio diário | R$ 75.033,72 | R$ 90.488,88 | R$ 74.117,30 |
| Compras | 46.123 | 80.616 | 23.261 |
| Ticket médio | R$ 95,98 | R$ 103,27 | R$ 95,59 |
| Frequência mensal normalizada | 1,87 | 1,91 | 2,31 |

Como os períodos possuem durações diferentes, a comparação considera principalmente o faturamento médio diário, o ticket médio e a frequência normalizada.

### 4.2. Principais descobertas

- O faturamento médio diário aumentou aproximadamente 20,60% durante a campanha.
- O ticket médio apresentou crescimento de aproximadamente 7,60%.
- Após o encerramento, o faturamento médio diário ficou 1,22% abaixo do período anterior à campanha.
- O ticket médio retornou a um patamar próximo ao inicial.

### 4.3. Interpretação

Os resultados demonstram uma associação positiva entre o período da campanha e o desempenho comercial.

Entretanto, o crescimento observado durante a iniciativa não se manteve integralmente após seu encerramento.

### 4.4. Recomendações

- Desenvolver ações de relacionamento após o encerramento da campanha.
- Avaliar o comportamento dos participantes em períodos posteriores.
- Investigar categorias de produtos que apresentaram maior crescimento.
- Comparar os resultados com períodos equivalentes de anos anteriores.

## 5. Desempenho da campanha

![Campanha](../assets/dashboard/02_campanha.PNG)

### 5.1. Funil de fidelização

| Etapa | Clientes | Conversão em relação à etapa anterior |
|---|---:|---:|
| Elegíveis | 11.139 | — |
| Participantes | 7.937 | 71,25% |
| Atingiram a meta de selos | 1.446 | 18,22% |
| Realizaram resgate | 472 | 32,64% |

A conversão de participantes em clientes que realizaram resgate foi de 5,95%.

### 5.2. Identificação dos gargalos

O principal gargalo está entre a participação na campanha e o atingimento da meta de selos.

Dos 7.937 participantes, 6.491 não atingiram a quantidade mínima de selos considerada na medida de conclusão.

Além disso, 974 clientes atingiram a meta, mas não realizaram resgates, considerando as etapas apresentadas no funil.

### 5.3. Hipóteses

- Quantidade de selos exigida pouco acessível para determinados perfis.
- Duração insuficiente para clientes com menor frequência de compra.
- Comunicação inadequada sobre o progresso dos participantes.
- Recompensas pouco atrativas para determinados consumidores.
- Possíveis dificuldades no processo de resgate.

Essas hipóteses precisam ser investigadas antes de serem consideradas causas comprovadas.

### 5.4. Recomendações

- Comunicar periodicamente o saldo de selos aos participantes.
- Avaliar a distribuição de clientes por quantidade de selos acumulados.
- Testar ações de incentivo para clientes próximos da meta.
- Revisar a quantidade de selos exigida para cada recompensa.

## 6. Utilização de selos e recompensas

### 6.1. Utilização dos selos

| Indicador | Resultado |
|---|---:|
| Selos emitidos | 91.917 |
| Selos utilizados | 10.080 |
| Selos não utilizados | 81.837 |
| Taxa de utilização | 10,97% |

A baixa utilização dos selos reforça a necessidade de investigar as barreiras existentes entre o acúmulo e o resgate.

### 6.2. Desempenho das recompensas

| Recompensa | Resgates | Participação |
|---|---:|---:|
| Faca | 414 | 87,71% |
| Tábua | 54 | 11,44% |
| Frigideira | 4 | 0,85% |
| Total | 472 | 100% |

A faca apresentou a maior concentração de resgates.

Entretanto, a quantidade de resgates não representa necessariamente a preferência dos consumidores, pois as recompensas possuem diferentes exigências de selos e complementos financeiros.

### 6.3. Recomendações

- Avaliar a acessibilidade de cada recompensa.
- Investigar a relação entre custo, quantidade de selos e volume de resgates.
- Considerar a disponibilidade de estoque na interpretação dos resultados.
- Identificar recompensas cadastradas que não apresentaram resgates.

## 7. Clientes e retenção

![Clientes e retenção](../assets/dashboard/03_clientes.PNG)

### 7.1. Retenção pós-campanha

| Indicador | Resultado |
|---|---:|
| Participantes | 7.937 |
| Clientes que retornaram | 5.630 |
| Clientes que não retornaram | 2.307 |
| Taxa de retenção | 70,93% |

A retenção considera o retorno dos participantes no período pós-campanha disponível na base de dados.

### 7.2. Análise por perfil

| Perfil | Clientes ativos | Gasto médio | Retenção |
|---|---:|---:|---:|
| Frequente | 2.383 | R$ 2.311,76 | 96,89% |
| Regular | 5.439 | R$ 986,63 | 78,59% |
| Ocasional | 4.030 | R$ 345,51 | 38,58% |

Os clientes frequentes apresentaram maior gasto médio e maior taxa de retenção.

Os clientes ocasionais apresentaram a menor retenção, com uma diferença de 58,31 pontos percentuais em relação aos clientes frequentes.

### 7.3. Evolução dos clientes ativos

| Mês | Clientes ativos |
|---|---:|
| Janeiro | 8.422 |
| Fevereiro | 8.063 |
| Março | 8.768 |
| Abril | 8.617 |
| Maio | 8.802 |
| Junho | 8.218 |

Entre maio e junho, houve uma redução de aproximadamente 6,63% na quantidade de clientes ativos.

### 7.4. Recomendações

- Desenvolver campanhas de reativação para clientes ocasionais.
- Criar incentivos personalizados para clientes regulares.
- Preservar o relacionamento com clientes frequentes.
- Monitorar a retenção em janelas de 30, 60 e 90 dias quando novos dados estiverem disponíveis.

## 8. Desempenho das lojas

![Desempenho das lojas](../assets/dashboard/04_lojas.PNG)

### 8.1. Cumprimento das metas

| Indicador | Resultado |
|---|---:|
| Total de lojas | 8 |
| Meta de adesão | 65% |
| Lojas que atingiram a meta | 8 |
| Lojas abaixo da meta | 0 |

### 8.2. Comparativo operacional

| Loja | Faturamento durante a campanha | Ticket médio | Adesão |
|---|---:|---:|---:|
| Santo André | R$ 1.067.405,90 | R$ 103,51 | 68,92% |
| São Caetano | R$ 1.054.321,18 | R$ 104,15 | 67,10% |
| Mooca | R$ 1.042.067,11 | R$ 103,07 | 66,46% |
| São Bernardo | R$ 1.039.818,31 | R$ 103,83 | 69,14% |
| Vila Mariana | R$ 1.038.718,76 | R$ 103,32 | 67,68% |
| Ipiranga | R$ 1.035.226,18 | R$ 102,86 | 68,48% |
| Jabaquara | R$ 1.024.751,32 | R$ 103,17 | 66,95% |
| Diadema | R$ 1.022.667,96 | R$ 102,21 | 67,21% |

### 8.3. Principais descobertas

- Santo André apresentou o maior faturamento.
- São Caetano apresentou o maior ticket médio.
- São Bernardo apresentou a maior taxa de adesão.
- Mooca apresentou a menor taxa de adesão, embora tenha atingido a meta.

Os resultados demonstram que a liderança em faturamento não necessariamente corresponde à liderança em engajamento.

### 8.4. Recomendações

- Investigar as práticas operacionais da unidade de São Bernardo.
- Avaliar diferenças no perfil dos consumidores entre as unidades.
- Compartilhar boas práticas de comunicação e atendimento.
- Acompanhar indicadores de conversão e retenção por unidade.

## 9. Impacto financeiro

![Impacto financeiro](../assets/dashboard/05_financeiro.PNG)

### 9.1. Composição do investimento

| Indicador | Valor |
|---|---:|
| Custo operacional | R$ 45.000,00 |
| Custo das recompensas | R$ 12.086,00 |
| Receita dos resgates | R$ 5.002,80 |
| Investimento líquido | R$ 52.083,20 |

O investimento líquido corresponde à soma dos custos operacionais e das recompensas, descontada a receita dos resgates.

### 9.2. Resultado incremental estimado

| Indicador | Valor |
|---|---:|
| Lucro bruto esperado | R$ 1.656.824,68 |
| Lucro bruto realizado | R$ 1.996.756,89 |
| Lucro incremental estimado | R$ 339.932,21 |
| Investimento líquido | R$ 52.083,20 |
| Resultado incremental estimado | R$ 287.849,01 |
| ROI estimado | 552,67% |

### 9.3. Metodologia

O lucro bruto esperado foi estimado utilizando o lucro bruto médio diário do período anterior, multiplicado pela quantidade de dias da campanha.

O lucro incremental estimado corresponde à diferença entre o lucro bruto realizado e o lucro bruto esperado.

O resultado incremental corresponde ao lucro incremental estimado menos o investimento líquido.

O ROI corresponde à divisão do resultado incremental estimado pelo investimento líquido.

### 9.4. Interpretação

Considerando a metodologia adotada, cada real de investimento líquido apresentou um retorno líquido incremental estimado de aproximadamente R$ 5,53.

Esse resultado não representa uma comprovação de causalidade entre a campanha e o crescimento comercial.

## 10. Plano de ação

| Prioridade | Problema identificado | Ação proposta | Indicador de acompanhamento |
|---|---|---|---|
| Alta | Baixa conclusão da meta | Incentivar clientes próximos da quantidade mínima de selos | Taxa de conclusão |
| Alta | Baixa conversão em resgates | Revisar regras e comunicação de resgate | Taxa de conversão |
| Alta | Baixa retenção dos ocasionais | Desenvolver ações segmentadas de reativação | Taxa de retenção |
| Média | Concentração dos resgates | Revisar acessibilidade das recompensas | Resgates por recompensa |
| Média | Redução comercial pós-campanha | Desenvolver ações de continuidade | Faturamento médio diário |
| Média | Diferenças entre unidades | Compartilhar boas práticas operacionais | Taxa de adesão |
| Média | Incerteza do retorno incremental | Aprimorar a metodologia de avaliação financeira | ROI incremental |

## 11. Limitações da análise

- Utilização de dados sintéticos.
- Análise restrita a uma campanha.
- Períodos de análise com diferentes durações.
- Ausência de grupo de controle.
- Ausência de controle de sazonalidade e fatores externos.
- Janela limitada de observação da retenção pós-campanha.
- Ausência de pesquisas qualitativas com consumidores.
- Impossibilidade de comprovar causalidade com a metodologia financeira utilizada.

As recomendações representam oportunidades de investigação e melhoria, não resultados comprovados de intervenções realizadas.

## 12. Conclusão

A campanha Colecione & Ganhe apresentou uma associação positiva com o desempenho comercial da Rede Horizonte durante seu período de execução.

A adesão de 71,25% demonstra uma participação relevante dos clientes elegíveis. Entretanto, a conversão de apenas 5,95% dos participantes em resgates evidencia oportunidades de melhoria na jornada de fidelização.

A análise também identificou diferenças significativas de retenção entre os perfis de clientes, concentração dos resgates em uma recompensa e redução dos indicadores comerciais após o encerramento da campanha.

Embora o retorno financeiro estimado seja positivo, a metodologia utilizada não permite atribuir integralmente os resultados à campanha.

Para futuras iniciativas, recomenda-se priorizar a conclusão da meta de selos, a conversão em resgates e a retenção dos clientes ocasionais.

O LoyaltyBI demonstra como a integração de dados, a modelagem dimensional e a análise de indicadores podem apoiar decisões comerciais, operacionais e financeiras no varejo.