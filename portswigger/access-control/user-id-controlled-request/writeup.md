# Lab: User ID controlled by request parameter with password disclosure

## Descripción

La página My account carga los datos del usuario a partir de un parámetro id en la URL, sin verificar que corresponda al usuario logueado. Al cambiar ese parámetro se puede ver la información de otro usuario incluyendo su contraseña precargada en el campo del formulario.

## Proof of Concept
1. Iniciar sesión como wiener.

![01](evidence/01.png)

2. Ir a My account y observar que la URL incluye el parámetro id=wiener.

![02](evidence/02.png)

3. Cambiar el valor del parámetro a administrator.

![03](evidence/03.png)

La página sigue mostrando el username wiener en el texto, lo que indica que el cambio no tuvo efecto visible todavía desde el navegador directo.

4. Interceptar esa misma request con burp y enviarla al repeater.

![04](evidence/04.png)

5. En la respuesta completa aparece el formulario de cambio de contraseña con el campo password precargado con el valor real de la contraseña del usuario administrator.

![05](evidence/05.png)

6. Usar esa contraseña para iniciar sesión como administrator.
![06](evidence/06.png)

7. Confirmar el acceso como administrador, ahora con el link a Admin panel.

![07](evidence/07.png)

8. Entrar al panel de administración y eliminar al usuario carlos.

![08](evidence/08.png)

9. Lab solved!

![09](evidence/09.png)

## Mitigación
El problema de base es que la aplicación confía en un parámetro controlado por el usuario para decidir de quién mostrar los datos, en vez de usar la sesión autenticada. La solución correcta es obtener el usuario a mostrar siempre desde la sesión del lado del servidor nunca desde un parámetro de la request, y además no precargar contraseñas en texto plano en ningún formulario.