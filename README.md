# ✈️ Tech Challenge Fase 3 - Machine Learning Engineering

Este repositório contém o projeto final da Fase 3 da pós-graduação, focado no desenvolvimento de um pipeline completo de Ciência de Dados para o setor de aviação. O objetivo principal é utilizar técnicas de Machine Learning (Supervisionado e Não Supervisionado) para analisar e prever atrasos de voos nos EUA.

## 🎯 Objetivos do Projeto
* Desenvolver uma Análise Exploratória de Dados (EDA) detalhada para extrair insights sobre a malha aérea.
* Construir e comparar modelos de **Classificação** para prever se um voo sofrerá atraso (superior a 15 minutos).
* Aplicar **Clusterização** para agrupar aeroportos com perfis operacionais semelhantes.
* Apresentar uma avaliação crítica dos resultados, discutindo as limitações dos modelos e propondo melhorias para o negócio.

## 🛠️ Tecnologias e Bibliotecas Utilizadas
* **Linguagem:** Python 3
* **Manipulação de Dados:** Pandas, NumPy
* **Visualização:** Matplotlib, Seaborn
* **Machine Learning:** Scikit-Learn (LogisticRegression, DecisionTreeClassifier, KMeans, StandardScaler)

## 🚀 Diferenciais do Projeto (Indo Além do Básico)
Buscando explorar os dados de forma autônoma, este projeto implementou as seguintes melhorias:
1. **Investigação de Cancelamentos:** Análise separada revelando que o "Clima" é o fator predominante para o cancelamento e desvio de voos.
2. **Feature Engineering:** Criação de variáveis derivadas como `PERIODO_DIA` (Manhã, Tarde, Noite, Madrugada) e `MES_CRITICO` (identificando sazonalidade de tempestades de inverno e tornados).
3. **Mapeamento de Riscos Visuais:** Geração de Heatmaps cruzando Companhias Aéreas e Dias da Semana para identificar horários e rotas críticas.

## 🧠 Modelagem e Principais Conclusões

### 1. Modelagem Supervisionada (Classificação)
Foram testados os algoritmos de **Regressão Logística** e **Árvore de Decisão**. 
* **O Desafio:** Os dados originais apresentavam forte desbalanceamento (muito mais voos no horário do que atrasados). O modelo inicial apresentava alta acurácia (82%), mas falhava em detectar os atrasos reais.
* **A Solução:** Aplicação de balanceamento de classes (`class_weight='balanced'`).
* **O Teto de Informação (Random Forest):** Ficou entendido que a Árvore de Decisão obteve um resultado muito melhor, e ao evoluir a modelagem para o Random Forest em busca de maior precisão, o algoritmo estabilizou com métricas praticamente idênticas às do modelo base (cerca de 65% de Recall). Isso praticamente provou matematicamente que atingimos um "Limite de Informação/performance" do dataset, extraindo o limite máximo preditivo que as variáveis de pré-embarque poderiam oferecer + feature engineering.
* **Conclusão Crítica:** O modelo ajustado conseguiu prever quase 70% dos atrasos (aumento significativo no Recall). No entanto, a precisão permaneceu baixa devido à limitação das variáveis contextuais (Mês, Dia). *Próximo passo proposto:* Integrar o modelo a uma API meteorológica em tempo real para aumentar a precisão.

### 2. Modelagem Não Supervisionada (Clusterização)
Foi aplicado o algoritmo **K-Means** (com dados padronizados via `StandardScaler`) para agrupar a origem dos voos. O algoritmo identificou 4 perfis claros de aeroportos:
* **Cluster 0 (Massa Regional):** Aeroportos medianos com atrasos moderados.
* **Cluster 1 (Grandes Centros):** Alto volume de voos e gargalos de infraestrutura, gerando altos atrasos.
* **Cluster 2 (Pequenos e Eficientes):** Baixo volume de tráfego, resultando em operações rápidas e os menores índices de atraso.
* **Cluster 3 (Mega-Hubs Caóticos):** O topo da cadeia de tráfego aéreo, onde o volume gigantesco de voos gera a pior média de atrasos do país.

## 💻 Como executar este projeto localmente
1. Clone este repositório.
2. Certifique-se de ter os arquivos `flights.csv`, `airports.csv` e `airlines.csv` na raiz do projeto (devido ao limite de tamanho do GitHub, a base completa de voos precisa ser baixada localmente).
3. Instale as dependências: `pip install pandas numpy matplotlib seaborn scikit-learn`
4. Execute o notebook `analise_dados.ipynb` em seu ambiente Jupyter ou VS Code.