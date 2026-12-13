# Lab: Basic SSRF against another back-end system

## Descripción

La tienda consulta el stock mediante una request que hace su propio servidor. Como la dirección de esa request se controla desde el parámetro recibido, se puede alcanzar otro sistema de la red interna y acceder a su panel de administración.

## Proof of Concept

1. Abrir un producto y usar la opción para consultar el stock. La tienda hace una request para buscar la disponibilidad en una sucursal.

![01](evidence/01.png)

2. Interceptar esa request con burp y revisar el parámetro que contiene la dirección consultada. El servidor hace la solicitud en nombre del navegador por eso el destino puede ser distinto al de la tienda.

![02](evidence/02.png)

3. En el repeater probar direcciones del rango interno hasta encontrar una que responda con el panel de administración.

Como no se sabía la IP exacta del sistema interno, probé varias del rango 192.168.0.X hasta que una devolvió una respuesta distinta con un panel de administración.

![03](evidence/03.png)

![04](evidence/04.png)

4. Usar la ruta administrativa encontrada para eliminar al usuario carlos.

Payload usado:

stockApi=http://192.168.0.93:8080/admin/delete?username=carlos

La respuesta confirma que la request dirigida al sistema interno fue aceptada.

![07](evidence/07.png)


6. Lab solved!

![08](evidence/08.png)

## Mitigación

El problema de base es que la aplicación permite que el usuario controle el destino de una solicitud que hace el propio servidor. La solución correcta es aplicar una lista de destinos permitidos y validar cada dirección antes de conectarse, en vez de confiar en el parámetro recibido. También conviene bloquear el acceso a rangos internos desde el servidor y evitar seguir redirecciones a destinos no validados.