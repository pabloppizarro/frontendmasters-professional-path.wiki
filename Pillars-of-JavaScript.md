
#### Execution Context

Cada vez que corremos código javascript el motor (V8) crea un “global execution context” donde va a correr todo nuestro código de forma secuencial y sincrónica. Guarda todas las variables y las declaraciones de funciones en la “Global Memory”.

#### Global Memory

Es la memoria global o “global scope” qué utiliza el motor para guardar referencias a las variables y a funciones.

```javascript
var num = 2;
 function pow(number){
   return number * number; 
  }
```

![js global memory](https://miro.medium.com/max/1600/1*tMw7xMoDVUHzzgws7vGuAg.png)

#### High Order functions

Propio del lenguaje funcional, son aquellas que pueden ser pasadas como variables, parámetros o retornadas como funciones mismas.
 
Las  pasadas por referencia a otras funciones son llamadas internamente. Esto permite abstraer la funcionalidad de la función de orden más bajo y simplemente ser llamada para que haga su trabajo.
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