## Descripción

Combina una expresión reflejada de AngularJS con una política CSP. La política limita la ejecución de scripts, pero no evita por sí sola que una biblioteca vulnerable interprete una entrada como expresión.

## Proof of Concept

1. Abrir el blog y confirmar que el lab ofrece acceso al exploit server. Ese servidor permite preparar una respuesta que después se entrega al navegador de la víctima.

![01](evidence/01.png)

2. En el exploit server, armar el body con un script que redirige al navegador de la víctima hacia la página vulnerable, inyectando una expresión AngularJS en el parámetro search.

Payload usado:

<script>
location='https://0abf005504be596b80e1801d00f40097.web-security-academy.net/?search=%3Cinput%20id=x%20ng-focus=$event.composedPath()|orderBy:%27(z=alert)(document.cookie)%27%3E#x';
</script>

Se eligió ng-focus con composedPath() porque AngularJS evalúa la expresión del filtro orderBy como código, aunque la CSP restrinja la ejecución directa de scripts inline. El input se enfoca automáticamente por el #x al final de la URL.

![02](evidence/02.png)

3. Entregar el exploit al navegador de la víctima. La alerta con document.cookie confirma que la combinación de la expresión vulnerable y la política CSP no detuvo la ejecución.

![03](evidence/03.png)

4. Lab solved!

![04](evidence/04.png)

## Mitigación

El problema de base es que la aplicación compila o evalúa expresiones de AngularJS que incluyen datos del usuario. La solución correcta es evitar ese patrón y mantener AngularJS actualizado. Aplicar codificación de salida y una CSP estricta sirve como defensa adicional, no como reemplazo de la corrección del contexto vulnerable.