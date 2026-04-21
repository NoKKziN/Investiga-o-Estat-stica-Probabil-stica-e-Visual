# Projeto: Análise de Dados Avançada — Diabetes Dataset (Kaggle)

Projeto acadêmico da disciplina **Análise de Dados Avançada**, utilizando o dataset de diabetes disponibilizado no Kaggle:
- Dataset: `diabetes-dataset` (Kaggle)
- Link: https://www.kaggle.com/datasets/akshaydattatraykhare/diabetes-dataset

## 1. Objetivo do Projeto

Realizar um pipeline completo de **limpeza, estruturação e análise estatística/visual** em um dataset real, aplicando conceitos de:
- Tipologia de dados (Nominal, Ordinal, Intervalar, Razão)
- Sanitização (ausentes, duplicatas, correção de tipos)
- Detecção de outliers (método estatístico IQR)
- Estatística descritiva (tendência central, dispersão, forma)
- Probabilidade (marginal e condicional)
- Correlação (Pearson e Spearman)
- Visualização com boas práticas (Tufte, Gestalt, Cleveland & McGill)
- Relato de insights com interpretação de negócio

---

## 2. Estrutura do Dataset

Colunas principais (esperadas no dataset):

- `Pregnancies` — número de gestações (**Razão**)
- `Glucose` — nível de glicose no sangue (**Razão**)
- `BloodPressure` — pressão arterial (**Razão**)
- `SkinThickness` — espessura da pele (**Razão**)
- `Insulin` — nível de insulina (**Razão**)
- `BMI` — índice de massa corporal (**Razão**)
- `DiabetesPedigreeFunction` — indicador relacionado ao histórico familiar (**Razão**)
- `Age` — idade (**Razão**)
- `Outcome` — variável alvo (0 = não diabético, 1 = diabético) (**Nominal binária**)

> Observação: neste dataset, algumas colunas apresentam `0` como valor **clinicamente implausível** (ex.: glicose 0). Esses casos são tratados como **dados ausentes (missing)** durante a limpeza.

---

## 3. Parte 1 — Limpeza e Estruturação

### 3.1 Exploração inicial e tipologia
- Inspeção de `head()`, `info()`, tipos e estatísticas descritivas.
- Classificação das variáveis por escala de medição.

### 3.2 Sanitização
Principais ações:

#### (A) Valores ausentes (missing)
- Algumas colunas possuem `0` como valor inválido e são recodificadas para `NaN`:
  - `Glucose`, `BloodPressure`, `SkinThickness`, `Insulin`, `BMI`
- Em seguida, é aplicada **imputação** (preferencialmente mediana por robustez).

#### (B) Duplicatas
- Remoção de linhas duplicadas (`drop_duplicates()`), caso existam.

#### (C) Correção de tipos
- Conversão para tipos numéricos onde necessário (`to_numeric`).
- `Outcome` convertido para inteiro (`int`).

### 3.3 Colunas auxiliares de missingness (flags)
Para colunas com muitos valores ausentes (ex.: `Insulin`, `SkinThickness`), pode-se criar flags:
- `Insulin_missing` = 1 se valor original era 0/ausente; caso contrário 0  
Isso preserva informação sobre o padrão de ausência e pode ser útil em análises posteriores.

---

## 4. Parte 1 — Detecção de Outliers (IQR)

Método: **IQR (Intervalo Interquartílico)**

Para cada variável numérica:
- Calcula-se Q1, Q3 e IQR = Q3 − Q1
- Define-se:
  - Limite inferior: Q1 − 1.5 × IQR
  - Limite superior: Q3 + 1.5 × IQR
- Valores fora desses limites são considerados outliers estatísticos.

> Decisão adotada: Outliers **não são removidos automaticamente**, pois em dados clínicos valores extremos podem ser reais (ex.: IMC alto pode indicar obesidade). O tratamento é feito apenas para valores clinicamente impossíveis (como zeros inválidos).

---

## 5. Parte 2 — Análise Estatística, Probabilística e Visual

### 5.1 Análise Univariada
Para variáveis principais:
- Tendência central: **média, mediana, moda**
- Dispersão: **variância, desvio padrão, amplitude**
- Forma: **assimetria (skewness), curtose (kurtosis)**
- Visualizações:
  - **Histogramas**
  - **Boxplots**

Interpretação esperada:
- Variáveis como `Insulin` tendem a ser assimétricas (cauda longa), tornando a **mediana** mais representativa do centro.

### 5.2 Probabilidade
Exemplos de cálculos:
- Probabilidade marginal: `P(Outcome = 1)`
- Probabilidade condicional: `P(Outcome = 1 | Glucose > X)`

### 5.3 Análise Bivariada
- Correlação:
  - **Pearson** (linear)
  - **Spearman** (monótona / ordinal / não linear)
- Associação categórica → numérica:
  - Boxplots de variáveis numéricas separados por `Outcome`

### 5.4 Visualização e boas práticas
Princípios aplicados:
- **Tufte (Data-Ink Ratio)**: reduzir ruído visual, maximizar a “tinta” dos dados
- **Gestalt**: proximidade, similaridade e continuidade para melhorar leitura
- **Cleveland & McGill**: priorizar gráficos com melhor percepção (posição/comprimento > área/ângulo)

---

## 6. Como Executar (exemplo)

### 6.1 Pré-requisitos
- Python 3.10+ (recomendado)
- Bibliotecas:
  - `pandas`, `numpy`
  - `seaborn`, `matplotlib`
  - `scipy`
  - (opcional) `scikit-learn` para imputação avançada

Instalação:
```bash
pip install pandas numpy seaborn matplotlib scipy scikit-learn
```

### 6.2 Dataset
Baixe o arquivo CSV do Kaggle e coloque no projeto como, por exemplo:
- `diabetes.csv`

---

## 7. Entregas

### Entrega 1
- DataFrame limpo (ex.: `diabetes_limpo.csv`)
- Relatório técnico breve descrevendo:
  - quais correções foram feitas (zeros→NaN, imputação, duplicatas, tipos)
  - justificativas (clínicas e estatísticas)

### Entrega Final
- Relatório com:
  - estatística descritiva + interpretação
  - probabilidade marginal e condicional
  - correlações e associações
  - gráficos com boas práticas de design
  - insights relevantes ao problema (diabetes)

---

## 8. Observações Importantes

- **Zeros inválidos**: em variáveis clínicas como glicose/pressão/IMC, valores 0 geralmente significam “não medido”.
- **Outliers ≠ erro**: outliers estatísticos podem ser casos reais (e importantes) em saúde.
- **Documentação**: justificar decisões (imputação, preservação de outliers) é parte central do trabalho.

---

## 9. Autor

Projeto desenvolvido para fins acadêmicos na disciplina de **Análise de Dados Avançada**.
