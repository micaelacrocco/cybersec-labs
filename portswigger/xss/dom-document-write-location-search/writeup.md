# Lab: DOM XSS in document.write sink using source location.search
## Descripción

La página toma el valor del parámetro search de la URL y lo usa con document.write para generar contenido. Como ese valor no se trata como texto seguro, se puede alterar el HTML que el navegador incorpora a la página.

## Proof of Concept

1. Abrir la página del lab y hacer una búsqueda normal con el término hola.

![01](evidence/01.png)

2. Inspeccionar el DOM y encontrar que el valor de búsqueda se incorpora dentro del atributo src de una imagen generada por document.write.

![02](evidence/02.png)

3. Buscar en el DOM la referencia a document.write para confirmar el sink exacto que arma la página a partir del término de búsqueda.

![03](evidence/03.png)

4. Probar con texto y marcado HTML inocuo en el campo de búsqueda para ver cómo se comportan las comillas y las etiquetas en ese contexto.

Payload usado:

"><b>hola</b>

![04](evidence/04.png)

5. Enviar la búsqueda y observar que el marcado aparece interpretado en la página en vez de mostrarse como texto literal. Esto confirma que el valor sale del atributo src y afecta el HTML generado, porque document.write interpreta el contenido como marcado.

![05](evidence/05.png)

## Mitigación

El problema de base es que la aplicación inserta datos de la URL con document.write sin tratarlos como texto. La solución correcta es usar textContent para mostrar texto y crear elementos con las API del DOM. Si se necesita aceptar HTML, aplicar una sanitización adecuada y una política de seguridad de contenido como defensa adicional.