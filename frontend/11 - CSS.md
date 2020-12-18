### CSS

Este lenguaje de estilos nos va a permitir mejorar __visualmente__ la estructura de nuestro HTML y aplicar diferentes diseños, con fuentes, tamaños, efectos, animaciones, etc.

Para empezar a usarlo solo necesitas tener dentro de tu etiqueta HEAD, una etiqueta STYLE

    <!DOCTYPE html>
    <html>
          <head>
              <meta charset="utf-8"> <!-- Esto es para que nos tome correctamente los caracteres especiales como tildes -->

              <style>
                  <!-- Aca van los estilos -->
              </style>
         </head>
         <body>
            <h1>Título</h1>
            <p>Parrafo</p>
         </body>
    </html>

Otra forma tambien es añadir dentro de HEAD el link a una hoja de estilos:

    <link rel="stylesheet" href="styles.css">

#### Primeros estilos

Dentro de la etiqueta STYLE o del archivo styles.css vamos a ir definiendo los estilos usando selectores, estos son la forma de encontrar nuestros elementos dentro del HTML.

    h1 {
        color:red;
        font-size: 40px;
    }

    p {
        margin: 100px;
        background-color: blue;
    }


#### Selectores

Encontrar nuestros elementos usando las etiquetas se va a complicar bastante cuando tengamos much contenido en nuestro HTML, por eso vamos a ir usando diferentes tipos de selectores, por ejemplo, los de clase:

         <body>
            <h1 class="mi-titulo">Título</h1>
            <p class="mi-parrafo">Parrafo</p>

            <h1 class="mi-segundo-titulo">Título</h1>
            <p class="mi-segundo-parrafo">Parrafo</p>
         </body>

Y ahí ya podemos seleccionar cada elemento sin equivocarnos:

    mi-titulo {
      color: #666666;
    }
    mi-segundo-titulo{
      color: #454545;
    }