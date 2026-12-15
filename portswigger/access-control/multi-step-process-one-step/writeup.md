# Lab: Multi-step process with no access control on one step

## Descripción
El panel de administrdir permite subir o bajar el rol de un usuario mediante un proceso de dos pasos: primero se elige el usuario y la acción desde /admin, y luego se pide una confirmación en /admin-roles. El control de acceso solo se aplica en el primer paso; la request de confirmación no vuelve a comprobar si quien la envía tiene privilegios de administrador, por lo que puede repetirse directamente con la sesión de un usuario sin privilegios.

## Proof of Concept

1. Iniciar sesión como administrator y entrar al panel de administración. Se ve a carlos listado como NORMAL con las opciones Upgrade user y Downgrade user.

![01](evidence/01.png)
![02](evidence/02.png)

2. Pulsar Upgrade user para carlos. La aplicación no aplica el cambio directamente, sino que lleva a una pantalla de confirmación en /admin-roles.

![03](evidence/03.png)

3. Interceptar con burp la request de confirmación y enviarla al repeater, guardando la cookie de sesión de administrator.

![04](evidence/04.png)

4. Cerrar la sesión de administrator e iniciar sesión como wiener, q es un usuario sin privilegios.

![05](evidence/05.png)

5. Interceptar con burp el login de wiener para obtener su cookie de sesión.
![06](evidence/06.png)

6. En el repeater tomar la request POST /admin-roles capturada en el paso 3 y reemplazar la cookie de sesión de administrator por la de wiener, dejando el resto de la request (acción upgrade, username carlos) sin cambios.

Cookie: session=<sesión de wiener>

La respuesta es un 302 found con location: /admin, lo que confirma que la request se procesó igual que si la hubiera enviado un administrador.

![07](evidence/07.png)

7. Volver al panel de administrador y comprobar que carlos ahora aparece como ADMIN. Lab solved!

![08](evidence/08.png)
## Mitigación

El problema de base es que el control de acceso se verifica solo en el primer paso del proceso y no se repite en el paso final que realmente ejecuta la acción sensible. La solución correcta es validar en el servidor en cada uno de los pasos, verificar que el usuario autenticado tiene el rol necesario para completar la acción, en lugar de asumir que solo se puede llegar a la confirmación a través del primer paso protegido.