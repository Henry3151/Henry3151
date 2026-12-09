<!-- ═════════════════════════════  HEADER  ═════════════════════════════ -->
<p align="center">
  <img src="banner-postech.svg" alt="Henrique Silva — Machine Learning Engineer" width="100%"/>
</p>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&duration=3200&pause=900&color=ED145B&center=true&vCenter=true&width=760&lines=Modelos+de+cr%C3%A9dito+e+fraude+avaliados+pelo+custo+do+erro;Do+notebook+%C3%A0+produ%C3%A7%C3%A3o%3A+FastAPI%2C+Docker%2C+MLflow%2C+Airflow;Monitoramento+de+drift+com+champion%2Fchallenger;LLMOps%3A+RAG%2C+agentes%2C+avalia%C3%A7%C3%A3o+e+guardrails" alt="Typing SVG"/>
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/henrique-silva-ds"><img src="https://img.shields.io/badge/LinkedIn-henrique--silva--ds-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:henrique3151@icloud.com"><img src="https://img.shields.io/badge/E--mail-Fale%20comigo-ED145B?style=for-the-badge&logo=icloud&logoColor=white"/></a>
  <img src="https://img.shields.io/badge/Curitiba%2C%20PR-Brasil-1A0711?style=for-the-badge&logo=googlemaps&logoColor=white"/>
  <img src="https://img.shields.io/badge/Aberto%20a-Remoto%20%7C%20H%C3%ADbrido%20CWB-2EA44F?style=for-the-badge"/>
</p>

<br/>

<!-- ═════════════════════════════  SOBRE  ═════════════════════════════ -->
<table>
<tr>
<td width="58%" valign="top">

### 👋 Sobre mim

Machine Learning Engineer em formação pela **Pós-Tech em Machine Learning Engineering (FIAP + Alura)**, com **mais de 10 anos em telecomunicações** guiado por indicadores, diagnóstico de falhas e decisões rápidas sobre sistemas críticos.

Construo modelos pensando no que acontece **depois do notebook**: como o modelo é avaliado pelo custo do erro, comparado com baselines honestos, servido por API, monitorado quando o mundo muda e explicado para quem decide.

</td>
<td width="42%" valign="top">

### 🎯 Foco atual

```yaml
papel:      Machine Learning Engineer
domínio:    Risco de crédito · Fraude · Churn
produção:   APIs, MLOps e monitoramento de drift
genai:      RAG, agentes, avaliação e guardrails
aprendendo: Azure · Databricks · inglês avançado
```

</td>
</tr>
</table>

### 💎 Como eu trabalho

| | |
|---|---|
| 🎯 **Avaliação orientada a negócio** | Limiar pelo custo esperado do erro, calibração, KS/AUC/PR-AUC/Brier, intervalos de confiança por bootstrap, SHAP e fairness. |
| 🧪 **Rigor contra vazamento** | Split temporal ou estratificado com conjunto de calibração separado, imputação ajustada só no treino e a mesma função de features no treino e na API. |
| 📏 **Baselines sempre** | Todo modelo é comparado com uma regressão logística ou um dummy. Quando o ganho é pequeno, o README diz. |
| ⚙️ **Mentalidade de produção** | FastAPI em Docker, MLflow, DVC, Airflow, ONNX, Prometheus/Grafana e CI no GitHub Actions. |
| ✅ **Engenharia com qualidade** | Testes de ponta a ponta (treino → API), contratos de dados com Pandera, tipagem e lint com ruff. |

<br/>

<!-- ═════════════════════════════  PROJETOS  ═════════════════════════════ -->
## 🚀 Projetos em destaque

<table>
<tr>
<td width="50%" valign="top">

#### 🛡️ [DriftGuard](https://github.com/Henry3151/driftguard-credit-mlops)
<sub>Monitoramento de modelo de crédito · Home Credit · 307 mil clientes</sub>

- XGBoost **AUC 0,74 · KS 0,36** com corte por custo (LGD × margem)
- Drift em 6 meses de crise: **PSI · KS/χ² · MMD · ADWIN**
- Retreino challenger com guardrails: **−54% de perda realizada**
- Pandera · Evidently · Prometheus · LGPD · 28 testes

<img src="https://img.shields.io/badge/XGBoost-EB5B25?style=flat-square"/> <img src="https://img.shields.io/badge/Evidently-ED0400?style=flat-square"/> <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white"/> <img src="https://img.shields.io/badge/Pandera-4B8BBE?style=flat-square"/>

</td>
<td width="50%" valign="top">

#### 💳 [Fintech Risk Framework](https://github.com/Henry3151/Fintech-Risk-Framework)
<sub>Fraude, crédito, inadimplência e segmentação · dados públicos reais</sub>

- Fraude (0,17%): Autoencoder + XGBoost em split temporal — **PR-AUC 0,80**
- Credit Score calibrado — **AUC 0,863** (IC 95% 0,855–0,872) · SHAP · fairness
- **Cox PH** para tempo até o default — C-index 0,68
- Agente de risco com LLM independente de provedor · **70 testes**

<img src="https://img.shields.io/badge/LightGBM-02569B?style=flat-square"/> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black"/>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🧠 [Cérebro MLE](https://github.com/Henry3151/Cerebro-MLE)
<sub>RAG local + servidor MCP para desenhar arquiteturas de ML</sub>

