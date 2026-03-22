# ✈️ Tech Challenge Fase 3 - Machine Learning Engineering

[cite_start]Este repositório contém o projeto final da Fase 3 da pós-graduação, focado no desenvolvimento de um pipeline completo de Ciência de Dados para o setor de aviação[cite: 5, 15]. [cite_start]O objetivo principal é utilizar técnicas de Machine Learning (Supervisionado e Não Supervisionado) para analisar e prever atrasos de voos nos EUA[cite: 11, 12].

## 🎯 Objetivos do Projeto
* [cite_start]Desenvolver uma Análise Exploratória de Dados (EDA) detalhada para extrair insights sobre a malha aérea[cite: 18, 20].
* [cite_start]Construir e comparar modelos de **Classificação** para prever se um voo sofrerá atraso (superior a 15 minutos)[cite: 21, 23, 26].
* [cite_start]Aplicar **Clusterização** para agrupar aeroportos com perfis operacionais semelhantes[cite: 27, 28].
* [cite_start]Apresentar uma avaliação crítica dos resultados, discutindo as limitações dos modelos e propondo melhorias para o negócio[cite: 31, 32, 33, 34].

## 🛠️ Tecnologias e Bibliotecas Utilizadas
* **Linguagem:** Python 3
* **Manipulação de Dados:** Pandas, NumPy
* **Visualização:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn (LogisticRegression, DecisionTreeClassifier, KMeans, StandardScaler)

## 🚀 Diferenciais do Projeto (Indo Além do Básico)
[cite_start]Buscando explorar os dados de forma autônoma, este projeto implementou as seguintes melhorias[cite: 16, 35]:
1. **Investigação de Cancelamentos:** Análise separada revelando que o "Clima" é o fator predominante para o cancelamento e desvio de voos.
2. [cite_start]**Feature Engineering:** Criação de variáveis derivadas essenciais para o modelo, como `PERIODO_DIA` (Manhã, Tarde, Noite, Madrugada) e `MES_CRITICO` (identificando sazonalidade de férias e tempestades)[cite: 37, 40].
3. [cite_start]**Mapeamento de Riscos Visuais:** Geração de Heatmaps cruzando Companhias Aéreas e Dias da Semana para identificar horários e rotas críticas[cite: 38, 46].

## 🧠 Modelagem e Principais Conclusões

### 1. Modelagem Supervisionada (Classificação)
Foram testados os algoritmos de **Regressão Logística** e **Árvore de Decisão**. 
* **O Desafio:** Os dados originais apresentavam forte desbalanceamento (muito mais voos no horário do que atrasados). O modelo inicial apresentava alta acurácia (82%), mas falhava em detectar os atrasos reais.
* **A Solução:** Aplicação de balanceamento de classes (`class_weight='balanced'`).
* **Conclusão Crítica:** O modelo ajustado conseguiu prever quase 60% dos atrasos (aumento significativo no Recall). No entanto, a precisão permaneceu baixa devido à limitação das variáveis contextuais (Mês, Dia). *Próximo passo proposto:* Integrar o modelo a uma API meteorológica em tempo real para aumentar a precisão.

### 2. Modelagem Não Supervisionada (Clusterização)
[cite_start]Foi aplicado o algoritmo **K-Means** (com dados padronizados via `StandardScaler`) para agrupar a origem dos voos[cite: 28]. [cite_start]O algoritmo identificou 4 perfis claros de aeroportos[cite: 48]:
* **Cluster 0 (Massa Regional):** Aeroportos medianos com atrasos moderados.
* **Cluster 1 (Grandes Centros):** Alto volume de voos e gargalos de infraestrutura, gerando altos atrasos.
* **Cluster 2 (Pequenos e Eficientes):** Baixo volume de tráfego, resultando em operações rápidas e os menores índices de atraso.
* **Cluster 3 (Mega-Hubs Caóticos):** O topo da cadeia de tráfego aéreo, onde o volume colossal de voos gera a pior média de atrasos do país.

## 💻 Como executar este projeto localmente
1. Clone este repositório.
2. [cite_start]Certifique-se de ter os arquivos `flights.csv`, `airports.csv` e `airlines.csv` na raiz do projeto (devido ao limite de tamanho do GitHub, a base completa de voos precisa ser baixada localmente)[cite: 13, 52].
3. Instale as dependências: `pip install pandas numpy matplotlib seaborn scikit-learn`
4. Execute o notebook `analise_dados.ipynb` em seu ambiente Jupyter ou VS Code.