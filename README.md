# ag-news-tfidf-classification
Supervised NLP text classification pipeline using TF-IDF vectorization and Logistic Regression on the AG News. Evaluation with classification metrics and confusion matrix. dataset. 

This project implements a complete Natural Language Processing (NLP) pipeline for supervised news classification using the AG News dataset.

The workflow includes:

- Text preprocessing with SpaCy
- TF-IDF vectorization
- Logistic Regression classifier
- Classification report
- Confusion matrix

Dataset: AG News

Classes:

- World
- Sports
- Business
- Sci/Tech

Model:

- Logistic Regression

Vectorizer:

- TF-IDF
- max_features = 5000
- ngram_range = (1,2)

Results:

Accuracy: 0.89

Selección del modelo:

Se seleccionó la regresión logística como clasificador de referencia, ya que se trata de un algoritmo consolidado y eficaz para tareas de clasificación de texto. Resulta especialmente adecuado para representaciones TF-IDF, ya que puede gestionar de forma eficiente matrices de características de alta dimensión y dispersas.

Otra ventaja es su coste computacional relativamente bajo en comparación con modelos más complejos, lo que lo hace adecuado para establecer una referencia fiable antes de experimentar con enfoques más sofisticados.

El modelo se configuró con max_iter=1000 para proporcionar suficientes iteraciones que permitieran la convergencia al trabajar con el espacio de características TF-IDF de alta dimensión.

Para la representación del texto, se configuró TfidfVectorizer con max_features=5000 y ngram_range=(1,2). Esta configuración tiene en cuenta tanto las palabras individuales como los pares de palabras consecutivas, al tiempo que limita el tamaño del vocabulario para controlar la complejidad computacional y reducir el riesgo de sobreajuste.

En esta fase se prefirió la regresión logística frente a un modelo más complejo, ya que el objetivo de este punto de control es establecer una referencia sólida e interpretable. En futuras iteraciones se podría comparar su rendimiento con alternativas como la SVM lineal o el modelo de Bayes ingenuo.
