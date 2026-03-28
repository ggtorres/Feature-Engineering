# 💳 QuantumFinance: Feature Engineering para Risco de Crédito

## 🎯 Contexto do Desafio

A QuantumFinance identificou que seu modelo de risco de crédito atual está defasado, resultando em uma concessão indevida de cartões para inadimplentes. O objetivo deste projeto é reformular a base de dados utilizando técnicas avançadas de Feature Engineering para construir um classificador de "Bons" vs "Maus" pagadores mais robusto.

Definição de "Mau Pagador": Clientes com atraso superior a 60 dias no pagamento da fatura durante o primeiro ano de contrato.

## 🛠️ Metodologia e Feature Engineering

O sucesso deste projeto reside no tratamento dos dados. Aplicamos um pipeline rigoroso para garantir a máxima performance da Regressão Logística:

- Imputação de Dados: Tratamento de valores ausentes para evitar perda de informações críticas.

- Encoding: Transformação de variáveis categóricas utilizando técnicas como One-Hot Encoding ou Ordinal Encoding.

- Normalização/Padronização: Ajuste de escala das variáveis para garantir a convergência do modelo linear.

- Seleção de Características: Identificação das variáveis com maior poder preditivo para reduzir ruído e complexidade.

- Consistência: Utilização de random_seed fixa para garantir que as melhorias na métrica venham do tratamento de dados, e não da variação da amostragem.

## 📊 Avaliação de Performance

Para validar as técnicas de Feature Engineering, utilizamos a Regressão Logística como modelo base. As melhorias foram medidas através de:

- Acompanhamento da evolução de métricas (Acurácia, Precisão, Recall, F1-Score).

- Análise do impacto individual de cada técnica aplicada no dataset.

- Garantia de reprodutibilidade total dos resultados.
