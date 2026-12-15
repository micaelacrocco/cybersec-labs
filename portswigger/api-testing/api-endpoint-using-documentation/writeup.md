# Lab: Exploiting an API endpoint using documentation
## Descripción
Además del endpoint de actualización de email expuesto en la interfaz, la aplicación tiene una documentación de API accesible en /api que revela endpoints adicionales no usados por la interfaz incluyendo uno que permite eliminar usuarios.

## Proof of Concept

1. Iniciar sesión como wiener.
![01](evidence/01.png)

2. Ir a My account y modificar el campo email para generar tráfico con ese endpoint.

![02](evidence/02.png)
3. Interceptar con burp la request PATCH que actualiza el email y enviarla al repeater.

![03](evidence/03.png)

4. Probar el endpoint base /api sin ruta específica para ver si existe alguna respuesta reveladora.

La respuesta es un 302 found con location: /api, lo que sugiere que existe una ruta /api con contenido propio, distinta al endpoint que usa la interfaz.

![04](evidence/04.png)

5. Abrir esa URL en el navegador para ver qué hay en /api.
![05](evidence/05.png)
![06](evidence/06.png)

6. La página muestra la documentación completa de la REST API, incluyendo un endpoint DELETE /user/username que no se usa en ningún lugar de la interfaz.

![07](evidence/07.png)

7. Usar el formulario interactivo de la documentación para armar la request DELETE contra el usuario carlos.

![08](evidence/08.png)

8. Lab solved!

![09](evidence/09.png)

## Mitigación

El problema de base es que la documentación de la API queda accesible públicamente y expone endpoints administrativos que no tienen el mismo control de autorización que el resto de la aplicación. La solución correcta es restringir el acceso a la documentación de la API solo a quienes la necesiten, y aplicar controles de autorización adecuados sobre cada endpoint, en vez de depender de que la interfaz no lo exponga.