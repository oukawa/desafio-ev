# Escola de verão: Matemática Industrial e IA

**Desafio: predição e reconstrução de poluentes atmosféricos**

---

## Arquivos e variáveis

### A. Material Particulado fino (≤ 2,5 µm) – `pm25_diário.csv`

**Objetivo:** predição ao longo do tempo.

- **Resolução temporal:** diária (uma observação por dia).
- **Período:** 17/07/2018 a 21/04/2022.

| Coluna | Descrição | Unidade |
|---|---|---|
| `data` | data e hora | – |
| `mp25` | **alvo**: concentração média diária | µg/m³ |
| `temp` | temperatura do ar | °C |
| `ur` | umidade relativa | % |
| `pres` | pressão atmosférica | hPa |
| `vel_vento` | velocidade do vento | m/s |
| `dir_vento` | direção do vento | graus |
| `rad` | radiação solar global | kJ/m² |
| `chuva` | chuva | mm/h |
| `alt_cl` | altura da camada limite | m |
| `dia_semana` | 0 = segunda … 6 = domingo | – |
| `dia_juliano` | dia do ano (1 a 366) | – |
| `tempo_unix` | segundos desde 01/01/1970 | s |

### B. Poluentes regulamentados – `poluentes_horário.csv`

**Objetivo:** reconstrução de dados faltantes.

- **Resolução temporal:** horária (uma observação por hora).
- **Período:** 11/06/2024 a 22/08/2024.

| Coluna | Descrição | Unidade |
|---|---|---|
| `data` | data e hora | – |
| `o3` | ozônio superficial | µg/m³ |
| `no` | óxido nítrico | µg/m³ |
| `no2` | dióxido de nitrogênio | µg/m³ |
| `mp25` | material particulado fino (MP2,5) | µg/m³ |
| `mp10` | material particulado (MP10) | µg/m³ |
| `co` | monóxido de carbono | µg/m³ |

## Etapas

1. Carregar os dados.
2. Explorar as séries e os valores faltantes.
3. Dividir os dados em treino e validação.
4. Ajustar o modelo no treino.
5. Avaliar o modelo na validação com as métricas abaixo.
6. Entregar um código único (ou separado) que resolve A e B.

## Métricas

R², RMSE e MAPE.

---

G. Oukawa; G. Tomiasi  
LSNIA, 2026
