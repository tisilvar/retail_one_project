# Análise de Vendas e Sazonalidade (Simulação de Varejo)

## 📋 O Cenário
Este projeto foi desenvolvido como uma simulação prática da rotina de um Analista de Dados. O objetivo foi atuar como o responsável técnico por responder perguntas de negócio de uma diretoria fictícia sobre uma operação de varejo global, focando em entender quem compra, quando compra e o que compra.

## 🛠️ Minha Abordagem
Para entregar valor ao negócio, eu utilizei **Python (Pandas)** integrado com **SQL (SQLite)** para extrair insights diretamente da base de dados. Minha atuação focou em:

* **Engenharia de Dados:** Configurei o ambiente e criei a conexão entre Python e o banco de dados.
* **Limpeza de Dados (Data Cleaning):** Eu identifiquei registros nulos e tomei a decisão de filtrar o ano de 2009 da análise, pois percebi que os dados incompletos (apenas 23 dias) distorceriam os resultados de crescimento anual.
* **Análise de Negócio:** Descobri que **Novembro** é o mês de maior faturamento (pico pré-Natal), superando Dezembro, e identifiquei os mercados prioritários (como UK e EIRE).
* **Visualização:** Desenvolvi gráficos focados na clareza para a tomada de decisão, utilizando barras horizontais para facilitar a leitura dos rankings de produtos.

## 💻 Tecnologias que utilizei
* Python
* SQL
* Pandas
* Matplotlib
* SQLite

## 📊 Resultados

![Faturamento por mês](grafico_vendas.png)
![Produtos mais vendidos](grafico_de_produtos.png)

## 🗂️ Estrutura do projeto

```
├── data/                 # dados (não versionados, ver "Como obter os dados")
├── src/
│   ├── schema.sql        # criação das tabelas
│   ├── create_db.py      # cria o banco SQLite
│   ├── insert_data.py    # importa o CSV para a tabela sales
│   ├── check_csv.py      # checagem rápida do CSV
│   ├── queries.py        # consultas de negócio
│   └── visualization.py # gráficos (Matplotlib)
└── requirements.txt
```

## 📥 Como obter os dados

Os dados não ficam no repositório por causa do tamanho. Baixe o dataset **Online Retail II** (UCI Machine Learning Repository), converta para CSV se necessário e salve como `data/online_retail_II.csv`.

## ▶️ Como executar

```bash
python -m venv venv
venv\Scripts\activate           # Windows (no Linux/macOS: source venv/bin/activate)
pip install -r requirements.txt

python src/create_db.py         # 1. cria o banco e as tabelas
python src/insert_data.py       # 2. importa o CSV
python src/queries.py           # 3. roda as consultas
python src/visualization.py     # 4. gera os gráficos
```
