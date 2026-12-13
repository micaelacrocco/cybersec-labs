## Descripción

Combina una validación de destino con una redirección abierta en un sitio permitido. La primera dirección parece aceptable, pero la redirección hace que el servidor termine consultando un recurso interno.

## Proof of Concept

1. Abrir un producto y revisar la request de consulta de stock. 
![01](evidence/01.png)

2. Interceptar la request con burp y probar un destino interno directamente. El filtro lo rechaza porque no coincide con el host externo permitido.

![02](evidence/02.png)

![03](evidence/03.png)

3. En el repeater usar la ruta de redirección abierta del sitio permitido para que la primera dirección pase la validación y luego redirija al panel interno.

Payload usado:

stockApi=/product/nextProduct?currentProductId=1&path=http://192.168.0.12:8080/admin

Esto funciona porque se valida el destino inicial pero no se vuelve a comprobar el destino al seguir la redirección.

![04](evidence/04.png)

4. Desde el recurso interno dirigir la solicitud hacia el endpoint que elimina a carlos.

Payload usado:

stockApi=/product/nextProduct?currentProductId=1&path=http://192.168.0.12:8080/admin/delete?username=carlos

![05](evidence/05.png)

5. Lab solved!

![06](evidence/06.png)

## Mitigación

El problema de base es que la validación solo se aplica al destino inicial y no se repite al seguir la redirección. La solución correcta es validar cada destino después de resolverlo y volver a aplicar la política tras cada redirección. Si no son necesarias, conviene desactivar las redirecciones automáticas en las solicitudes del backend.