## Descripción

La consulta de stock valida el destino con una lista de hosts permitidos. La diferencia entre cómo se valida la URL y cómo se interpreta al hacer la solicitud permite llegar al panel interno pese al filtro.

## Proof of Concept

1. Abrir un producto y capturar la request de consulta de stock con burp. 

![01](evidence/01.png)

2. Enviar la request al repeater y probar un destino local directo. La respuesta indica que el host externo debe ser stock.weliketoshop.net.

![02](evidence/02.png)

![03](evidence/03.png)

3. En el repeater armar la URL para que el validador encuentre el host permitido pero el cliente que hace la request se conecte al destino interno.

Payload usado:

stockApi=http://localhost:80#stock.weliketoshop.net/admin

Esto funciona porque el validador solo revisa que stock.weliketoshop.net aparezca en la URL, pero el cliente que hace la solicitud interpreta todo lo que sigue al # como fragmento y lo descarta, conectándose en realidad a localhost.

![04](evidence/04.png)

4. Desde el recurso interno dirigir la solicitud hacia el endpoint que elimina a carlos.

Payload usado:

stockApi=http://localhost:80#stock.weliketoshop.net/admin/delete?username=carlos

![05](evidence/05.png)

5. Lab solved!

![06](evidence/06.png)

## Mitigación

El problema de base es que la validación compara la URL como texto en vez de interpretarla de la misma forma que el cliente que hace la solicitud. La solución correcta es analizar la URL con una biblioteca confiable, comparar el host normalizado y la IP resuelta contra una lista de destinos permitidos, y bloquear direcciones locales e internas.