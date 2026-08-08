# ag-news-tfidf-classification
Flujo de trabajo de clasificación de texto mediante PLN supervisada que utiliza vectorización TF-IDF y regresión logística en el conjunto de datos AG News. Evaluación mediante métricas de clasificación y matriz de confusión.

Este proyecto implementa un proceso completo de procesamiento del lenguaje natural (NLP) para la clasificación supervisada de noticias utilizando el conjunto de datos AG News.

El flujo de trabajo incluye:

- Preprocesamiento de texto con SpaCy
- Vectorización TF-IDF
- Clasificador de regresión logística
- Informe de clasificación
- Matriz de confusión

Dataset: AG News

Clases:

- World
- Sports
- Business
- Sci/Tech

Modelo:

- Logistic Regression

Vectorizador:

- TF-IDF
- max_features = 5000
- ngram_range = (1,2)

## Resultados:

Accuracy: 0.89

## Selección del modelo:

Se seleccionó la regresión logística como clasificador de referencia, ya que se trata de un algoritmo consolidado y eficaz para tareas de clasificación de texto. Resulta especialmente adecuado para representaciones TF-IDF, ya que puede gestionar de forma eficiente matrices de características de alta dimensión y dispersas.

Otra ventaja es su coste computacional relativamente bajo en comparación con modelos más complejos, lo que lo hace adecuado para establecer una referencia fiable antes de experimentar con enfoques más sofisticados.

El modelo se configuró con max_iter=1000 para proporcionar suficientes iteraciones que permitieran la convergencia al trabajar con el espacio de características TF-IDF de alta dimensión.

## Análisis de la matriz de confusión

La matriz de confusión muestra que el modelo funciona bien en las cuatro categorías, y que la mayoría de las observaciones se clasifican correctamente a lo largo de la diagonal principal.

La mayor confusión se produce entre las categorías **Mundo** y **Deportes**. El modelo clasificó erróneamente 45 artículos de **Deportes** como **Mundo** y 36 artículos de **Mundo** como **Deportes**. Esto sugiere que algunos artículos de noticias de estas categorías comparten vocabulario o patrones contextuales similares, lo que dificulta su distinción utilizando únicamente las características TF-IDF.

La categoría **Ciencia/Tecnología** también presenta cierta confusión con **Mundo**, con 26 artículos de **Ciencia/Tecnología** clasificados como **Mundo** y 22 artículos de **Mundo** clasificados como **Ciencia/Tecnología**.

Por el contrario, **Negocios** es la categoría más fácil de identificar para el modelo, con 478 artículos clasificados correctamente y relativamente pocos errores de clasificación con respecto a las demás categorías.

En general, la matriz de confusión indica que el proceso de TF-IDF y regresión logística proporciona una buena separación entre las cuatro categorías de noticias, aunque distinguir entre categorías semánticamente más amplias, como «Mundo» y «Deportes», sigue siendo más complicado.

Traducción realizada con la versión gratuita del traductor DeepL.com

Para la representación del texto, se configuró TfidfVectorizer con max_features=5000 y ngram_range=(1,2). Esta configuración tiene en cuenta tanto las palabras individuales como los pares de palabras consecutivas, al tiempo que limita el tamaño del vocabulario para controlar la complejidad computacional y reducir el riesgo de sobreajuste.

En esta fase se prefirió la regresión logística frente a un modelo más complejo, ya que el objetivo de este punto de control es establecer una referencia sólida e interpretable. En futuras iteraciones se podría comparar su rendimiento con alternativas como la SVM lineal o el modelo de Bayes ingenuo.
