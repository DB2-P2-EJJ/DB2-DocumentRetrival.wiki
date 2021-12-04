
El objetivo de este proyecto fue implementar un índice invertido sobre un repositorio de textos. En este caso, se escogió un dataset de emails spam y no-spam(ham). Posteriormente, se trabajaron las consultas y recuperación de información basada en contenido. Los archivos se descargaron de:  [https://www.kaggle.com/nitishabharathi/email-spam-dataset](https://www.kaggle.com/nitishabharathi/email-spam-dataset)

# Construcción del índice invertido

Todo se trabaja desde la estructura `MailInvertedIndex` , al momento de construir esta clase, en la función `__init__` se asignan las stopwords por defecto. Agregamos la palabra "Subject" pues determinamos que esta se encontraba en cada documento y por eso sería una stopword. Luego, se crearán los directorios dónde se estarán los archivos cada que nuestro índice sea almacenado en memoria secundaria. Se formará un directorio "email.mii" que a su vez se dividirá en los directorios "index", para los bloques del índice y "length" para las normalizaciones; también se dispondrá de un directorio "temp_index", pero el objetivo de este es ayudar a ordenar los bloques.

Luego, si el índice ya existe, procederá a cargarlo con la función  `_load_inverted_index`, si no puede cargarlo, procederá a construirlo con la función `_build_inverted_index`.

## Built block index

![img](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/09c0abaa-c71e-4327-bb05-4e337193ab8b/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211204T041821Z&X-Amz-Expires=86400&X-Amz-Signature=7e0c085a1b2d270c7880a883ba13368550639bdb6735bf913d4be10fc074f32c&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

Los documentos son traídos uno por uno a memoria para construir los bloques, el bloque estará en memoria hasta que alcance un tamaño determinado (`BLOCK_INDEX_SIZE` = 2 ** 3 * 2 ** 10  ), es ahí cuando el bloque pasará a guardarse en memoria secundaria.

## Block sorting

```python
def _block_sorting(self, i, j):
        if i < j:
            mid = (j + i) // 2
            self._block_sorting(i, mid)
            self._block_sorting(mid + 1, j)
            self._merge_blocks(i, mid, mid + 1, j)
```

Luego de crear todos los bloques los ordenamos con el algoritmo merge sort. Dividos a la mitad  los bloques hasta quedarnos con solo grupos de un documento y combinamos estos grupos individuales en grupos más grandes hasta cubrir todos los bloques, al hacer esto habremos ordenado todos los bloques.

![img2](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/b144a7da-ebe0-4b2a-b7d3-bb9d9458aa4d/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211204T041910Z&X-Amz-Expires=86400&X-Amz-Signature=0202e72e089477334fef675723a0e6d63ab7a12ff17f5472ec2e4444493ced48&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

## Documents normalization

![img3](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/97170651-3cfe-4242-9404-31acfb12e7eb/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211204T041946Z&X-Amz-Expires=86400&X-Amz-Signature=8737ad191ff0ed25a50b7ec9a52f11a7dce03c74f7ea96f9dddd0185703c48dd&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

Luego de haber ordenado todos los bloques, volvemos a pasar por todos los documentos del archivo fuente para sacar su normalización. Sacamos primero su frecuencia, luego hacemos una busqueda binaría para sacar su $idf$ y por último obtenemos su vector $tf.idf$ para normalizarlo. Cuando un bloque de documentos con sus normalizaciones es lo suficientemente grande lo guardamos en disco y seguirmos trabajando hasta revisarlos todos.

También disponemos de una función `is_sorted` que retornará verdadero en el caso de que el índice se haya ordenado correctamente. Finalmente podemos resumir el proceso de construcción  de nuestra estructura de la siguiente forma:

# Manejo de memoria secundaria

Como se explicó en la construcción del índice, cada que los bloques alcanzan un tamaño predefinido (`BLOCK_INDEX_SIZE`), estos procederán a ser guardados en documentos json en la carpeta de "index" si es que son bloques del índice, o la carpeta "length" si es que se trata de las normalizaciones de los documentos.

![img4](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/095e441a-55f4-4885-bb18-13220e8cdfcb/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211204T042014Z&X-Amz-Expires=86400&X-Amz-Signature=670f1d0e0bfc80a22003f5179224a29cb42806329862a564d1757681e24f0a67&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

Finalmente, nuestro almacenamiento en memoria secundaria se vería de la siguiente forma.

![img5](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/33294a23-4f25-40bc-b081-96e0ecdb7ccd/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=AKIAT73L2G45EIPT3X45%2F20211204%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20211204T042036Z&X-Amz-Expires=86400&X-Amz-Signature=a6692077c0f481045a376c7bcb266f13760d02619ae6326e64332892d6f47854&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22&x-id=GetObject)

# Ejecución óptima de consultas

Las consultas aceptadas son frases en lenguaje natural, estas son procesadas a través de una función de recuperación denominada `query`. A continuación, se detalla la función y las optimizaciones realizadas en esta.

## Función query_retrieval

La función pertenece a la clase `MailInvertedIndex` y retorna una lista de documentos ordenados de forma descendente de acuerdo al score que posean. La función recibe como parámetros una consulta y un número "k" (por defecto es 15). Una vez enviada la consulta en lenguaje  natural, la función la convertirá en una lista de tokens reducidos y el número "k" será el tamaño de la lista que retorna la función. Es decir, "k" corresponde a la cantidad de documentos que se quieren recuperar del índice invertido sobre el que trabajamos. Luego de convertir la consulta a una lista de tokens, se itera sobre esta. Si un token de la consulta está en el índice, se traerá la lista de publicaciones del token y el idf respectivo. En el caso de que el token no se encuentre, la lista de publicaciones de ese término se quedará vacía y el idf será 0. Luego, se procede a iterar la lista de publicaciones del término y se multiplicará el peso tf-idf del término en la colección por el peso tf-idf del mismo término en la consulta. Se sumarán todas las multiplicaciones de los términos de un documento y los que estén en la consulta. Estos se guardarán en un diccionario `score` con el id de documento como llave. Después, se obtendrán las normas del índice y de la query, y se dividirá cada puntaje de cada documento en el diccionario score por la multiplicación de la norma de la query por la norma de este documento en el índice. El resultado de esta operación se guardará en el diccionario. Finalmente, se pasarán los pares del diccionario a una lista para ordenarla por su score y se retornarán solo los k primeros pares de la lista.

## Optimizaciones

Las optimizaciones principales, respecto a la recuperación de datos, que se consideraron durante la implementación se relacionan con la disponibilidad de los datos y la redundancia en algunos cálculos. Un ejemplo de esto, es que nuestra construcción del índice genera también las normalizaciones respectivas ya calculadas de cada documento en este. El acceso a los documentos en memoria secundaria también se realizó con ayuda de funciones como el `_get_block`, que recibe un índice y retorna el bloque correspondiente, y un `_binary_search`, que busca dentro del bloque la key respectiva, con estas podemos acceder a los values de que se encuentren en el término, estas funciones se llamarán cada que se quiera obtener las frecuencias o las normalizaciones de los documentos. (`_get_term_frequencies` & `_get_doc_normalization`).

## Testeo

[Demo - Proyecto 2](https://youtu.be/njSZmfAr5xA)