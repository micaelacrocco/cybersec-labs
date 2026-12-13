# lab: Stored XSS into HTML context with nothing encoded
## Descripción

El formulario de comentarios guarda el contenido y después lo muestra en la entrada del blog. Como el dato almacenado se vuelve a insertar en HTML sin codificación, puede afectar a quienes visiten esa página.

## Proof of Concept

1. Abrir una entrada del blog y bajar hasta el formulario para dejar un comentario. El campo de comentario permite probar cómo se procesa el contenido enviado.

![01](evidence/01.png)

2. Enviar un valor simple (123) y revisar el HTML de la página con view-source. El dato queda guardado y se muestra dentro del contenido de la entrada, lo que confirma que no es solo un reflejo temporal.

![02](evidence/02.png)

3. En el campo de comentario, reemplazar el texto de prueba por un script.

Payload usado:

<script>alert('hacked')</script>

Se usó porque el comentario se guarda y vuelve a mostrarse sin codificación, haciendo que el navegador lo interprete como contenido activo.

![03](evidence/03.png)

4. Lab solved!

## Mitigación

El problema de base es que la aplicación guarda el comentario y lo vuelve a mostrar sin codificarlo. La solución correcta es codificar los comentarios al mostrarlos y sanitizar el HTML si se permite formato. Conviene validar en el servidor y no confiar en que el navegador o el formulario conviertan el contenido en seguro.