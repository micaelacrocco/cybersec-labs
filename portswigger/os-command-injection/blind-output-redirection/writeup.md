# Lab: Blind OS command injection with output redirection

## Descripción
El formulario de feedback no refleja el resultado de ningún comando en la respuesta. Como la aplicación sirve imágenes de producto leyendo archivos del disco por nombre, se puede redirigir la salida de un comando inyectado a un archivo dentro de ese mismo directorio y después leerlo a través del endpoint de imágenes.

## Proof of Concept
1. Enviar el formulario de feedback con valores normales para ver la respuesta base.

![01](evidence/01.png)

2. Interceptar la request con burp y enviarla al repeater.

![02](evidence/02.png)

3. Confirmar que el endpoint devuelve un JSON vacío sin importar el contenido enviado sin reflejar ningún resultado de comando.

![03](evidence/03.png)

4. Inyectar un comando en el campo email que redirige su salida a un archivo dentro del directorio de imágenes.

Payload usado:

email=hola%40gmail.com||whoami>output.txt||

5. Usar la opción check stock de un producto para obtener la URL del endpoint de imágenes y ver cómo se arma el parámetro filename.

![04](evidence/04.png)

6. Interceptar esa request con burp y enviarla al repeater.

![05](evidence/05.png)

7. Reemplazar el parámetro filename por el nombre del archivo donde se redirigio la salida del comando.

Payload usado:

GET /image?filename=output.txt

La respuesta devuelve peter-H3uXHh, el nombre de usuario del sistema, confirmando que el comando inyectado se ejecutó y que su salida se pudo leer a través del endpoint de imgenes.

![06](evidence/06.png)

8. Lab solved!

![07](evidence/07.png)

## Mitigación
El problema de base es que la aplicación pasa el input del usuario a una llamada del sistema sin sanitizarlo, y además permite leer archivos arbitrarios del directorio de imágenes por nombre. La solución correcta es evitar invocar comandos del sistema operativo con datos controlados por el usuario y si es inevitable, usar listas de valores permitidos y APIs que no invoquen un shell, además de restringir qué archivos puede servir el endpoint de imágenes.