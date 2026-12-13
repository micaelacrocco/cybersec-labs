# Lab:Basic SSRF against the local server
## Descripción

La petición que hace el servidor puede acceder a funciones locales que no están disponibles desde el navegador. El objetivo es alcanzar el panel de administración del propio servidor y usarlo para eliminar al usuario carlos.

## Proof of Concept

1. Intentar abrir el panel de administración directamente. La página indica que el acceso requiere una sesión administrativa o que la request provenga del loopback así que una visita normal desde el navegador no alcanza.

![01](evidence/01.png)

2. Abrir un producto y capturar la request de consulta de stock con burp. El parámetro de destino permite que el backend haga una solicitud a otro recurso.

![02](evidence/02.png)

3. En el repeater cambiar el destino para que el servidor consulte el panel local en vez de la sucursal.

Payload usado:

stockApi=http://localhost/admin

La respuesta incluye la lista de usuarios y las acciones disponibles, porque la solicitud ahora se origina en el propio servidor y no desde el navegador.

![03](evidence/03.png)

4. Cambiar la ruta solicitada para ejecutar la acción de administración sobre carlos.

Payload usado:

stockApi=http://localhost/admin/delete?username=carlos

La respuesta de redirección indica que la acción fue aceptada.

![04](evidence/04.png)

![05](evidence/05.png)

5. Lab solved!

![06](evidence/06.png)


## Mitigación

El problema de base es que el servidor confía en el destino recibido para hacer sus propias solicitudes. La solución correcta es restringir esas solicitudes a destinos externos explícitamente permitidos, bloquear el acceso a loopback y redes privadas, y separar las funciones administrativas de los servicios que hacen solicitudes externas.