# Pillars of JavaScript

#### Execution Context

Cada vez que corremos código javascript el motor (V8) crea un “global execution context” donde va a correr todo nuestro código de forma secuencial y sincrónica. Guarda todas las variables y las declaraciones de funciones en la “Global Memory”.

#### Global Memory

Es la memoria global o “global scope” qué utiliza el motor para guardar referencias a las variables y a funciones.

`var num = 2;
 function pow(number ){
   return number * 2; 
  }
`

![js global memory](https://miro.medium.com/max/1600/1*tMw7xMoDVUHzzgws7vGuAg.png)