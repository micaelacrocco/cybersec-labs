# Lab: Blind OS command injection with time delays
## Descripción
El formulario de feedback no refleja ningún dato en la respuesta y no muestra errores. El email se usa en el servidor para ejecutar un comando sin sanitizarlo, así que no hay forma de ver el resultado directo del comando, solo se puede inferir su ejecución a través del tiempo de respuesta.

## Proof of Concept

1. Enviar el formulario de feedback con valores normales para ver la respuesta base.

![01](evidence/01.png)

2. Interceptar la request con burp y enviarla al repeater.

![02](evidence/02.png)

3. Confirmar la respuesta normal del endpoint que devuelve un JSON vacío sin importar el contenido enviado.

![03](evidence/03.png)

4. Inyectar un comando de ping en el campo email para generar un delay medible en la respuesta.

Payload usado:

email=hola%40gmail.com||ping+-c+10+127.0.0.1||

El tiempo de respuesta sube a 9812 millis (casi 10 segundos), lo que coincide con el ping de 10 paquetes y confima que el comando se ejecutó en el servidor aunque la respuesta no muestre ningún resultado visible.

![04](evidence/04.png)

5. Lab solved!

![05](evidence/05.png)

## Mitigación
El problema de base es que la aplicación pasa el input del usuario a una llamada del sistema sin sanitizarlo, incluso cuando la respuesta no refleja el resultado. La solución correcta es evitar invocar comandos del sistema operativo con datos controlados por el usuario y si es inevitable usar listas de valores permitidos y APIs que no invoquen un shell.