# Lab: File path traversal, traversal sequences stripped non-recursively

## Descripción

La función que sirve imágenes de producto elimina las secuencias ../ del parámetro filename, pero lo hace una sola pasada y no de forma recursiva. Esto permite construir el payload intercalando secuencias de forma que al eliminarse solo una vez quede formada una secuencia ../ válida.

## Proof of Concept

1. Abrir un producto y obtener la URL de la imagen con "Open image in new tab" para ver cómo se arma el parámetro filename.

![01](evidence/01.png)

2. Interceptar la request con burp y enviarla al repeater.

![02](evidence/02.png)

3. Intercalar secuencias para evadir el filtro que elimina ../ de forma no recursiva.

Payload usado:

GET /image?filename=....//....//....//etc/passwd

Al eliminar el filtro el substring ../ una sola vez en cada posición, lo que queda es ../ nuevamente, porque el filtro no vuelve a procesar el resultado de su propio reemplazo. La respuesta devuelve el contenido de /etc/passwd, confirmando que el filtro se evade intercalando los caracteres.

![03](evidence/03.png)

4. Lab solved!

![04](evidence/04.png)

## Mitigación

El problema de base es que el filtro elimina las secuencias de traversal en una sola pasada en vez de hacerlo de forma recursiva hasta que no quede ninguna. La solución correcta es normalizar la ruta resuelta y verificar que siga dentro del directorio esperado, o comparar el nombre de archivo cntra una lista de archivos permitidos en vez de depender de un filtro de reemplazo.