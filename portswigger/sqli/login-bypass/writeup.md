# Lab: SQL injection vulnerability allowing login bypass

## Descripción

El login incorpora los datos del formulario directamente en la consulta que valida las credenciales, sin sanitizarlos. Esto permite modificar la condición del WHERE y loguearse como administrator sin conocer su contraseña.

## Proof of Concept

1. Probar en el campo username el payload:

administrator'--

En password puse cualquier valor, total no importa.

![01](evidence/01.png)

La comilla cierra el valor que la aplicación inserta en la consulta y el -- comenta todo lo que sigue, incluida la comprobación de la contraseña. Por eso cualquier valor en password funciona.

2. Enviar el formulario y comprobar que loguea directamente como administrator.

![02](evidence/02.png)

3. Lab solved!

## Mitigación

El problema de base es que la aplicación concatena el input del usuario directamente en el SQL. La solución correcta es usar consultas parametrizadas donde los datos del formulario se tratan siempre como dato y nunca como código SQL.