## Funciones

Las funciones son bloques de código en el que podemos __separar lógica__, permitiendo __reutilizarla__ sin necesidad de escribir el mismo código una y otra vez.

Toda función __puede tomar una entrada y devolver una salida__, y en Javascript puede declararse de diferentes formas. Aunque la más común es:

```js
function suma(numeroUno, numeroDos) {
  return numeroUno + numeroDos
}
```

### Material

- [Documentación Funciones](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Funciones)
- [Documentación Arrays](https://developer.mozilla.org/es/docs/Web/JavaScript/Referencia/Objetos_globales/Array)
- Funciones (video de 31 minutos): https://www.youtube.com/watch?v=BUCvlHqf-iI
- [Fundamentos de los tipos de Funciones](https://lenguajejs.com/javascript/fundamentos/funciones/)


### Ejemplo de uso

Pensemos en un héroe, que tiene diferentes habilidades y las colocamos todas en un array, nos quedaría algo así:

```js
let habilidades = ['salto alto', 'crecer comiendo hongos', 'morir repetidas veces']
```

Luego queremos añadir una habilidad más y ordenar la lista alfabéticamente, por lo que nos quería de esta forma:

```js
let habilidades = ['salto alto', 'crecer comiendo hongos', 'morir repetidas veces']

habilidades.push('saltar sobre enemigos')
habilidades.sort()

console.log(habilidades) // Salida: [ "crecer comiendo hongos", "morir repetidas veces", "saltar sobre enemigos", "salto alto" ]
```

Después resulta que tenemos que añadir dos habilidades más, nuestro código quedaría de la siguiente manera:

```js
let habilidades = ['salto alto', 'crecer comiendo hongos', 'morir repetidas veces']

habilidades.push('saltar sobre enemigos')
habilidades.sort()

habilidades.push('tirar bolas de fuego')
habilidades.sort()

habilidades.push('volar')
habilidades.sort()

console.log(habilidades) // Salida: [ "crecer comiendo hongos", "morir repetidas veces", "saltar sobre enemigos", "salto alto", "tirar bolas de fuego", "volar" ]
```

Si queremos realizar más operaciones sobre esa lista de habilidades se va complicando cuando nuestra aplicación tenga muchas más líneas de código, por lo que vamos a __evitar siempre escribir código que se repita__.

Este problema podemos evitarlo con __funciones__, estos bloques de código que podemos declarar y luego usar donde queramos, las veces que sea necesario. En nuestro caso quedaría de la siguiente manera:

```js

function ganarHabilidad(habilidadesActuales, habilidadNueva) {
  habilidadesActuales.push(habilidadNueva)
  habilidadesActuales.sort()
  return habilidadesActuales
}

let habilidades = ['salto alto', 'crecer comiendo hongos', 'morir repetidas veces']

let nuevasHabilidades = ganarHabilidad(habilidades, 'saltar sobre enemigos')
nuevasHabilidades = ganarHabilidad(habilidades, 'tirar bolas de fuego')
nuevasHabilidades = ganarHabilidad(habilidades, 'volar')

console.log(nuevasHabilidades) // Salida: [ "crecer comiendo hongos", "morir repetidas veces", "saltar sobre enemigos", "salto alto", "tirar bolas de fuego", "volar" ]
```

En este caso solo reutilizamos dos líneas de código, pero a medida que eso crece y se utiliza en diferentes lugares cobra más sentido aún. __Las funciones son una herramienta muy útil para hacer nuestro código mantenible y fácil de leer__.
