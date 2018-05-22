# 21-05-2018 - Manejo de excepciones

En la medida de los posible si hay un error y nos podemos recuperar de él y continuar con nuestra aplicación, mejor. Por eso, hay varios métodos que nos pueden servir para este cometido:

- **Throw:** Lanza un error y se para la ejecución.

- **Try:** intenta ejecutar la función y, si tuviera algún error (throw)...

- **Catch:** ...lo captaría este _catch_ y nos lo enseñaría.

Por ejemplo, tenemos esta función que lanza el error a través del throw:

![lanzaError definicion](https://github.com/Alienah/training-kairos/blob/master/image/standard/try-catch-throw_lanzaError.png)

Antes de continuar, tenemos que aclarar que en un caso real, no pondríamos el _throw_ ahí, tan expuesto, sino en una condición, ya que si no, siempre se lanzaría el error y no nos serviría para controlar la aplicación. Sin embargo, para entender su funcionamiento, vamos a hacerlo de esta manera para que siempre se lance y veamos hacia dónde va.

Dicho esto, ahora vamos a ejecutar _lanzaError_:

![lanzaError ejecución](https://github.com/Alienah/training-kairos/blob/master/image/standard/try-catch-throw_lanzaError2.png)

Como vemos en la consola, cuando se ejecuta la función, sólo se ejecuta el _console.log_ que incluye la _a_, eso es porque tiene un **_throw_** inmediatamente después, que además de lanzar un error, detiene la ejecución y, por tanto ya no continúa con el _console.log(‘b’)_. Además, nos está avisando de que hay un error no capturado.

Por lo tanto, por encima de esta función deberíamos tener otra que capture ese error (y así manejamos ese _Uncaught_), por ejemplo sería así:

![capturaError definicion](https://github.com/Alienah/training-kairos/blob/master/image/standard/try-catch-throw_capturaError.png)

Vamos por partes: 

En esta función tenemos por un lado un método _**try**_, que lo que hace es “intentar” ejecutar lo que hay dentro, que en este caso son dos cosas:
- nuestra función _lanzaError()_
- un _console.log_

Por otro lado, tenemos un método **_catch_**, que recibe un parámetro “error”, que va a ser el _throw_ de la función del nivel inferior, en este caso _lanzaError()_, es decir, que va a capturar ese error y nos lo va a mostrar, pero lo más importante de todo es que nuestra aplicación NO se va a detener, gracias a que hemos manejado ese error.

Así pues, si ejecutamos la función, nos aparece esto en la consola:

![capturaError resultado](https://github.com/Alienah/training-kairos/blob/master/image/standard/try-catch-throw_capturaError2.png)

Vemos que la función lo primero que hace es ejecutar nuestro _lanzaError()_, con lo cual, nos muestra   el _a_ y, como existe un error, ya que la función anterior lo ha lanzado, pues ha entrado en el _catch_, lo ha capturado y nos lo muestra, y además nos muestra el otro _console.log_ que tenía el _catch_.

## Ejemplo con un callback

Aunque comprender lo anterior ya es suficiente, quiero mostrar un ejemplo de un **_try-catch_** con un callback como parámetro, simplemente para hacer varias pruebas y asimilar mejor el funcionamiento.

Tenemos por un lado nuestra función que lanza el error con _throw_:

![lanza error con callback](https://github.com/Alienah/training-kairos/blob/master/image/standard/try-catch-callback_2.png)

Y por otro lado la función que maneja esos throws a través de un callback:

![captura con callback](https://github.com/Alienah/training-kairos/blob/master/image/standard/try-catch-callback_1.png)

Hasta aquí todo bien. Ahora vamos a probar a ejecutar la función throws así:

    throws(inferior());

¿Qué crees que pasará?

![resultado callback 1](https://github.com/Alienah/training-kairos/blob/master/image/standard/try-catch-callback_resultado1.png)


Que, debido a la norma del lenguaje que dice que una expresión se empieza a leer de dentro hacia afuera, lo que ha ocurrido aquí es que se ha ejecutado _inferior()_ antes de entrar en _throws()_. Así pues, _inferior_ tiene un _console.log(‘a’)_ y un _throws_, que en ese caso no se ha podido capturar porque no ha llegado a entrar en _throws_, por lo tanto, aparece como _Uncaught error_.

Si quisiésemos obtener el comportamiento esperado tendríamos que ejecutarlo así:

    throws(inferior);

Y ya obtendríamos:

![resultado 2](https://github.com/Alienah/training-kairos/blob/master/image/standard/try-catch-callback_resultado2.png)

## Conclusión

Es importante manejar los errores y escenarios posibles en nuestra aplicación, sin embargo, el uso del _throw-try-catch_ debería limitarse a aquellas situaciones que son excepcionales. Para el resto de situaciones podemos manejarlo de otras maneras, como por ejemplo, condicionales (_if_, _else_...)