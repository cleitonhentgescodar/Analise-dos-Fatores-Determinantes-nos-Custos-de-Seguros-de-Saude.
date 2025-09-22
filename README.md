# 📊 Análise dos Fatores Determinantes nos Custos de Seguros de Saúde

Este repositório apresenta uma análise de dados e modelagem preditiva aplicada ao setor de seguros de saúde.  
O objetivo é identificar os principais fatores que influenciam o custo dos planos e prever valores de apólices utilizando **Machine Learning**.

## 🔍 Contexto
O dataset contém **1.338 registros** de pessoas com informações como:
- Idade  
- Índice de Massa Corporal (IMC)  
- Tabagismo  
- Número de filhos  
- Região de residência  
- Custos do seguro  

A análise busca responder à pergunta:  
👉 **O que faz o preço do seguro disparar?**

## 🛠️ Etapas do Projeto
1. **Exploração dos dados** – análise descritiva e interpretação dos fatores.  
2. **Preparação dos dados** – divisão em treino (80%) e teste (20%).  
3. **Modelagem preditiva** – treinamento de um **Random Forest Regressor**.  
4. **Ajuste de hiperparâmetros** – otimização com **GridSearchCV**.  
5. **Avaliação do modelo** – métricas de desempenho (RMSE e R²).  
6. **Importância das features** – análise dos fatores que mais impactam nos custos.  

## 📈 Principais Resultados
- **R² ≈ 0.88** no conjunto de teste → o modelo explica 88% da variância dos custos.  
- **Principais determinantes do preço**:  
  - Tabagismo 🚬  
  - Idade 📆  
  - IMC ⚖️  
- Modelo otimizado apresentou **boa capacidade de generalização**.

## 💡 Insights
- Fumantes têm custos significativamente mais altos.  
- O aumento da idade eleva os custos de forma consistente.  
- IMC elevado impacta diretamente o valor do seguro.  
- O tamanho da família e a região também influenciam, mas em menor escala.  

## 📚 Tecnologias Utilizadas
- Python  
- Pandas & NumPy  
- Scikit-learn  
- Matplotlib & Seaborn  

---

🔗 Este projeto é uma aplicação prática de **Ciência de Dados** no setor de seguros, com potencial de auxiliar empresas na precificação e indivíduos na compreensão de como suas escolhas impactam financeiramente a saúde.
