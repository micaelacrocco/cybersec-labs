# Lab: Unprotected admin functionality
## Descripción

El panel de administrador no requiere autenticación ni privilegios para acceder, solo depende de que la ruta no esté enlazada desde ningún lugar visible de la interfaz. La ruta real queda expuesta en robots.txt que la bloquea pero no restringe el acceso de un usuario que la visite directamente.
## Proof of Concept
1. Revisar el archivo robots.txt del sitio. Muestra una ruta /administrator-panel como deshabilitada, lo que revela su existencia aunque intente ocultarla de buscadores.

![01](evidence/01.png)

2. Acceder directamente a esa ruta sin haber iniciado sesión.

La página carga sin pedir autenticación ni validar permisos, mostrando el panel de administradr con la lista de usuarios y la opción de eliminarlos.
![02](evidence/02.png)

3. Eliminar al usuario carlos desde el panel. Lab solved!

![03](evidence/03.png)

## Mitigación
El problema de base es que la funcionalidad administrativa no verifica en el servidor si quien accede tiene privilegios de administrador y depende solo de que la ruta no esté enlazada en la interfaz. La solución correcta es aplicar controles de acceso en el servidor para cada ruta sensible, y verificar el rol del usuario autenticado, en vez de confiar en la URL oculta.