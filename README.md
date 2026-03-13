# Credit Card Fraud Detection: Um Estudo sobre Dados Desbalanceados

Este projeto foca na detecção de transações fraudulentas em cartões de crédito utilizando técnicas avançadas de **Machine Learning** e estratégias para lidar com **datasets altamente desbalanceados**.

## 🚀 Visão Geral do Projeto

O objetivo principal é identificar fraudes minimizando falsos positivos (clientes legítimos bloqueados) e maximizando a captura de transações fraudulentas. O projeto aborda o pipeline completo de Ciência de Dados, desde a normalização estatística até o deploy de modelos serializados.

### Tecnologias Utilizadas
* **Linguagem:** Python 3.10+
* **Manipulação de Dados:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn, Imbalanced-Learn
* **Deep Learning:** TensorFlow & Keras
* **Visualização:** Matplotlib, Seaborn
* **Serialização:** Joblib

## 📊 Metodologia

### 1. Engenharia de Atributos e Escalonamento
Como o dataset possui variáveis com escalas muito distintas, aplicamos:
* **RobustScaler:** No atributo `Amount`, para mitigar o impacto de *outliers* (compras de alto valor).
* **Min-Max Normalization:** No atributo `Time`, para comprimir o intervalo temporal entre 0 e 1.

### 2. Tratamento de Desbalanceamento
Testamos quatro abordagens para lidar com a proporção de 0,17% de fraudes:
1. **Cost-Sensitive Learning:** Atribuição de pesos diferenciados às classes (1:20).
2. **SMOTE (Oversampling):** Geração de dados sintéticos para a classe minoritária.
3. **Hybrid (SMOTE + Tomek Links):** Geração de dados sintéticos seguida de limpeza de ruído estatístico.
4. **NearMiss (Undersampling):** Redução da classe majoritária para equilibrar o dataset.

### 3. Gerenciamento de Modelos (Clean Code)
O projeto utiliza a classe `FraudModelManager`, que encapsula a lógica de treino, log de métricas e plotagem, garantindo um código modular e reutilizável.

## 📈 Resultados e Comparativos

A métrica principal de sucesso foi a **PR-AUC (Precision-Recall Area Under Curve)**.

| Modelo Final | Precisão (Fraude) | Recall (Fraude) | F1-Score |
| :--- | :--- | :--- | :--- |
| **Random Forest + SMOTE** | **95%** | **82%** | **0.88** |

### Insights Chave
* **Otimização de Threshold:** Identificamos que o limiar padrão de 0.5 não é o ideal. Ajustando para valores entre 0.25 e 0.40, conseguimos capturar mais fraudes sem elevar os falsos positivos.
* **Fracasso do Undersampling:** O método NearMiss provou-se inviável para este dataset, resultando em perda crítica de informação.

## 🛠️ Como Utilizar
1. Instale as dependências: `pip install -r requirements.txt`
2. Carregue o modelo e os scalers utilizando o `joblib`.
3. Utilize o método `predict_new_transaction` para realizar inferências.