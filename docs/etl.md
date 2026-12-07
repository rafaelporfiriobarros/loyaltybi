# Extração e transformação dos dados

## Fonte de dados

O projeto utiliza oito arquivos CSV com codificação UTF-8, contendo informações comerciais e operacionais de uma campanha de fidelização.

## Extração

A importação foi centralizada por meio da função `fnImportarCSV` e do parâmetro `pCaminhoDados`, facilitando a portabilidade e a manutenção das consultas.

## Transformações

- Promoção dos cabeçalhos.
- Definição explícita dos tipos de dados.
- Conversão de valores monetários utilizando a cultura en-US.
- Tratamento de textos na dimensão de clientes.
- Inclusão de um membro para clientes não identificados.
- Remoção de duplicatas exatas na tabela de vendas.
- Organização das consultas em grupos funcionais.

## Qualidade dos dados

A consulta `auditoria_etl` compara a quantidade de registros processados com os controles da base de origem.

A auditoria permanece disponível no Power Query, sem carregamento no modelo semântico.

## Granularidade

- Vendas: um registro por cupom de compra.
- Selos: um registro por evento de emissão.
- Resgates: um registro por recompensa resgatada.

## Limitações

Os dados são sintéticos. Cada cupom possui uma categoria predominante, não representando os produtos individualmente.

A auditoria inicial verifica a volumetria das tabelas. Validações de integridade referencial e consistência financeira são realizadas nas etapas seguintes.