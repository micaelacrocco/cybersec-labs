# Lab: File path traversal, simple case

## Descripción

La función que sirve imágenes de producto toma el nombre de archivo desde un parámetro y lo usa para leer el archivo del disco sin validar la ruta. Esto permite acceder a archivos fuera del directorio de imágenes, como /etc/passwd.

## Proof of Concept

1. Abrir un producto y obtener la URL de la imagen con "Open image in new tab" para ver cómo se arma el parámetro filename.

![01](evidence/01.png)

2. En el repeater modificar el parámetro filename para subir directorios y apuntar a /etc/passwd.

Payload usado:

GET /image?filename=../../../etc/passwd

La respuesta devuelve el contenido del archivo del sistema, lo que confirma que no hay validación del path y se puede salir del directorio esperado con ../.

![02](evidence/02.png)

3. Lab solved!

![03](evidence/03.png)

## Mitigación

El problema de base es que la aplicación usa el input del usuario para construir una ruta de archivo sin validarla. La solución correcta es comparar el nombre de archivo contra una lista de archivos permitidos, o normalizar la ruta y verificar que siga dentro del directorio esperado antes de leerla.