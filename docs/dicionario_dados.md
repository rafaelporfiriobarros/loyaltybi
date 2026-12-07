# Dicionário de dados
CSV UTF-8, separador vírgula, decimal ponto, datas ISO. IDs inteiros; valores monetários em BRL; metas em proporção.

## campanhas
| Campo | Tipo de origem |
|---|---|
| campanha_id | int64 |
| nome | object |
| inicio | object |
| fim | object |
| valor_por_selo | int64 |
| custo_operacional | int64 |

## categorias
| Campo | Tipo de origem |
|---|---|
| categoria_id | int64 |
| categoria | object |
| elegivel | int64 |

## clientes
| Campo | Tipo de origem |
|---|---|
| cliente_id | int64 |
| loja_preferida_id | int64 |
| perfil | object |

## lojas
| Campo | Tipo de origem |
|---|---|
| loja_id | int64 |
| loja | object |
| meta_adesao | float64 |

## recompensas
| Campo | Tipo de origem |
|---|---|
| recompensa_id | int64 |
| recompensa | object |
| selos_necessarios | int64 |
| complemento | float64 |
| custo_unitario | int64 |

## resgates
| Campo | Tipo de origem |
|---|---|
| resgate_id | int64 |
| data | object |
| cliente_id | int64 |
| loja_id | int64 |
| campanha_id | int64 |
| recompensa_id | int64 |
| selos_utilizados | int64 |
| receita_resgate | float64 |
| custo_recompensa | int64 |

## selos
| Campo | Tipo de origem |
|---|---|
| selo_id | int64 |
| venda_id | int64 |
| data | object |
| cliente_id | int64 |
| loja_id | int64 |
| campanha_id | int64 |
| selos_emitidos | int64 |

## vendas
| Campo | Tipo de origem |
|---|---|
| venda_id | int64 |
| data | object |
| cliente_id | int64 |
| loja_id | int64 |
| categoria_id | int64 |
| valor_venda | float64 |
| custo_mercadoria | float64 |
| valor_elegivel | float64 |