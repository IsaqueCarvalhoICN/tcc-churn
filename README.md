# Previsão de Churn de Clientes com Machine Learning

## Sobre o Projeto

Este projeto tem como objetivo a construção e avaliação de modelos de Machine Learning para **previsão de churn de clientes** (cancelamento de serviços), utilizando o dataset público *Telco Customer Churn*.

O trabalho investiga, de forma experimental, o impacto de diferentes níveis de **pré-processamento de dados (Data Wrangling)** sobre o desempenho de modelos preditivos.

Este projeto foi desenvolvido como **Trabalho de Conclusão de Curso (TCC)** na área de Data Science.

---

## Objetivo

Avaliar se diferentes estratégias de preparação de dados influenciam significativamente o desempenho de modelos de classificação aplicados à previsão de churn.

---

## 📁 Estrutura do Projeto

```text
TCC/
│
├── notebook_principal.ipynb
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
├── resultados/
│   ├── df_resultados_cv.csv
│   ├── df_resultados_teste.csv
│   └── resumo_metricas_cv.csv
└── README.md
```

---

## Metodologia

Foram definidos **3 cenários distintos de preparação de dados**:

### 🔹 Cenário 1 — Básico

* Conversões mínimas de dados
* Tratamento simples de variáveis
* Sem engenharia de atributos

### 🔹 Cenário 2 — Intermediário

* Codificação de variáveis categóricas (One-Hot Encoding)
* Tratamento de variáveis ordinais
* Estruturação via pipeline

### 🔹 Cenário 3 — Avançado

* Engenharia de atributos
* Transformações adicionais
* Pipeline completo de pré-processamento

---

## 📊 Resultados

Os experimentos indicam que:

* O impacto do pré-processamento sobre o desempenho foi **limitado**
* Não houve ganho consistente entre cenários
* A escolha do modelo teve maior influência do que o nível de preparação dos dados

Os resultados detalhados podem ser consultados na pasta:

```
/resultados
```

---

## Dataset

* **Nome:** Telco Customer Churn
* **Origem:** IBM Sample Data
* **Tipo:** Público

---

## Como Executar o Projeto

### 🔹 Pré-requisitos

* Python 3.x
* Jupyter Notebook ou Jupyter Lab

---

### 🔹 Instalação

Recomenda-se criar um ambiente virtual:

```bash
python -m venv .venv
.venv\Scripts\activate   # Windows
```

Instalar as dependências:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

---

### 🔹 Execução

1. Iniciar o Jupyter:

```bash
jupyter notebook
```

2. Abrir o arquivo:

```
notebook_principal.ipynb
```

3. Executar todas as células para reproduzir os resultados.

---

### 🔹 Observação

Os resultados já processados estão disponíveis na pasta:

```
/resultados
```

Não sendo necessário reexecutar o notebook para análise dos resultados.

---

## Tecnologias Utilizadas

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## 👨‍💻 Autor

**Isaque Carvalho**

---
