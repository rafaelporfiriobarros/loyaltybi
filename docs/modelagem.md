# Modelagem dimensional

## Arquitetura

O modelo semântico do LoyaltyBI utiliza uma constelação de fatos, composta por três tabelas fato e seis dimensões.

As dimensões de calendário, clientes e lojas são compartilhadas entre os processos de vendas, emissão de selos e resgate de recompensas.

## Granularidade

| Tabela | Granularidade |
|---|---|
| fato_vendas | Um registro por cupom de compra |
| fato_selos | Um registro por evento de emissão de selos |
| fato_resgates | Um registro por resgate de recompensa |

## Relacionamentos

O modelo utiliza 13 relacionamentos ativos, com cardinalidade um para muitos e propagação unidirecional dos filtros, das dimensões para as tabelas fato.

Não foram estabelecidos relacionamentos diretos entre tabelas fato.

## Dimensão calendário

A dimensão calendário contempla o período de janeiro a junho de 2026 e permite análises temporais por mês, trimestre, dia da semana e fase da campanha.

## Regras analíticas

- Compras anônimas são representadas pelo cliente de identificador zero.
- Compras anônimas compõem o faturamento, mas não os indicadores de clientes identificados.
- A categoria representa a categoria predominante do cupom.
- A loja preferida do cliente é um atributo cadastral, não um relacionamento adicional.
- Comparações entre períodos devem considerar suas diferentes durações.
- Filtros de campanha e recompensa não afetam diretamente a tabela de vendas.

## Configuração do modelo semântico

- Ocultação de identificadores técnicos.
- Formatação de valores monetários e percentuais.
- Classificação cronológica dos atributos temporais.
- Desativação da data/hora automática.
- Validação de integridade referencial.