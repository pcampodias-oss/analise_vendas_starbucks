# ☕ Análise de Dados em Python – Vendas da Starbucks

![Python](https://img.shields.io/badge/Python-3.14-blue?logo=python&logoColor=white)
![Status](https://img.shields.io/badge/Status-Concluído-brightgreen)
![Dados](https://img.shields.io/badge/Registros-100.000-orange)

## 📊 Dados Utilizados
A base de dados utilizada na análise foi extraída do Kaggle: [Starbucks Customer Ordering Patterns](https://www.kaggle.com/datasets/likithagedipudi/starbucks-customer-ordering-patterns).  
A base original possui **100.000 registros** de transações de pedidos de clientes da rede de cafeterias americana Starbucks.

---

## 🎯 Objetivo
O objetivo do estudo é analisar o faturamento da Starbucks referente às vendas dos anos **2024 e 2025**, bem como a relação entre o perfil dos clientes e os canais de vendas, visando um melhor direcionamento das estratégias de marketing.

---

## 👥 Público-Alvo
Os tomadores de decisão com base nas análises são:
* Gestores das equipes de **Vendas**, **Marketing** e **Operações**;
* **Alta Direção** das unidades da Starbucks nos Estados Unidos;
* **Gestor Regional** do continente Americano.

---

## ❓ Perguntas de Negócio e Indicadores
* Principais canais de venda;
* Total de vendas por região;
* Horários de pico dos pedidos (Top 5 de cada período: manhã, tarde e noite);
* Total de vendas por dia da semana;
* Total de vendas por categoria de produto;
* Índice de satisfação dos clientes;
* Faixa etária dos clientes e pedidos por canal de venda.

---

## 🛠️ Tratamentos Realizados na Base de Dados

### 1. Tradução da Base de Dados com IA
Os cabeçalhos das colunas e os valores categóricos foram traduzidos do inglês para o português brasileiro utilizando Inteligência Artificial, gerando o arquivo `starbucks_pedidos_traduzido.csv` (100.000 registros × 20 colunas).

* **Exemplos de colunas traduzidas:**
  * `customer_id` $\rightarrow$ `id_cliente`
  * `order_date` $\rightarrow$ `data_pedido`
  * `day_of_week` $\rightarrow$ `dia_semana`
  * `order_channel` $\rightarrow$ `canal_pedido`
  * `store_location_type` $\rightarrow$ `tipo_localizacao_loja`
  * `customer_age_group` $\rightarrow$ `faixa_etaria_cliente`
  * `customer_gender` $\rightarrow$ `genero_cliente`
  * `is_rewards_member` $\rightarrow$ `membro_programa_fidelidade`
  * `num_customizations` $\rightarrow$ `numero_personalizacoes`

* **Exemplos de valores categóricos traduzidos:**
  * **Dias da semana:** `Mon` $\rightarrow$ `Seg`, `Tue` $\rightarrow$ `Ter`, etc.
  * **Canais:** `Drive-Thru` $\rightarrow$ `Atendimento pelo Carro`, `Mobile App` $\rightarrow$ `Aplicativo Móvel`
  * **Regiões:** `Northeast` $\rightarrow$ `Nordeste`, `Southwest` $\rightarrow$ `Sudoeste`, etc.
  * **Categorias:** `Brewed Coffee` $\rightarrow$ `Café Coado`, `Frappuccino` $\rightarrow$ `Frappuccino`, etc.
  * **Gênero:** `Male` $\rightarrow$ `Masculino`, `Female` $\rightarrow$ `Feminino`
  * **Booleanos:** `True` $\rightarrow$ `Sim`, `False` $\rightarrow$ `Não`

### 2. Modelagem de Dados (Esquema Estrela / Star Schema)
Separação dos campos em esquema conceitual. Não foi de fato desenhado o modelo, pois não utilizamos consulta em banco de dados para a análise com Python.

* **Fato Pedido:** `id_cliente`, `id_pedido`, `data_pedido`, `hora_pedido`, `id_canal_pedido`, `tamanho_carrinho`, `numero_personalizacoes`, `gasto_total`, `tempo_atendimento_min`, `id_categoria_bebida`, `possui_alimento`, `pedido_antecipado`
* **Dimensão Cliente:** `id_cliente`, `faixa_etaria_cliente`, `genero_cliente`, `membro_programa_fidelidade`, `satisfacao_cliente`
* **Dimensão Canal de Pedido:** `id_canal_pedido`, `canal_pedido`
* **Dimensão Tempo:** `data_pedido`, `dia_semana`
* **Dimensão Loja:** `id_loja`, `tipo_localizacao_loja`, `regiao`
* **Dimensão Produto:** `id_categoria_bebida`, `categoria_bebida`

---

## 📈 Análises com Python

### Indicadores-Chave de Desempenho (KPIs) – 2024 e 2025

| Indicador | Resultado |
| :--- | :--- |
| **Faturamento Total** | **$ 1.486.677,08** |
| **Tempo Médio de Atendimento** | **5 minutos** por pedido |
| **Nota Média de Satisfação** | **3,69** (escala máxima de 5,0) |

<details>
<summary>Ver trechos de código dos KPIs</summary>

```python
# Faturamento total
faturamento_total = sum(df['gasto_total'])
print("Faturamento total:", faturamento_total)
# Saída: Faturamento total: 1486677.08

# Média tempo de atendimento
print("Tempo médio de atendimento:", round(df['tempo_atendimento_min'].mean()))
# Saída: Tempo médio de atendimento: 5

# Média índice satisfação dos clientes
print("Média do índice de satisfação dos clientes:", round(df['satisfacao_cliente'].mean(), 2))
# Saída: Média do índice de satisfação dos clientes: 3.69
```
</details>

---

### 📱 Principais Canais de Venda

```python
total_pedidos_canal_venda = resumo_por_coluna(df, "canal_pedido", coluna_valor='gasto_total')
print(total_pedidos_canal_venda)
```

| Canal do Pedido | Quantidade | Gasto Total ($) |
| :--- | :---: | :---: |
| **Aplicativo Móvel** | 42.521 | 768.610,85 |
| **Drive Thru** | 27.996 | 349.392,50 |
| **Loja** | 22.063 | 276.008,48 |
| **Quiosque** | 7.420 | 92.665,25 |

> 💡 **Insight:** O **Aplicativo Móvel** foi o canal mais utilizado pelos clientes para a realização dos pedidos, representando mais da metade do faturamento total.

---

### 🗺️ Vendas por Região

```python
total_vendas_por_regiao = resumo_por_coluna(df, "regiao", coluna_valor='gasto_total')
print(total_vendas_por_regiao)
```

| Região | Quantidade | Gasto Total ($) |
| :--- | :---: | :---: |
| **Oeste** | 22.608 | 337.395,29 |
| **Sudeste** | 20.223 | 300.627,88 |
| **Sudoeste** | 19.663 | 292.800,21 |
| **Centro-Oeste** | 19.470 | 288.626,52 |
| **Nordeste** | 18.036 | 267.227,18 |

> 💡 **Insight:** As lojas da **região Oeste** dos Estados Unidos tiveram o melhor resultado em vendas. O resultado se justifica pela maior densidade de lojas da Starbucks no país, liderada pela Califórnia (com mais de 3.000 unidades) e por Washington, estado onde a rede foi fundada.

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/8941cdb7-90e7-419c-a585-0a0bb8963179" />

 Figura 1 - Região Oeste dos EUA com as maiores lojas da Starbucks. 
 Fonte: Google Maps, imagem gerada por IA.


---

### 🥤 Vendas por Categoria de Produto

```python
total_vendas_categoria_produto = resumo_por_coluna(df, "categoria_bebida", coluna_valor='gasto_total')
print(total_vendas_categoria_produto)
```

| Categoria da Bebida | Quantidade | Gasto Total ($) |
| :--- | :---: | :---: |
| **Refrescante** | 16.808 | 249.661,53 |
| **Chá** | 16.723 | 249.342,47 |
| **Frappuccino** | 16.670 | 248.127,59 |
| **Expresso** | 16.711 | 247.606,75 |
| **Outro** | 16.547 | 246.010,35 |
| **Café Coado** | 16.541 | 245.928,39 |

> 💡 **Insight:** A categoria mais vendida foi a de **Refrescantes** (bebidas frutadas feitas com extrato de café verde, como Morango, Açaí e Pitaya com Manga). Curiosamente, mesmo sendo uma cafeteria, o café tradicional não lidera o ranking de pedidos.

---

### ⏰ Top 5 – Ranking de Horários com Maior Atendimento

| Período | Faixa de Hora | Ranking |
| :--- | :---: | :---: |
| **Manhã** | **07:00** | 1º |
| Manhã | 06:00 | 2º |
| Manhã | 08:00 | 3º |
| Manhã | 11:00 | 4º |
| Manhã | 09:00 | 5º |
| **Tarde** | **12:00** | 1º |
| Tarde | 16:00 | 2º |
| Tarde | 17:00 | 3º |
| Tarde | 15:00 | 4º |
| Tarde | 13:00 | 5º |
| **Noite** | **18:00** | 1º |
| Noite | 19:00 | 2º |
| Noite | 20:00 | 3º |
| Noite | 21:00 | 4º |
| Noite | 22:00 | 5º |

> 💡 **Insight:** Os maiores picos de atendimento concentram-se exatamente nos horários de *rush*: **07:00**, **12:00** e **18:00**.

---

### 📅 Faturamento por Dia da Semana

```python
total_vendas_dia_semana = resumo_por_coluna(df, "dia_semana", coluna_valor='gasto_total')
print(total_vendas_dia_semana)
```

| Dia da Semana | Quantidade | Gasto Total ($) |
| :--- | :---: | :---: |
| **Sábado (Sab)** | 14.443 | 216.071,00 |
| **Segunda (Seg)** | 14.386 | 213.885,86 |
| **Terça (Ter)** | 14.385 | 212.745,68 |
| **Sexta (Sex)** | 14.277 | 212.358,40 |
| **Quinta (Qui)** | 14.214 | 211.833,68 |
| **Domingo (Dom)** | 14.175 | 210.978,01 |
| **Quarta (Qua)** | 14.120 | 208.804,45 |

> 💡 **Insight:** O **Sábado** apresenta o maior volume de vendas, embora a distribuição ao longo de toda a semana seja bastante equilibrada e com baixa variação.

---

### ⭐ Índice de Satisfação dos Clientes (Distribuição por Nota)

```python
indice_cliente = contagem_por_grupo(df, 'satisfacao_cliente')
print(indice_cliente)
```

| Nota de Satisfação | Quantidade de Avaliações |
| :---: | :---: |
| **4** | 35.001 |
| **5** | 28.941 |
| **3** | 18.222 |
| **2** | 11.542 |
| **1** | 6.294 |

> 💡 **Insight:** A **nota 4** recebeu o maior volume de avaliações, indicando que o atendimento ao cliente encontra-se em um nível bom, mas com margem para melhorias (a base de dados não detalha os motivos específicos das avaliações).

---

## 📚 Fontes Complementares (Dados das Lojas)
* **Localização e endereços:** Google Maps (Diretório Oficial de Lojas Starbucks).
* **Estatísticas de distribuição por estado (2025–2026):** Relatórios de inteligência de localização da *ScrapeHero*, *xMap* e *World Population Review*.
* **Histórico e lojas icônicas:** *Starbucks Stories / Starbucks Reserve* e registros públicos da Wikipédia (*Starbucks Reserve Roastery Seattle*).

## Observação
Parte do código em Python para tratamento e consulta dos dados foram gerados por IA, de forma supervisionada. 

