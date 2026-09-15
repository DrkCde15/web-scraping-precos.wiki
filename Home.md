# 💰 Web Scraping Preços

> **Toolkit de web scraping e análise de preços para e-commerce.**

O **Web Scraping Preços** coleta dados de produtos de sites de e-commerce usando seletores CSS, armazena em CSV/JSON/SQLite e gera estatísticas, gráficos e comparações de preços com uma interface CLI completa.

| | |
|---|---|
| 🐍 **Stack** | Python 3.x |
| 🕷️ **Scraping** | requests + BeautifulSoup |
| 🗄️ **Banco** | SQLite (via SQLAlchemy) |
| 📊 **Análise** | pandas, matplotlib, seaborn |
| ⚡ **CLI** | argparse (built-in) |

---

## 🚀 Getting Started

### Pré-requisitos

- Python 3.x
- pip

### Instalação

```bash
# Clonar
git clone https://github.com/DrkCde15/web-scraping-precos.git
cd 01-web-scraping-precos

# Criar ambiente virtual
python -m venv .venv
source .venv/bin/activate

# Instalar dependências
pip install -r requirements.txt
```

### Uso Básico

```bash
# Scrape de livros
python -m src scrape \
  --url "https://books.toscrape.com/" \
  --name-selector "h3 a" \
  --price-selector "p.price_color" \
  --fonte "books.toscrape.com" \
  --max-pages 5 \
  --output "data/books.csv" \
  --save-db

# Análise
python -m src analyze --input "data/books.csv" --output-dir "outputs/books"

# Relatório
python -m src report --input "data/books.csv"
```

---

## ⌨️ CLI Reference

### Comandos

| Comando | Descrição |
|---------|-----------|
| `scrape` | Coleta produtos de um site |
| `analyze` | Gera estatísticas e gráficos |
| `report` | Gera relatório em texto |
| `db-import` | Importa CSV para SQLite |
| `db-list` | Lista produtos com filtros |
| `db-sources` | Lista fontes distintas no DB |
| `db-clear` | Deleta todos os registros |

### Parâmetros do `scrape`

| Parâmetro | Descrição | Default |
|-----------|-----------|---------|
| `--url` | URL inicial | *obrigatório* |
| `--name-selector` | CSS selector para nome | *obrigatório* |
| `--price-selector` | CSS selector para preço | *obrigatório* |
| `--fonte` | Nome da fonte/site | — |
| `--max-pages` | Páginas máximas (0=todas) | `1` |
| `--output` | Caminho do CSV | `data/produtos.csv` |
| `--delay` | Delay entre requests (seg) | `1.0` |
| `--append` | Adicionar ao CSV existente | `false` |
| `--save-db` | Salvar também no SQLite | `false` |
| `--db-path` | Caminho do SQLite | `data/produtos.db` |

### Exemplos

```bash
# Scrape com todas as páginas
python -m src scrape \
  --url "https://books.toscrape.com/" \
  --name-selector "h3 a" \
  --price-selector "p.price_color" \
  --max-pages 0 \
  --output "data/all_books.csv"

# Análise com filtros
python -m src db-list --fonte "books.toscrape.com" --min-price 10 --max-price 50

# Relatório completo
python -m src report --input "data/books.csv"
```

---

## 🏗️ Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Web Sites     │────▶│  ProductScraper  │────▶│  CSV / JSON /   │
│   (HTML)        │     │  (requests +     │     │  SQLite         │
│                 │     │  BeautifulSoup)  │     │                 │
└─────────────────┘     └─────────────────┘     └────────┬────────┘
                                                         │
                                                         ▼
                                                ┌─────────────────┐
                                                │   analyze.py    │
                                                │  (pandas +      │
                                                │  matplotlib +   │
                                                │  seaborn)       │
                                                └────────┬────────┘
                                                         │
                                                         ▼
                                                ┌─────────────────┐
                                                │   Outputs       │
                                                │  (PNG charts,   │
                                                │  CSV, reports)  │
                                                └─────────────────┘
```

### Componentes

| Componente | Função |
|------------|--------|
| `ProductScraper` | Coleta dados com retry + backoff exponencial |
| `DatabaseManager` | CRUD no SQLite com dedup por URL |
| `analyze.py` | Estatísticas e gráficos |
| `cli.py` | Interface CLI com argparse |

---

## 🗄️ Database Schema

### Tabela `produtos`

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| id | INTEGER PK | ID único (autoincrement) |
| nome | VARCHAR(500) | Nome do produto |
| preco | FLOAT | Preço |
| url | VARCHAR(2000) | URL do produto |
| fonte | VARCHAR(200) | Site de origem |
| data_coleta | DATETIME | Data da coleta (UTC) |

### Funcionalidades

- Inserção com detecção de duplicatas por URL
- Importação de CSV com dedup
- Consultas com filtros (fonte, faixa de preço, busca, ordenação, limite)
- Listagem de fontes com contagem

---

## 📊 Analysis Features

### Estatísticas Descritivas

- Média, mediana, desvio padrão
- Mínimo, máximo
- Quartis (Q1, Q3)
- Contagem total

### Gráficos

| Tipo | Descrição |
|------|-----------|
| 📊 Histograma | Distribuição de preços |
| 📦 Boxplot | Dispersão e outliers |
| 📊 Barras | Top N mais caros/baratos |
| 🗺️ Pizza | Proporção por fonte |
| 📈 Comparação | Preços entre sites |

---

## 📁 Estrutura do Projeto

```
web-scraping-precos/
├── 📄 requirements.txt
├── 📦 src/
│   ├── 🚀 __main__.py
│   ├── ⌨️ cli.py
│   ├── 🕷️ scraper.py
│   ├── 📊 analyze.py
│   ├── 🗄️ db.py
│   └── ⚙️ log_config.py
├── 📁 data/
│   ├── 📄 *.csv
│   ├── 📄 *.json
│   └── 🗄️ *.db
├── 📁 outputs/
│   └── 📊 *.png
├── 📓 notebooks/
│   └── 📓 01_exploracao.ipynb
└── 🧪 tests/
    ├── test_scraper.py
    ├── test_db.py
    └── test_analyze.py
```

---

## 🧪 Tests

```bash
# Rodar todos os testes
pytest tests/ -v

# Com cobertura
pytest tests/ --cov=src --cov-report=term-missing
```

| Arquivo | Testes | O que valida |
|---------|--------|--------------|
| `test_scraper.py` | 16 | Scraping, parsing, retry, paginação |
| `test_db.py` | 16 | CRUD, dedup, filtros |
| `test_analyze.py` | 16 | Estatísticas, gráficos |

**Total: 48 testes**

---

## 🤝 Contributing

1. Fork o projeto
2. Crie uma branch (`git checkout -b feature/nova-feature`)
3. Faça suas alterações
4. Rode os testes (`pytest tests/ -v`)
5. Commit (`git commit -m 'Adiciona nova feature'`)
6. Push (`git push origin feature/nova-feature`)
7. Abra um Pull Request