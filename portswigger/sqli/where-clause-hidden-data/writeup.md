# Lab: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data
## Descripción

El filtro de categorías de la tienda arma la consulta SQL concatenando directamente el valor del parámetro category sin sanitizarlo, esto permite modificar la condición del WHERE y hacer que el filtro devuelva productos que normalmente están ocultos.

## Proof of Concept

1. Abrir la tienda con el proxy activo para revisar cómo se arma la request al elegir una categoría (solo se muestran los productos de esa categoría).

![01](evidence/01.png)

2. Identificar la request que es un GET a /filter?category=NOMBRE_CATEGORIA. Esto es necesario para saber qué parámetro probar en los pasos siguientes.

![02](evidence/02.png)

3. Mandar esa request al repeater y modificar el parámetro category agregando una comilla al final:

category=Accessories'

![04](evidence/04.png)

La respuesta cambia a un error del servidor lo que confirma que el valor se concatena en la consulta, pero todavía no demuestra que se pueda controlar qué devuelve el filtro solo que se rompe la sintaxis.

4. Con eso confirmado cerrar la cadena y forzar la condición a verdadero para todas las filas comentando el resto de la consulta:

category=Accessories' OR 1=1--

![05](evidence/05.png)

Esto cierra la cadena que abre category ='...', agrega OR 1=1 (siempre verdadero sin importar la categoría) y comenta con -- todo lo que sigue en la consulta original. Al enviar esta request el filtro deja de limitar por categoría y aparecen productos que no se veían navegando normalmente.

5. Lab solved!

![06](evidence/06.png)

## Mitigación

El problema de base es que la aplicación concatena el input del usuario directamente en el SQL. La solución correcta es usar consultas parametrizadas donde el valor de categoría se trata siempre como dato y nunca como código SQL. De forma complementaria también se puede validar la categoría recibida contra una lista cerrada de valores permitidos.