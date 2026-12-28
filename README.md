<h1 align="center">Olá, eu sou o Enzo 👋</h1>

<p align="center">
  Estudante de Ciência da Computação na UFF e futuro ML Engineer.<br>
  Construo pipelines de dados com machine learning, da ingestão ao dashboard, e agentes de IA com LLMs.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/enzo-mvp"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

### 🎯 Sobre mim

- 🎓 Bacharelado em Ciência da Computação na Universidade Federal Fluminense (Niterói), formatura prevista em 2029
- 🔎 Procurando **estágio em dados, IA e machine learning**, remoto ou híbrido no Rio de Janeiro e em Niterói
- 📚 Concluí o CS50's Introduction to AI with Python, de Harvard, com certificado
- 🌎 Português nativo e inglês avançado

### 🛠️ Tecnologias

**Linguagens**<br>
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)

**Engenharia de dados**<br>
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![Delta Lake](https://img.shields.io/badge/Delta%20Lake-00ADD4?style=flat-square&logo=delta&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**Bancos de dados**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

**Machine learning**<br>
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)

**Visualização e apps**<br>
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=flat-square&logo=plotly&logoColor=white)

**Agentes de IA e LLMs**<br>
![Claude](https://img.shields.io/badge/Anthropic%20SDK-191919?style=flat-square&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI%20API-412991?style=flat-square&logo=openai&logoColor=white)
![WhatsApp](https://img.shields.io/badge/WhatsApp%20Cloud%20API-25D366?style=flat-square&logo=whatsapp&logoColor=white)

---

## 📊 Projetos de Dados e Machine Learning

Desenvolvidos por mim, linha por linha, do pipeline de dados ao modelo.

### [Olist: pipeline de dados e previsão de avaliações ruins](https://github.com/EnzoMVP/olist-data-pipeline-and-review-predictor)
Lakehouse na arquitetura Medallion (bronze, silver e gold) sobre 99 mil pedidos do e-commerce Olist, com um modelo Random Forest que prevê quando um cliente vai deixar uma avaliação ruim.<br>
`Python` `SQL` `Databricks` `PySpark` `Delta Lake` `scikit-learn` `Streamlit` · [Ver dashboard](https://olist-customer-experience.streamlit.app/)

### [Detecção de anomalias em ações do S&P 500 e da B3](https://github.com/EnzoMVP/stocks-monitoring-pipeline-anomaly-detection)
Pipeline diário que coleta cotações por duas APIs, calcula features em janelas móveis e sinaliza comportamento anômalo com um Isolation Forest para cada mercado.<br>
`Airflow` `Docker` `PySpark` `PostgreSQL` `Supabase` `scikit-learn` `Streamlit` · [Ver dashboard](https://action-monitoring-pipeline-anomaly-detection-qmfhtgr5pbgjq63ju.streamlit.app/)

### [Classificador de aves da Mata Atlântica pelo canto](https://github.com/EnzoMVP/atlantic-forest-bird-identifier) (em andamento)
Ingestão de gravações da API do Xeno-canto, recorte pelo mapa de biomas do IBGE e uma CNN treinada do zero sobre espectrogramas, que identifica 39 espécies com top-1 de 0,906 no teste.<br>
`Python` `pandas` `geopandas` `SQLite` `TensorFlow` `Keras` `MLflow`

---

## 🤖 Projetos com Agentes de IA

Projetos em que construo agentes com LLMs ou desenvolvo orquestrando agentes de código.

### Geocita
<!-- Quando o repositório da Geocita ficar público, troque o título acima por: ### [Geocita](link do repositório) -->
SaaS de GEO que ajuda negócios locais a aparecer nas respostas de IAs como ChatGPT e Claude. Tem um agente que atende leads no WhatsApp com tool calling e um diagnóstico gratuito que pergunta às IAs se o negócio é citado.<br>
`Anthropic SDK` `OpenAI API` `Tool calling` `WhatsApp Cloud API` `Webhooks` `Mercado Pago`

### [Capricha](https://github.com/EnzoMVP/saas-idea)
SaaS para papelarias personalizadas: cada loja recebe pedidos por um link e gera o PDF da capa pronto para imprimir. Desenvolvido com vários agentes do Claude Code em paralelo, com a especificação como fonte da verdade, git worktrees e testes de ponta a ponta.<br>
`Next.js` `PostgreSQL` `Drizzle` `Docker` `GitHub Actions` `Playwright` `Claude Code`

### [LampRemote](https://github.com/EnzoMVP/lamp-remote-control)
Controle de lâmpada inteligente pela bandeja do Windows, com interface em PySide6 e QML e comando por voz offline. Feito com Claude Code.<br>
`Python` `PySide6` `QML` `Vosk` `pytest` `Claude Code`

---

<p align="center">
  📫 Vamos conversar? Me chama no <a href="https://www.linkedin.com/in/enzo-mvp">LinkedIn</a>.
</p>