- Descreve o problema e recebe **mapa de arquitetura, roteiro e fontes**
- O LLM decide, o Python **valida (Pydantic) e desenha** o Mermaid
- Busca BM25 em português com citações rastreáveis por fonte
- 9 arquiteturas modelo · 24 testes

<img src="https://img.shields.io/badge/MCP-000000?style=flat-square"/> <img src="https://img.shields.io/badge/RAG-BM25-6E40C9?style=flat-square"/> <img src="https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white"/> <img src="https://img.shields.io/badge/Mermaid-FF3670?style=flat-square&logo=mermaid&logoColor=white"/>

</td>
<td width="50%" valign="top">

#### 🩺 [Triagem de Laudos — NLP em produção](https://github.com/Henry3151/triagem-laudos-mlops)
<sub>Classificação de urgência servida em tempo real</sub>

- API FastAPI em Docker
- **ONNX Runtime: 117x menos latência** em processo, com paridade exata
- Retreino com Airflow · Prometheus + Grafana · CI

<img src="https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white"/> <img src="https://img.shields.io/badge/Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 📞 [Churn Prediction — Telecom](https://github.com/Henry3151/Churn_Prediction_Advanced_Models_Optimized)
<sub>Retenção de clientes com limiar pelo custo do erro</sub>

- MLP (PyTorch) **AUC 0,83**, empatada com a regressão logística
- Limiar por custo (FN R$ 500 × FP R$ 50): **−24% de custo** contra o corte 0,5
- API FastAPI · Pandera · Docker · CI · 23 testes

<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/> <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>

</td>
<td width="50%" valign="top">

#### 🛒 [Recomendador de E-commerce](https://github.com/Henry3151/recomendador-ecommerce)
<sub>Projeto em grupo · embeddings neurais com MLOps reproduzível</sub>

- 2,7 mi de eventos reais · k-core · rede de embeddings
- Pipeline DVC em 4 estágios · MLflow Registry · imagem no GHCR

<img src="https://img.shields.io/badge/DVC-945DD6?style=flat-square&logo=dvc&logoColor=white"/> <img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white"/>

</td>
</tr>
</table>

<details>
<summary><b>Outro projeto</b></summary>
<br/>

- ♠️ [**Poker AI Tournament Lab**](https://github.com/Henry3151/Poker-IA): agentes, MCCFR push/fold e avaliação estatística pareada · 318 testes · mypy strict.

</details>

<br/>

<!-- ═════════════════════════════  GENAI  ═════════════════════════════ -->
## 🤖 IA generativa e LLMOps

Conteúdo da fase mais recente da Pós-Tech. RAG, MCP e saída validada já estão no **Cérebro MLE**; o cliente independente de provedor, no **agente de risco** do Fintech Risk Framework. Avaliação, telemetria e guardrails serão o centro do projeto final da fase.

| Tema | O que estudei e pratico |
|:--|:--|
| **RAG** | Ingestão e chunking, busca lexical (BM25) e vetorial, citações rastreáveis por fonte |
| **Agentes** | LLM com ferramentas via MCP, saída estruturada validada com Pydantic, laço de correção |
| **Avaliação** | RAGAS (fidelidade, relevância da resposta, precisão do contexto) e LLM-as-a-Judge com rubricas |
| **Observabilidade** | Telemetria de prompts, latência, tokens e custo com Langfuse |
| **Guardrails** | Validação de entrada e saída, bloqueio de dados sensíveis e de respostas fora do escopo |
| **Deploy** | Cliente de LLM independente de provedor (API compatível com OpenAI, fallback local com Ollama) |

<br/>

<!-- ═════════════════════════════  STACK  ═════════════════════════════ -->
## 🧰 Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,pytorch,sklearn,postgres,docker,aws,githubactions,git,linux&theme=dark" alt="stack"/>
</p>

<div align="center">

| Área | Ferramentas |
|:--|:--|
| **Dados** | Python · Pandas · NumPy · SQL (CTEs, janelas) · BigQuery · PostgreSQL · Spark · Delta Lake · dbt |
| **Machine Learning** | scikit-learn · XGBoost · LightGBM · PyTorch · lifelines (Cox PH) · SHAP · NLP |
| **MLOps** | FastAPI · Docker · MLflow · DVC · Airflow · ONNX · Evidently · Pandera · Prometheus/Grafana · GitHub Actions |
| **IA generativa** | RAG · MCP · RAGAS · LLM-as-a-Judge · Langfuse · Ollama · Pydantic |
| **Cloud & BI** | AWS (S3, Glue, Athena) · Power BI (DAX) |

</div>

<br/>

<!-- ═════════════════════════════  FORMAÇÃO  ═════════════════════════════ -->
## 🎓 Formação & Certificações

- 🎓 **Pós-Tech em Machine Learning Engineering** — FIAP + Alura · conclusão 03/2027
- 🎓 **Gestão de Tecnologia da Informação** — UNINTER · 2024
- 📜 dbt Fundamentals (dbt Labs) · Intro e Advanced SQL (Kaggle) · Power BI com DAX (Alura)
- 🌎 Inglês intermediário — em evolução na Fluency Academy

<br/>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:07070A,60:1A0711,100:ED145B&height=110&section=footer&text=Vamos%20conversar%3F&fontSize=24&fontColor=ffffff&fontAlignY=68" width="100%"/>
</p>
