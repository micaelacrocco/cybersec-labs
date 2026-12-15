# Lab: SQL injection attack, querying the database type and version on MySQL and Microsoft

## Descripción

El filtro de categorias es vulnerable a inyección SQL. El objetivo es que la base de datos devuelva en la respuesta la cadena de versión exacta que pide el lab usando un UNION SELECT contra MySQL.

## Proof of Concept

1. Abrir la categoría clothing, shoes and accessories y revisar el string exacto a recuperar en el hint del lab.

![01](evidence/01.png)

2. Capturar la request con burp y enviarla al repeater.

![02](evidence/02.png)

3. Probar el número de columnas y cuáles son de tipo texto.

Payload usado:

category=Clothing%2c+shoes+and+accessories' UNION SELECT 'abc','def'#

La respuesta refleja abc y def dentro del h1, lo que confirma que la consulta tiene 2 columnas y ambas aceptan texto.

![03](evidence/03.png)

4. Reemplazar una de las columnas por @@version para obtener la versión de la base de datos.

Payload usado:
category=Clothing%2c+shoes+and+accessories' UNION SELECT @@version,NULL#

La respuesta muestra la cadena 8.0.42-0ubuntu0.20.04.1, que coincide con el string pedido por el lab.

![04](evidence/04.png)

5. Lab solved!

![05](evidence/05.png)

## Mitigación

El problema de base es que la aplicación concatena el input del usuario directamente en el SQL. La solución correcta es usar consultas parametrizadas donde el valor de categoría se trata siempre como dato y nunca como código SQL.