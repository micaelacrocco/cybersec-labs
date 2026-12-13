# Lab: SSRF with blacklist-based input filter

## Descripción

La función de consulta de stock acepta una dirección, pero intenta bloquear destinos internos con una lista negra. La validación no interpreta la URL de forma consistente, lo que permite evadir el filtro y alcanzar el panel local.

## Proof of Concept

1. Abrir el producto y consultar su stock. 

![01](evidence/01.png)

2. Interceptar la request con burp y probar el acceso directo al panel local. La respuesta indica que el filtro bloquea ese destino por razones de seguridad.

![02](evidence/02.png)

![03](evidence/03.png)

3. En el repeater probar una representación alternativa de la ip destino para que el filtro no la reconozca como dirección bloqueada.

Payload usado:

stockApi=http://127.1/admin

El servidor termina procesando la solicitud y devuelve la página de administración.

![04](evidence/04.png)

4. Desde el panel alcanzado, dirigir la solicitud hacia el endpoint que elimina a carlos.

Payload usado:

stockApi=http://127.1/admin/delete?username=carlos

La respuesta confirma que el backend aceptó la request.

![05](evidence/05.png)

5. Lab solved!

![06](evidence/06.png)

## Mitigación

El problema de base es que el filtro bloquea por partes del texto de la URL en vez de validar el destino real. La solución correcta es normalizar y resolver la dirección completa, validar la IP resultante contra una lista permitida, y volver a validar cada redirección antes de seguirla.