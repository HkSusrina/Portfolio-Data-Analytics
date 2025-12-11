# 📊 Case Study: Bellabeat - Análise de Dados de Saúde e Fitness

Este projeto faz parte do **Google Data Analytics Professional Certificate**.
O objetivo foi analisar dados de dispositivos inteligentes (Fitbit) para identificar oportunidades de crescimento para a empresa Bellabeat.

**Foco Principal do Projeto:** Limpeza de Dados (Data Cleaning), Tratamento de Inconsistências e Análise Exploratória.

---

## 🛠️ Ferramentas Utilizadas
* **Linguagem:** R
* **Bibliotecas:** `tidyverse`, `janitor`, `lubridate`, `ggplot2`
* **IDE:** RStudio / Kaggle Notebooks

---

## 🧹 O Processo de Limpeza e Organização (Data Cleaning)
A base de dados original continha 18 arquivos CSV com registros de 30 usuários. O foco principal do trabalho foi garantir a integridade dos dados antes da análise.

**Principais Desafios Resolvidos:**
1.  **Padronização de Datas:** Identifiquei que os arquivos de "Sono" estavam com formatos de hora inconsistentes (AM/PM misturado com 24h). Criei uma função de parsing personalizada no R para corrigir e unificar esses formatos.
2.  **Unificação de Tabelas (Joins):** Consolidei três tabelas diferentes (Atividade Diária, Calorias e Intensidades) em um único dataset mestre usando `FULL JOINS` baseados no ID do usuário e Data.
3.  **Remoção de Duplicatas e Nulos:** Limpeza de linhas repetidas e tratamento de valores ausentes para não enviesar a média estatística.

---

## 📈 Principais Insights
Após a organização, a análise revelou:
* **Padrão Semanal:** Existe uma queda de engajamento no uso do dispositivo no meio da semana.
* **Segmentação:** Através de Clusterização (K-Means), identificamos 3 perfis de usuários: Sedentários, Moderados e "Heavy Users".
* **Correlação Sono x Atividade:** Identificou-se que apenas caminhar mais não garante melhor qualidade de sono, sugerindo a necessidade de funcionalidades específicas de relaxamento no app.

---

## 📂 Estrutura dos Arquivos
* `notebook.ipynb`: O código completo com todo o processo de limpeza e análise.
* `relatorio_final.pdf`: Visualizações e conclusões de negócio.

---
*Autor: Everton Harsczaruk | Projeto desenvolvido para fins educacionais e portfólio.*
