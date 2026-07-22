# 🤖 Machine-Learning

> Proyectos de Inteligencia Artificial y Machine Learning desde cero

## 📋 Descripción

Colección completa de **proyectos de Machine Learning e Inteligencia Artificial** implementados en Python. Desde modelos clásicos hasta Deep Learning, con datasets, notebooks explicativos y ejemplos prácticos.

Perfecto para:
- 🎓 Aprender ML desde fundamentos
- 🔬 Experimentar con diferentes algoritmos
- 📊 Analizar datos con ML
- 🧠 Explorar Deep Learning
- 🚀 Crear modelos en producción

## 🎯 Contenido Principal

```
Machine-Learning/
├── 01-basics/
│   ├── linear_regression.ipynb
│   ├── logistic_regression.ipynb
│   ├── knn.ipynb
│   ├── decision_trees.ipynb
│   ├── svm.ipynb
│   └── naive_bayes.ipynb
├── 02-ensemble-methods/
│   ├── random_forest.ipynb
│   ├── gradient_boosting.ipynb
│   ├── xgboost.ipynb
│   ├── adaboost.ipynb
│   └── voting_classifiers.ipynb
├── 03-unsupervised-learning/
│   ├── kmeans_clustering.ipynb
│   ├── hierarchical_clustering.ipynb
│   ├── dbscan.ipynb
│   ├── pca.ipynb
│   ├── tsne.ipynb
│   └── anomaly_detection.ipynb
├── 04-nlp/
│   ├── text_preprocessing.ipynb
│   ├── word_embeddings.ipynb
│   ├── sentiment_analysis.ipynb
│   ├── text_classification.ipynb
│   ├── named_entity_recognition.ipynb
│   ├── machine_translation.ipynb
│   └── question_answering.ipynb
├── 05-computer-vision/
│   ├── image_preprocessing.ipynb
│   ├── feature_extraction.ipynb
│   ├── image_classification.ipynb
│   ├── object_detection.ipynb
│   ├── semantic_segmentation.ipynb
│   ├── face_recognition.ipynb
│   └── pose_estimation.ipynb
├── 06-deep-learning/
│   ├── neural_networks_basics.ipynb
│   ├── cnn.ipynb              # Redes Convolucionales
│   ├── rnn_lstm.ipynb         # Redes Recurrentes
│   ├── transformers.ipynb     # Transformers
│   ├── gan.ipynb              # Generative Adversarial Networks
│   ├── autoencoder.ipynb      # Autoencoders
│   └── transfer_learning.ipynb
├── 07-time-series/
│   ├── arima.ipynb
│   ├── prophet.ipynb
│   ├── lstm_forecasting.ipynb
│   ├── attention_mechanisms.ipynb
│   └── anomaly_detection_ts.ipynb
├── 08-reinforcement-learning/
│   ├── q_learning.ipynb
│   ├── deep_q_network.ipynb
│   ├── policy_gradient.ipynb
│   ├── actor_critic.ipynb
│   └── game_ai.ipynb
├── 09-projects/
│   ├── house_price_prediction/
│   ├── iris_classification/
│   ├── mnist_digit_recognition/
│   ├── stock_price_forecasting/
│   ├── customer_churn_prediction/
│   ├── sentiment_analysis_twitter/
│   ├── image_classification_cifar/
│   └── chatbot_nlp/
├── 10-utilities/
│   ├── data_preprocessing.py
│   ├── feature_engineering.py
│   ├── model_evaluation.py
│   ├── visualization.py
│   └── hyperparameter_tuning.py
├── datasets/                  # Datasets de prueba
├── models/                    # Modelos pre-entrenados
├── docs/
├── requirements.txt
├── environment.yml
└── setup.py
```

## 🚀 Características

- ✅ Notebooks Jupyter interactivos
- ✅ Explicaciones teóricas completas
- ✅ Datasets incluidos
- ✅ Visualizaciones avanzadas
- ✅ Código bien comentado
- ✅ Modelos pre-entrenados
- ✅ Ejemplos prácticos
- ✅ Guías de implementación

## 📦 Instalación

### Con Conda (Recomendado)
```bash
git clone https://github.com/DanAle910/Machine-Learning.git
cd Machine-Learning

conda env create -f environment.yml
conda activate ml-env

pip install -r requirements.txt
```

### Con pip
```bash
pip install -r requirements.txt
```

## 📚 Estructura de Aprendizaje

### Nivel 1: Fundamentos
1. **Linear Regression** - Regresión lineal
2. **Logistic Regression** - Clasificación binaria
3. **KNN** - K-Nearest Neighbors
4. **Decision Trees** - Árboles de decisión
5. **SVM** - Support Vector Machines

### Nivel 2: Métodos Avanzados
6. **Random Forest** - Ensambles de árboles
7. **Gradient Boosting** - Boosting
8. **XGBoost** - Extreme Gradient Boosting
9. **K-Means** - Clustering
10. **PCA** - Reducción de dimensionalidad

### Nivel 3: Deep Learning
11. **Neural Networks** - Redes neuronales
12. **CNN** - Convolucionales para visión
13. **RNN/LSTM** - Recurrentes para secuencias
14. **Transformers** - Arquitectura moderna
15. **GAN** - Redes generativas

### Nivel 4: Aplicaciones
16. **NLP** - Procesamiento de lenguaje natural
17. **Computer Vision** - Visión por computadora
18. **Time Series** - Series de tiempo
19. **Reinforcement Learning** - Aprendizaje por refuerzo

## 💡 Proyectos Destacados

### 1. Predicción de Precios de Casas
Dataset: Boston Housing
Algoritmo: Random Forest
Métricas: R², RMSE, MAE

### 2. Clasificación MNIST
Dataset: MNIST (dígitos manuscritos)
Algoritmo: CNN con TensorFlow
Precisión: >99%

### 3. Análisis de Sentimientos
Dataset: Tweets
Algoritmo: BERT + Fine-tuning

### 4. Pronóstico de Series de Tiempo
Dataset: Precios de acciones
Algoritmo: LSTM + Prophet

### 5. Detección de Anomalías
Dataset: Transacciones fraudulentas
Algoritmo: Isolation Forest

## 📊 Técnicas y Algoritmos

| Categoría | Algoritmos |
|-----------|----------|
| **Regresión** | Linear, Ridge, Lasso, Polynomial |
| **Clasificación** | Logistic, KNN, SVM, Decision Trees |
| **Ensambles** | Random Forest, Gradient Boosting, XGBoost |
| **Clustering** | K-Means, Hierarchical, DBSCAN |
| **Reducción** | PCA, t-SNE, UMAP |
| **Deep Learning** | CNN, RNN, LSTM, Transformers, GAN |
| **NLP** | Word2Vec, GloVe, BERT, GPT |
| **Refuerzo** | Q-Learning, Policy Gradient |

## 📚 Documentación

- [Guía de Inicio](docs/GETTING_STARTED.md)
- [Teoría de Algoritmos](docs/THEORY.md)
- [Preprocessing de Datos](docs/DATA_PREPROCESSING.md)
- [Feature Engineering](docs/FEATURE_ENGINEERING.md)
- [Evaluación de Modelos](docs/MODEL_EVALUATION.md)

## 🤝 Contribuciones

Contribuciones bienvenidas:
- Nuevos proyectos
- Notebooks mejorados
- Datasets adicionales

## 📄 Licencia

MIT License - Ver [LICENSE](LICENSE)

## 📞 Contacto

- **GitHub:** [@DanAle910](https://github.com/DanAle910)

---

⭐ Si aprendiste algo, ¡deja una estrella!