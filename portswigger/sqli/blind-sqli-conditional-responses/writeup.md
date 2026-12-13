# Lab: Blind SQL injection with conditional responses

## Descripción

Inyección SQL ciega basada en respuestas condicionales. La aplicación no revela los datos de la base directamente, pero la respuesta cambia según si una condición es verdadera o falsa. Comparando esos cambios se puede deducir la contraseña del usuario administrator.

## Proof of Concept

1. Interceptar con Burp la petición inicial y enviarla al repeater. La petición contiene una cookie de tracking que se puede modificar para comprobar cómo responde la aplicación.

![01](evidence/01.png)

![02](evidence/02.png)

2. Probar una condición verdadera y luego una falsa. En la primera respuesta aparece el mensaje welcome back porque la condición se cumple y la consulta encuentra un registro asociado a la cookie. En la segunda la condición es falsa, la consulta no encuentra ese registro y el mensaje no aparece. welcome back queda así como indicador del resultado de la condición.

![03](evidence/03.png)

![04](evidence/04.png)

3. Comprobar la longitud de la contraseña del usuario administrator. En intruder probé valores de longitud de uno en uno. Como Burp Community no permite buscar un término dentro de la respuesta, usé el largo que muestra intruder para distinguir los resultados, la respuesta un poco más larga indicaba que la condición era verdadera porque incluía "welcome back". Así determiné que la contraseña tiene 20 caracteres.

![05](evidence/05.png)

![06](evidence/06.png)

![07](evidence/07.png)

4. Con la longitud conocida, en intruder probé un payload con todas las letras del alfabeto más números, posición por posición. Para cada posición comparé el largo de las respuestas de los distintos candidatos igual que en el paso anterior. Anoté el carácter correcto en cada posición y repetí hasta reunir los 20 caracteres en orden.

![08](evidence/08.png)

![09](evidence/09.png)

![10](evidence/10.png)

![11](evidence/11.png)

5. Contraseña obtenida para administrator:

d4xuxadnz4gcohil7g6j

Usarla en el login confirma el acceso.

![12](evidence/12.png)

![13](evidence/13.png)

6. Lab solved!

## Mitigación

El problema de base es que la aplicación concatena el input del usuario directamente en el SQL. La solución correcta es usar consultas parametrizadas donde los datos se tratan siempre como dato y nunca como código SQL. También conviene limitar los permisos de la cuenta de base de datos y evitar que las respuestas revelen diferencias que permitan deducir resultados internos.