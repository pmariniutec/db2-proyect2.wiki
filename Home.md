# Introducción

El objetivo de este proyecto es aplicar técnicas de recuperación de información a un número grande de Tweets extraídos de Twitter directamente. Se eligió utilizar el método **TF-IDF** de índice invertido con similitud de cosenos para encontrar los resultados más relevantes en función de una consulta de texto libre.


# Objetivo
Crear una aplicación web que permita realizar consultas a un índice invertido compuesto de Tweets. El índice será construido y manejado en disco para poder manejar una gran cantidad de documentos (Tweets). La aplicación también permitirá al usuario agregar nuevos documentos al índice para poder ser buscados.