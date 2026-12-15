# Lab: SQL injection UNION attack, determining the number of columns returned by the query
## Descripción

El filtro de categorías es vulnerable a inyección SQL. Antes de poder extraer datos con UNION hace falta determinar cuántas columnas devuelve la consulta original porque UNION SELECT exige que ambas consultas tengan el mismo número de columnas.

## Proof of Concept

1. Abrir una categpría y capturar la request con burp.

![01](evidence/01.png)

2. Enviar la request al repeater.

![02](evidence/02.png)

3. Probar con una sola columna.

Payload usado:

category=Accessories' UNION SELECT NULL--

La respuesta da 500 internal server error lo que indca que la consulta original no tiene una sola columna.

![03](evidence/03.png)

4. Agregar columnas de a una hasta que la respuesta sea exitosa.

Payload usado:

category=Accessories' UNION SELECT NULL,NULL,NULL--

La respuesta da 200OK, lo que confirma que la consulta original devuelve 3 columnas.

![04](evidence/04.png)

5. Lab solved!

![05](evidence/05.png)

## Mitigación

El problema de base es que la aplicación concatena el input del usuario directamente en el SQL. La solución correcta es usar consultas parametrizadas donde el valor de categoría se trata siempre como dato y nunca como código SQL.