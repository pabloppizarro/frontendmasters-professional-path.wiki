
El lenguaje funcional, de un solo hilo y sincrónico (si, debajo del capó js no es async) que nos ha dado la madre digital. 

#### 1. Execution Context

Cada vez que corremos código javascript el motor (V8) crea un “global execution context” donde va a correr todo nuestro código de forma secuencial y sincrónica. Guarda todas las variables y las declaraciones de funciones en la “Global Memory”.

#### 2. Global Memory

Es la memoria global o “global scope” qué utiliza el motor para guardar referencias a las variables y a funciones.

```javascript
var num = 2;
 function pow(number){
   return number * number; 
  }
```

![js global memory](https://miro.medium.com/max/1600/1*tMw7xMoDVUHzzgws7vGuAg.png)

#### 3. Call Stack
En términos generales es el mecanismo del motor JS para hacer trackeo de el orden de ejecución de las funciones y referencias a las mismas. Como dijimos anteriormente, JS es un lenguaje de un SOLO hilo y sincrónico, es decir, no entiende de asincronismo muy internamente. 

![callstack](https://i.ytimg.com/vi/2ZH_1d8TYVg/maxresdefault.jpg)

#### High Order functions

> Antes que nada: funciones = arrays = objetos
Propio del lenguaje funcional, son aquellas funciones que reciben o retornan funciones.
 
Las  pasadas por referencia a otras funciones de "alto orden" son ejecutadas internamente como "callbacks" . Esto permite abstraer la funcionalidad de la función de orden más bajo y simplemente ser llamada para que haga su trabajo.

- Cuando pasamos una función sin paréntesis, estamos pasando el objeto función en si mismo.
- Cuando pasamos la función con paréntesis, estamos pasando su ejecución en si y posiblemente el valor que retorne. 

Ejemplo de pasar una función como parámetro: 

```javascript
//High Order Functions

// example 1
function copyAndArrayAndManipulate(array, instrucctions) {
  const output = []
  for (let i = 0; i < array.length; i++) {
    const element = array[i];
    output.push(instrucctions(element));
  }

  return output;
}

function multiplyBy2(input) { return input * 2 };

const result = copyAndArrayAndManipulate([1, 2, 3], multiplyBy2);
console.log(result);

// output [2,4,6]


```
Podríamos pasar la referencia al objeto función y llamarlo después, simplemente parece un cambio de firma.
```javascript
let porTres = function(numero) {
  return numero * 3;
}

const multiplicaTres = porTres;

console.log(multiplicaTres(10)); //30
```
Podríamos también devolver una función y acá es donde se pone ricarda la cosa.
```javascript
function masGrandeQue(n) {
  return (m) => m > n;
}

const masGrandeQue10 = masGrandeQue(10);
const masGrandeQue20 = masGrandeQue(20);

console.log(masGrandeQue10(12)); //true
console.log(masGrandeQue20(12)); //false
```