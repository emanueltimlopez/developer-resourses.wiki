# Javascript - Semana 6

Javascript es la funcionalidad de la web, pero no se limita solo a ser ejecutado por un navegador web, sino que puede ser usado para mucho más, desde aplicaciones móviles hasta videojuegos (o inclusive [cohetes](https://os-system.com/blog/javascript-in-space-spacex-devs-have-shared-crewdragons-tech-stack/)). 

El uso más común que vamos a encontrar de este lenguaje es el de dar interacción y funcionalidad al HTML, se puede mover un elemento, leer valores de un formulario, cambiar estilos, hacer calculos, ejecutar acciones mediante un botón, etc.

Vamos a empezar viendo cómo ejecutar código de la forma más sencilla.

#### Hello World

Así como el CSS se coloca en el HTML con la etiqueta ___<style>___ el Javascript hace uso de la etiqueta ___<script>___. Por lo que si añadimos lo siguiente dentro del ___body___ de nuestro HTML:

    <script>
        console.log('Hello World')
    </script>

Luego abrimos el HTML en nuestro navegador, y dentro de las dev tools nos ubicamos en la ___pestaña consola___, podemos ver como se imprime el mensaje que coloquemos dentro de ese ___console.log___

Podriamos hacer algo un poco más complejo, como una suma e imprimir en pantalla el resultado con un texto:

    <script>
        const suma = 356 + 854
        console.log('la suma es: ', suma)
    </script>

O ir más lejos, hacer la suma e imprimir el resultado en nuestro HTML:

    <script>
        const suma = 356 + 854
        const texto = 'la suma es: ' + suma

        document.write(texto)
    </script>

En solo unas líneas podemos hacer una operación que impacte en el navegador. Esto es Javascript, un lenguaje de programación muy fácil de empezar a usar, versatil y potente.

### Material

Esta es una pequeña y muy rápida introducción a Javascript, pero les dejo para que vean más sobre algunos temas:

- Consola del navegador, variables, tipos de datos y condicionales (15 minutos): https://www.youtube.com/watch?v=0NZ_r_Cnkzg
- Archivos .js, condicionales, interactuar con el HTML, funciones (10 minutos): https://www.youtube.com/watch?v=54Oi-HaMZ7E
- interacción con el HTML, condicionales, bucles, funciones (19 minutos): https://www.youtube.com/watch?v=Q9fwkpxr3Dw
- Formulario con HTML y Javascript (11 minutos): https://www.youtube.com/watch?v=htndHBVoaSI
- Articulo sobre fundamentos del lenguaje: https://developer.mozilla.org/es/docs/Learn/Getting_started_with_the_web/JavaScript_basics

Les dejo tambien para que vayan viendo que tan grande es el mundo de JS, el análisis de una encuesta que se hace todos los años sobre el ecosistema del lenguaje (14 minutos): https://www.youtube.com/watch?v=q5jix5Wuzg4