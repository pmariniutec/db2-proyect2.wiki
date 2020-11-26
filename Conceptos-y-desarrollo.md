# Indice invertido
Para el proyecto utilizamos un índice invertido **TF-IDF**. El índice se construye en memoria secundaria para poder manejar una gran cantidad de documentos.

## Construcción
La construcción del índice se dividió en 4 etapas principales, las cuales se explicarán a continuación.

1. Extracción de documentos:
En este caso, cada **documento** es un Tweet. Estos son extraídos utilizando la [API](https://developer.twitter.com/en) de Twitter. De aquí extraemos el texto, es decir, el contenido del Tweet y su ID para poder identificarlo fácilmente.

2. Serialización de documentos:
Con el fin de tener la data disponible localmente y no realizar requests innecesarios a la API de Twitter, guardamos en disco cada Tweet extraído, utilizando su ID como nombre del archivo. Si bien no es la forma más eficiente de guardarlos, es un buen proof-of-concept para poder emular el concepto de "documentos" del índice.

3. Pre-Processing
El contenido de cada Tweet debe ser pre-procesado, ignorando "stop words", realizar el stemming y normalizando el texto en general. Específicamente, nuestra aplicación realiza un proceso como el descrito a continuación:
    - Lowercase: todas las palabras a letras minúsculas
    - Stop words: remover todos los stop words. Utilizamos los stop words de inglés de la librería [NLTK](https://www.nltk.org/)
    - Puntuación: Remover todo símbolo de puntuación, puesto que no son necesarios para la creación del índice invertido.
    - Apostrofes: Remove apostrofes (muy usados en inglés) ya que, al igual que la puntuación, no son relevantes.
    - Stemming: Convertir todas las palabras a su raíz. Para esta acción utilizamos el [Porter Stemmer](https://www.nltk.org/howto/stem.html) de NLTK.
    - Num2Words: Utilizamos la librería [num2words](https://pypi.org/project/num2words/) para convertir cada número a su contraparte como palabra en inglés. Ej: 15 a "fifteen".

4. Cálculo del TF-IDF
Lo primero que se hizo en esta etapa fue calcular el **Document Frequency** (DF). Esto se hace iterando por cada palabra en los documentos y utilizando un diccionario, guardamos cada palabra como el **key** y el valor es una lista de documentos. Luego, procedemos a calcular el **TF-IDF** para cada par `(documentID, token)`. Esto se guarda en una estructura de diccionario, utilizando el par `(documentID, token)` como el **key** y el **value** es el valor calculado de TF-IDF. Por último, se implemento la similitud de coseno para realizar las consultas de texto libre.


# Manejo de memoria secundaria
## Construcción del índice:
Para la construcción, utilizamos un Sort/Merge Construction. Esto consiste en leer bloques de memoria de tamaño predefinido y realizar el procedimiento explicado anteriormente en la sección de **Construcción para cada uno de estos bloques. Luego, se crea un archivo temporal en disco para cada bloque, en donde se guarda la información del índice. Una vez que se han construido todos estos archivos intermedios, realizamos un **n-way merge** de los archivos intermedios utilizando [External Merge Sort](https://en.wikipedia.org/wiki/External_sorting#External_merge_sort) y se va escribiendo a un archivo final que contendrá el índice invertido.

## Consultas al índice:
Al momento de realizar consultas, aplicamos la similitud de cosenos entre el query y cada entrada del índice. Como una pequeña optimización, la norma de cada documento es calculada previamente y guardada.

# Ejecución óptima de consultas

