# CrewAI Real Estate Multi-Agent System

> Sistema multi-agentes construído com **CrewAI** e **LangChain** para busca de imóveis, análise de tendências de mercado, monitoramento de notícias, simulação de financiamento e geração de relatórios personalizados.

![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white)
![CrewAI](https://img.shields.io/badge/CrewAI-Multi--Agent-FF4B4B?style=flat-square)
![OpenAI](https://img.shields.io/badge/OpenAI-LLM-412991?style=flat-square&logo=openai&logoColor=white)

## Visão Geral

Este projeto orquestra uma equipe de **5 agentes especializados** trabalhando em **processo hierárquico (`Process.hierarchical`)** sob a coordenação de um `manager_llm` para gerar um relatório imobiliário completo a partir do perfil desejado pelo cliente (cidade, tipo de imóvel e faixa de preço).

## Arquitetura dos Agentes

| Agente | Função | Ferramenta |
| :--- | :--- | :--- |
| **Corretor de Imóveis** | Busca imóveis compatíveis na base de dados | `CSVSearchTool` (`files/imoveis.csv`) |
| **Analista de Mercado** | Avalia tendências de valorização/desvalorização por cidade | `TendenciaPrecosImoveisTool` (`BaseTool` customizada) |
| **Analista de Notícias** | Pesquisa notícias recentes sobre o setor imobiliário | `DuckDuckGoSearchResults` |
| **Consultor Financeiro** | Compara modalidades de financiamento, taxas e prazos | Raciocínio LLM |
| **Redator de Relatórios** | Consolida todas as análises em um relatório final em Markdown | Contexto das tarefas anteriores |

## Estrutura do Projeto

```text
crewai-real-estate-agents/
├── files/
│   └── imoveis.csv               # Base sintética gerada pelo script imoveis.py
├── imoveis.py                    # Gerador de dados fictícios de imóveis
├── recomendacao_imoveis.ipynb    # Definição dos agentes, tasks, tools e execução da Crew
├── requirements.txt              # Dependências do projeto
├── .env.example                  # Modelo de variáveis de ambiente
└── .gitignore
```

## Como Executar Localmente

```bash
# 1. Clone o repositório
git clone [https://github.com/ThaylorSouza/crewai-real-estate-agents.git](https://github.com/SEU-USUARIO/crewai-real-estate-agents.git)
cd crewai-real-estate-agents

# 2. Crie e ative o ambiente virtual
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Linux/Mac:
source .venv/bin/activate

# 3. Instale as dependências
pip install -r requirements.txt

# 4. Configure a chave da API da OpenAI
cp .env.example .env
# Edite o arquivo .env e adicione sua OPENAI_API_KEY

# 5. Gere a base de imóveis
python imoveis.py
```

Depois, abra o notebook `recomendacao_imoveis.ipynb` no VS Code ou Jupyter e execute as células para gerar o relatório final.
````[cite: 6, 7, 8]

Lembre-se apenas de trocar `SEU-USUARIO` pelo seu nome de usuário do GitHub antes de fazer o `git push`.
