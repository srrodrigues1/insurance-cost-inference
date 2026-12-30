# EDA, Resampling & Inferência (`insurance.csv`)

Estudo exploratório do dataset `insurance.csv`, o estudo foi conduzido com apoio do livro Estatística Prática Para Cientistas de Dados, capítulos 1 e 2.

## Principais achados

- **Média vs. mediana:** O custo médio global (`charges`) é **US$ 13.270,42** (Desvio Padrão: `12.110,01`), mas a cauda longa à direita puxa a média para cima; a **mediana (US$ 9.382,03)**, com Q1 em **US$ 4.740,29** e Q3 em **US$ 16.639,91**, reflete melhor o centro da distribuição.
- **Tabagismo e obesidade:** Fumantes (`Sim`, `n = 274`) apresentam custo médio de **US$ 32.050,23** (mediana: `34.456,35`) contra **US$ 8.434,27** (mediana: `7.345,41`) entre não fumantes (`Não`, `n = 1.064`). Registros com obesidade (`bmi >= 30`) concentram os maiores custos médicos.
- **Recorte regional:** `southeast` concentra a maior proporção de fumantes (`25%`) e custos mais elevados na comparação por região.
- **Bootstrap com reamostragem (`R = 10.000`, `smoker == "Sim"` & `obeso == True`):** Média bootstrap de **US$ 41.552,48**, erro-padrão de **US$ 498,67** e IC 99% (percentis) de **`[40.290,37; 42.835,63]`**.

## 1. Visão Geral e Distribuição de Custos (`charges`)

A base não possui valores nulos e conta com **1 registro duplicado** (mantido por ser completamente plausível existir o mesmo perfil de paciente). A distribuição de `charges` é fortemente assimétrica à direita, com cauda se estendendo acima de US$ 60.000 e sinais de multimodalidade nos custos entre `35.000 e 50.000`

![Histograma de Custos Médicos](figures/01_hist_charges.png)

Existem `139` registros acima do limite superior de Tukey (`Q3 + 1,5 × IQR = 34.489,34`, cerca de `10,39%` da base) que não devem ser descartados como erro, a análise identificou que são pacientes reais, fato que se torna muito mais evidente quando analisado o gráfico de dispersão de Fumantes Obesos.

---

## 2. Segmentação: Tabagismo, Idade e Obesidade

Ao cruzar idade e custos médicos com `smoker` e a flag de obesidade (`bmi >= 30`), a multimodalidade do histograma inicial se explica em três grandes faixas de custo. Fumantes obesos concentram os valores mais altos da distribuição, enquanto entre não fumantes a obesidade não produz o mesmo salto.

![Dispersão por perfil de risco](figures/05_scatter_risk_profile.png)

---

## 3. Recorte Regional

Na análise por região, `southeast` apresenta a maior proporção de fumantes (`25,00%`), seguida por `northeast` (`20,68%`), `northwest` (`17,85%`) e `southwest` (`17,85%`). Essa composição ajuda a explicar os custos mais elevados observados em `southeast`.

![Boxplot de custos médicos por região e tabagismo](figures/06_boxplot_region_smoker.png)

---

## 4. Inferência via Bootstrap e Normalidade

Para estimar a incerteza da média no grupo de maior risco (`smoker == "Sim"` e `bmi >= 30`), foram realizadas **10.000 reamostragens bootstrap** com reposição:

- **Média bootstrap:** `US$ 41.552,48`
- **Erro-padrão bootstrap:** `US$ 498,67`
- **IC 99% (percentis):** `[US$ 40.290,37; US$ 42.835,63]`

![Distribuição das médias bootstrap e IC 99%](figures/08_bootstrap_distribution.png)

Na comparação dos QQ plots, os custos brutos (`charges`) fogem bastante da reta normal devido à assimetria, enquanto a distribuição das médias bootstrap se aproxima muito bem da normalidade (Teorema Central do Limite).

![QQ Plots: custos brutos vs. médias bootstrap](figures/09_qqplots.png)

---

## Estrutura do repositório

```text
eda-resampling-ab-lab/
├── data/
│   └── insurance.csv
├── figures/
│   ├── 01_hist_charges.png
│   ├── 02_boxplot_charges.png
│   ├── 03_boxplot_smoker.png
│   ├── 04_scatter_age_smoker.png
│   ├── 05_scatter_risk_profile.png
│   ├── 06_boxplot_region_smoker.png
│   ├── 07_hist_risk_group.png
│   ├── 08_bootstrap_distribution.png
│   └── 09_qqplots.png
├── notebooks/
│   └── 01_eda_bootstrap.ipynb
└── README.md
```
## Próximos passos (roadmap)

- Testes de permutação para diferença entre grupos
- Experimentos e análises de testes A/B
