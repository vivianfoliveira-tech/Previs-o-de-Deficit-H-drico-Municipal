# Previsao de Deficit Hidrico Municipal

Modelo preditivo que identifica com 99.5% de acerto quais municípios brasileiros caminham para uma situação de falta de água, usando dados públicos de saneamento (SNIS) e meteorologia (INMET).

O projeto cruzou dados de 580 municípios ao longo de 8 anos, construiu uma variável target baseada em quatro critérios de risco (perdas na rede, consumo per capita, cobertura de atendimento e seca regional) e treinou um XGBoost que alcançou ROC-AUC de 0.999, validado por Cross-Validation 10-fold. A análise SHAP revelou que o histórico de deficit do município é o fator mais determinante — confirmando que o problema é crônico e estrutural, não apenas climatico.

**Pipeline completo:** Coleta via BigQuery, limpeza, EDA com storytelling, Feature Engineering (6 features criadas, incluindo a mais importante do modelo), modelagem comparativa (Random Forest vs XGBoost), validacao cruzada e explicabilidade com SHAP.

**Tecnologias:** Python, XGBoost, Scikit-learn, SHAP, Pandas, Plotly, Seaborn, Google BigQuery.
