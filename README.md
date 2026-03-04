# samsung-innovation-final-project
AlertaVeciRD: Clasificación Inteligente de Seguridad Ciudadana

Este proyecto es el resultado del trabajo final desarrollado para el programa Samsung Innovation Campus. Consiste en una solución de Inteligencia Artificial que utiliza Procesamiento de Lenguaje Natural (NLP) para automatizar la clasificación de reportes de incidentes, permitiendo una gestión más rápida y eficiente de la seguridad comunitaria.

El Desafío

En el marco del programa de Samsung, nos propusimos resolver un problema real: la saturación y desorganización de los reportes de seguridad en texto libre. AlertaVeciRD procesa descripciones escritas por ciudadanos y las categoriza automáticamente en tipos de delitos o alertas específicas.

Proceso Técnico

Para lograr una clasificación precisa, el proyecto siguió estas etapas:

Limpieza de Datos: Normalización de texto, eliminación de palabras vacías (stopwords) y lematización para extraer la esencia de cada reporte.

Vectorización (TF-IDF): Conversión de texto en datos numéricos, resaltando las palabras más relevantes para distinguir entre diferentes tipos de incidentes.

Modelado Predictivo: Implementación del algoritmo Naive Bayes Multinomial, seleccionado por su alta eficiencia en la clasificación de documentos y textos cortos.

Exportación del Modelo: El sistema genera archivos serializados (.pkl) listos para ser integrados en una aplicación móvil o una plataforma web de monitoreo.

Tecnologías Utilizadas

Python como lenguaje base.

NLTK para el procesamiento del lenguaje.

Scikit-learn para la creación y evaluación del modelo de aprendizaje automático.

Pandas & NumPy para la estructuración y manipulación de los datasets.

Cómo utilizar este proyecto

Clonar este repositorio.

Ejecutar el notebook AlertaVeciRD.ipynb en un entorno de Jupyter o Google Colab.

El script descargará automáticamente las dependencias y los recursos de NLTK necesarios.

Una vez entrenado, puedes usar los archivos crime_model.pkl y crime_vectorizer.pkl para realizar predicciones sobre nuevos reportes.
