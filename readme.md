# 📈 Stock Recommendation Agent

Um sistema multiagente de análise e recomendação de ações construído com **CrewAI**, que combina dados históricos de preços, notícias de mercado e a carteira do cliente para gerar uma recomendação fundamentada e um newsletter completo.

---

## 🧠 Visão Geral

O agente orquestra cinco especialistas de IA em sequência hierárquica:

| Agente | Papel |
|---|---|
| **Customer Stocks Manager** | Consulta a carteira do cliente no CSV |
| **Senior Stock Price Analyst** | Analisa tendência de preço via Yahoo Finance |
| **News Analyst** | Busca notícias e calcula o índice Fear & Greed |
| **Chief Stock Analyst** | Consolida os dados e emite a recomendação |
| **Stock Content Writer** | Redige o newsletter final em Markdown |

---

## 🗂️ Estrutura do Projeto

```
.
├── stock_recommendation.ipynb   # Notebook principal
├── wallet.csv                   # Carteira do cliente (necessário criar)
└── .env                         # Variáveis de ambiente (OPENAI_API_KEY)
```

### Formato esperado do `wallet.csv`

```csv
ticket,mean_price,quantity
AAPL,150.00,10
AMZN,3200.00,2
MSFT,280.50,5
```

---

## 🚀 Como Usar

### 1. Pré-requisitos

- Python 3.11+
- Conta na [OpenAI](https://platform.openai.com/) com créditos disponíveis

### 2. Instalação

```bash
pip install crewai crewai-tools langchain-community yfinance python-decouple
```

### 3. Configuração

Crie um arquivo `.env` na raiz do projeto:

```env
OPENAI_API_KEY=sua_chave_aqui
```

### 4. Criando o `wallet.csv`

Adicione as ações do cliente com o ticker, preço médio de compra e quantidade de cotas.

### 5. Executando

Abra o notebook `stock_recommendation.ipynb` e execute todas as células. A última célula dispara a crew:

```python
result = await crew.kickoff_async(inputs={'ticket': 'Give your thoughts about Amazon Stocks'})
```

---

## 📤 Saída Esperada

O sistema gera um **newsletter em Markdown** com 6 parágrafos contendo:

- Contexto geral do mercado
- Análise de tendência de preço (alta / baixa / lateral)
- Resumo das notícias e índice Fear & Greed (0–100)
- Os 3 principais motivos para a recomendação
- Recomendação final: **Buy**, **Sell** ou **Hold**

---

## 🛠️ Tecnologias

| Tecnologia | Uso |
|---|---|
| [CrewAI](https://github.com/joaomdmoura/crewAI) | Orquestração multiagente |
| [OpenAI GPT-3.5 Turbo](https://platform.openai.com/) | Modelo de linguagem dos agentes |
| [yfinance](https://github.com/ranaroussi/yfinance) | Dados históricos de preço |
| [DuckDuckGo Search](https://pypi.org/project/duckduckgo-search/) | Busca de notícias |
| [CSVSearchTool](https://docs.crewai.com/tools/CSVSearchTool) | Consulta à carteira do cliente |

---

## ⚙️ Configurações da Crew

- **Processo:** Hierárquico (`Process.hierarchical`) — o manager LLM coordena a ordem de execução
- **Memória:** Habilitada em todos os agentes
- **Max iterações:** 5 por agente, 15 no total da crew
- **Delegação:** Habilitada no Chief Stock Analyst para re-acionar agentes caso necessário

---

## ⚠️ Avisos

> Este projeto é **educacional** e **não constitui recomendação financeira real**. Sempre consulte um profissional certificado antes de tomar decisões de investimento.

> O custo de tokens pode variar dependendo do número de iterações dos agentes e do tamanho do histórico de preços retornado pelo Yahoo Finance.