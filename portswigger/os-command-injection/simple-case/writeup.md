# Lab: OS command injection, simple case

## Descripción

La funcion que consulta el stock de un producto pasa el storeId a una llamada del sistema sin sanitizarlo. Esto permite concatenar comandos del sistema operativo usando el input del formulario.

## Proof of Concept

1. Abrir un producto y usar la opción Check stock para ver la request que dispara.

![01](evidence/01.png)

2. Interceptar la request con burp y enviarla al repeater.

![02](evidence/02.png)

3. Probar agregar un separador de comandos al final del storeId.

Payload usado:

productId=2&storeId=1|

La respuesta devuelve 32 en vez de un error lo que confirmaque el pipe se interpreta como separador de comandos y el servidor ejecutó algo adicional.

![03](evidence/03.png)

4. Encadenar un comando para confirmar ejecución arbitraria.

Payload usado:

productId=2&storeId=1|whoami

La respuesta devuelve peter-Av8Our, el nombre de usuario del sistema confirmando la ejecución de comandos del sistema operativo.

![04](evidence/04.png)

5. Lab solved!

![05](evidence/05.png)

## Mitigación

El problema de base es que la aplicacion pasa el input del usuario a una llamada del sistema sin sanitizarlo. La solución correcta es evitar llamar comandos del sistema operativo con datos controlados por el usuario y si es inevitable, usar listas de valores permitidos y APIs que no invoquen un shell.