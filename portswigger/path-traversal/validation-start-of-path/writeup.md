# Lab: File path traversal, validation of start of path

## Descripción

La función que sirve imágenes de producto valida que el path empiece con el directorio esperado (/var/www/images/), pero no filtra las secuencias ../ dentro del valor. Esto permite construir una ruta que empieza con el prefijo válido y después sube de directorio para llegar a archivos fuera del directorio de imágenes.

## Proof of Concept

1. Abrir un producto y obtener la URL de la imagen con "Open image in new tab" para ver cómo se arma el parámetro filename.

![01](evidence/01.png)

2. Interceptar la request con burp y enviarla al repeater. Probar primero el path absoluto directo al directorio de imágenes para confirmar el prefijo que exige el validador.

![02](evidence/02.png)

3. Agregar secuencias ../ después del prefijo válido para subir de directorio y llegar a /etc/passwd.

Payload usado:

GET /image?filename=/var/www/images/../../../etc/passwd

La respuesta devuelve el contenido del archivo del sistema, lo que confirma que el validador solo revisa que el path empiece con /var/www/images/ pero no bloquea el ../ que sigue.

![03](evidence/03.png)

4. Lab solved!

![04](evidence/04.png)

## Mitigación

El problema de base es que la validación solo revisa el inicio de la ruta y no su contenido completo. La solución correcta es normalizar la ruta resuelta y verificar que siga dentro del directorio esperado, o comparar el nombre de archivo contra una lista de archivos permitidos en vez de validar solo un prefijo.