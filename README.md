# 🚨 AlertaVeciRD: Clasificación Inteligente de Seguridad Ciudadana

> *Solución de Inteligencia Artificial desarrollada para el programa Samsung Innovation Campus que utiliza Procesamiento de Lenguaje Natural (NLP) para automatizar la clasificación de reportes de incidentes y optimizar la gestión de la seguridad comunitaria.*

Este proyecto resuelve un problema real del entorno urbano: la saturación y desorganización de los reportes de seguridad escritos en texto libre por los ciudadanos, categorizándolos automáticamente en tipos de delitos o alertas específicas.

---

## 💡 Proceso Técnico y Metodología

* **Limpieza de Datos:** Normalización de texto, eliminación de palabras vacías (*stopwords*) y lematización para extraer la esencia de cada reporte.
* **Vectorización (TF-IDF):** Transformación del texto en representaciones numéricas, destacando las palabras clave más relevantes para diferenciar entre distintos tipos de incidentes.
* **Modelado Predictivo:** Implementación del algoritmo *Naive Bayes Multinomial*, elegido por su alta eficiencia y rendimiento en la clasificación de textos cortos y documentos.
* **Exportación del Modelo:** Generación de archivos serializados (`.pkl`) listos para ser integrados y consumidos por aplicaciones móviles o plataformas web de monitoreo en tiempo real.

---

## 💻 Stack Tecnológico

* **Lenguaje:** Python
* **Procesamiento de Lenguaje Natural:** NLTK
* **Modelado y Machine Learning:** Scikit-learn
* **Estructuración y Datos:** Pandas y NumPy

---
*Desarrollado como proyecto final de innovación tecnológica para transformar la seguridad a través de la inteligencia artificial.* ✨


