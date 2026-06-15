# Código fuente y documentación técnica de los modelos de Machine Learning
Código fuente y documentación técnica de los modelos de Machine Learning

Descripción General
El presente anexo describe la infraestructura computacional utilizada para el procesamiento de los datos cuantitativos de la tesis. El análisis se centró en la aplicación de algoritmos de aprendi-zaje supervisado y no supervisado para profundizar en la caracterización de la muestra de 594 comensales.

Especificaciones Técnicas
Lenguaje de programación: Python 3.x.
Entorno de ejecución: Google Colab.
Librerías principales:
Scikit-learn: Para la implementación de los modelos K-Means y Random Forest.
Pandas y NumPy: Para el tratamiento de la base de datos de 594 registros.
Matplotlib y Seaborn: Para la generación de gráficos de importancia de variables y visualización de clústeres.

Modelos Implementados
K-Means (Sección 4.5.1): Utilizado para identificar segmentos de comensales basados en patro-nes de consumo y preferencias, validado mediante la técnica del codo (elbow method).
Random Forest (Sección 4.5.2): Se aplicó para evaluar la importancia de las variables predicto-ras en la elección de los canales de distribución, alcanzando los niveles de precisión reportados en los resultados.
