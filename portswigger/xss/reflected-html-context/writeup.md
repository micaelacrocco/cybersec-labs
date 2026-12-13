## Descripción

El buscador refleja el texto enviado en la página de resultados. Como el contenido se inserta en el HTML sin codificación, el navegador lo interpreta como marcado y puede ejecutar contenido activo.

## Proof of Concept

1. Abrir el blog y realizar una búsqueda normal con hi. El texto enviado aparece en la página de resultados, así que ese campo es un punto de entrada para revisar.

![01](evidence/01.png)

2. Probar con un valor simple (123456) y revisar el HTML de la respuesta con view-source. El valor aparece dentro del h1 de la página sin transformarse en texto seguro.

![02](evidence/02.png)

![03](evidence/03.png)

3. Enviar una prueba de marcado inocua: <b>hola</b>. Al mostrarse con formato, se confirma que el navegador interpreta el contenido como HTML en lugar de tratarlo como texto.

![04](evidence/04.png)

4. Reemplazar la prueba por un script.

Payload usado:

<script>alert('hacked')</script>

Se usó porque el valor se inserta sin codificación y el navegador lo interpreta como contenido activo. La alerta confirma la ejecución.

![05](evidence/05.png)

![06](evidence/06.png)

5. Lab solved!

## Mitigación

El problema de base es que la aplicación inserta los datos del usuario en el HTML sin codificarlos. La solución correcta es codificar los datos antes de insertarlos en la página, según el contexto HTML en que se usan. Para contenido enriquecido, aplicar una sanitización con lista permitida y evitar insertar entradas del usuario como HTML.