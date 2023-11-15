**EJERCICIO 1**

  $$ \int_{3}^{5} (-x^2 + 8x - 12) \, dx \approx 7.33 $$

**RESOLUCION**

```
// Ejercicio 1:
// Definición de la función a integrar
val f: Double => Double = x => -(x * x) + 8 * x - 12
// Límites de integración
val a = 3.0
val b = 5.0
// Valor esperado proporcionado en el problema
val valorEsperado = 7.33
// Calcular la integral utilizando el método de Simpson 1/3
val resultado = integracion(f, a, b)
// Calcular el error
val error = calcularError(valorEsperado, resultado)
// Imprimir resultados
println("El resultado de la integración de Simpson 1/3 es: " + resultado)
println("El error en la aproximación es: " + error)
```

**EJERCICIO 2**
<p>$$ \int_{0}^{2} 3x^2 \, dx \approx 8 $$</p>

**RESOLUCION**

```
//Ejercicio 2:
// Definición de la función a integrar
val f2: Double => Double = x => 3 * (x * x)
// Nuevos límites de integración
val a2 = 0.0
val b2 = 2.0
// Nuevo valor esperado proporcionado en el problema
val valorEsperado2 = 8.0
// Calcular la integral utilizando el método de Simpson 1/3 con los nuevos parámetros
val resultado2 = integracion(f2, a2, b2)
// Calcular el error
val error2 = calcularError(valorEsperado2, resultado2)
// Imprimir resultados para la nueva integral
println("El resultado de la nueva integración de Simpson 1/3 es: " + resultado2)
println("El error en la aproximación es: " + error2)
```

**EJERCICIO 3**
<p>$$ \int_{-1}^{1} (x + 2x^2 - x^3 + 5x^4) \, dx \approx 3.333 $$</p>

**RESOLUCION**

```
//Ejercicio 3:
// Definición de la función a integrar
val f3: Double => Double = x => x + 2 * (x * x) - (x * x * x) + 5 * (x * x * x * x)
// Nuevos límites de integración
val a3 = -1.0
val b3 = 1.0
// Nuevo valor esperado proporcionado en el problema
val valorEsperado3 = 3.333
// Calcular la integral utilizando el método de Simpson 1/3 con los nuevos parámetros
val resultado3 = integracion(f3, a3, b3)
// Calcular el error
val error3 = calcularError(valorEsperado3, resultado3)
// Imprimir resultados para la nueva integral
println("El resultado de la nueva integración de Simpson 1/3 es: " + resultado3)
println("El error en la aproximación es: " + error3)
```
**EJERCICIO 4**

<p>$$ \int_{1}^{2} \frac{2x + 1}{x^2 + x} \, dx \approx 1.09861 $$</p>

**RESOLUCION**

```
//Ejercicio 4:
// Definición de la función a integrar
val f4: Double => Double = x => (2 * x + 1) / (x * x + x)
// Nuevos límites de integración
val a4 = 1.0
val b4 = 2.0
// Nuevo valor esperado proporcionado en el problema
val valorEsperado4 = 1.09861
// Calcular la integral utilizando el método de Simpson 1/3 con los nuevos parámetros
val resultado4 = integracion(f4, a4, b4)
// Calcular el error
val error4 = calcularError(valorEsperado4, resultado4)
// Imprimir resultados para la nueva integral
println("El resultado de la nueva integración de Simpson 1/3 es: " + resultado4)
println("El error en la aproximación es: " + error4)
```

**EJERCICIO 5**

<p>$$ \int_{0}^{1} e^x \, dx \approx 1.7182 $$</p>

**RESOLUCION**

```
//Ejercicio 5:
// Definición de la función a integrar
val fExponencial: Double => Double = x => math.pow(math.E,x)
// Límites de integración
val aExponencial = 0.0
val bExponencial = 1.0
// Valor esperado proporcionado en el problema
val valorEsperadoExponencial = 1.71828
// Calcular la integral utilizando el método de Simpson 1/3 con los nuevos parámetros
val resultadoExponencial = integracion(fExponencial, aExponencial, bExponencial)
// Calcular el error
val errorExponencial = calcularError(valorEsperadoExponencial, resultadoExponencial)
// Imprimir resultados para la nueva integral
println("El resultado de la integral definida de e^x es: " + resultadoExponencial)
println("El error en la aproximación es: " + errorExponencial)
```

**EJERCICIO 6**

<p>$$ \int_{2}^{3} \frac{1}{\sqrt{x} - 1} \, dx \approx 0.828427 $$</p>

**RESOLUCION**

```
//Ejercicio 6:
//Import para raiz cuadrada
import scala.math.sqrt
// Definición de la función a integrar
val f6: Double => Double = x => 1.0 / (sqrt(x) - 1)
// Nuevos límites de integración
val a6 = 2.0
val b6 = 3.0
// Nuevo valor esperado proporcionado en el problema
val valorEsperado6 = 0.828427
// Calcular la integral utilizando el método de Simpson 1/3 con los nuevos parámetros
val resultado6 = integracion(f6, a6, b6)
// Calcular el error
val error6 = calcularError(valorEsperado6, resultado6)
// Imprimir resultados para la nueva integral
println("El resultado de la nueva integral definida es: " + resultado6)
println("El error en la aproximación es: " + error6)
```

**EJERCICIO 7**

<p>$$ \int_{0}^{1} \frac{1}{1 + x^2} \, dx \approx 0.785398 $$</p>

**RESOLUCION**

```
//Ejercicio 7:
// Definición de la función a integrar
val f7: Double => Double = x => 1.0 / (1 + x * x)
// Nuevos límites de integración
val a7 = 0.0
val b7 = 1.0
// Nuevo valor esperado proporcionado en el problema
val valorEsperado7 = 0.785398
// Calcular la integral utilizando el método de Simpson 1/3 con los nuevos parámetros
val resultado7 = integracion(f7, a7, b7)
// Calcular el error
val error7 = calcularError(valorEsperado7, resultado7)
// Imprimir resultados para la nueva integral
println("El resultado de la nueva integral definida es: " + resultado7)
println("El error en la aproximación es: " + error7)
```


[**Introducción**](https://github.com/Paulespi24/ProgramacionFyR/wiki/CONSULTA-PROGRAMACION-FUNCIONAL-Y-REACTIVA)

[**Metodo de Simpson**](https://github.com/Paulespi24/ProgramacionFyR/wiki/Introduccion-al-Metodo-de-Simpson-1-3)