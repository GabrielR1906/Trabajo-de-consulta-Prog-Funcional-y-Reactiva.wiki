Inicialmente se crea una función definida llamada ``integracion``, la cual tiene como parámetros un valor ``a`` de tipo ``Double``, un valor ``b`` de tipo ``Double`` y una función llamada ``f`` que tiene como parámetro un valor de tipo ``Double`` y devuelve un ``Double``. Esta función llamada ``integracion`` devuelve un ``Double``

     def integracion(a: Double, b: Double, f: Double => Double): Double  = {
       (b - a) * ((f(a) + 4 * f((a + b) / 2) + f(b)) / 6)
     }

![captura 4](https://github.com/GabrielR1906/Trabajo-de-consulta-Prog-Funcional-y-Reactiva/assets/115769618/e2fce1b9-aab0-4a5c-ba2a-94e992e1f40a)

1.

Posteriormente se define otra función con el nombre ``f1``, la cual recibe como parámetro un valor ``x`` de tipo ``Double`` y devuelve otro ``Double``. La operación de esta función está definida en la imagen anterior. Posterior a la realización de la función, se llama a la función integración, enviando como parámetros los 2 valores dados en la imagen que son ``3``  y ``5``, cada uno será recibido en la función integracion como ``a`` y ``b`` respectivamente, y el último parámetro será ``f1``, la cuál será recibida en la función ``integracion`` como ``f``. En esta función se usa la función ``math.pow()``, la cual es usada para elevar un número, por ejemplo:  ``math.pow(x, 2)``  sirve para elevar ``x`` al cuadrado (x^2).

     def f1(x: Double): Double = -math.pow(x, 2) + 8 * x - 12
     integracion(3,5,f1)


2.

A continuación se continúa con el siguiente ejercico, en este caso se sigue usando la función ``math.pow()``. El nombre de la función es ``f2``, esto con el objetivo de diferenciar cada función y que no se repitan los nombres. En este ejercico los valores de ``a`` y ``b`` serán ``0`` y ``2`` respectivamente, por lo tanto al llamar a la función ``integración``, los parámetros que se le enviará son ``0, 2, f2``

     def f2(x:Double): Double = 3 * math.pow(x, 2)
     integracion(0,2,f2)


3.

En este ejercicio se define una función ``f3``, y los valores de ``a`` y ``b`` serán ``-1`` y ``1``. Por lo tanto al llamar a la función ``integracion``, se le dará los parámetros: ``-1, 1, f3``.

     def f3(x:Double): Double = x + 2 * math.pow(x, 2) - math.pow(x, 3) + 5 * math.pow(x,4)
     integracion(-1,1,f3)


4.

En este ejercicio se define una función ``f4``, y los valores de ``a`` y ``b`` serán ``1`` y ``2``. Por lo tanto al llamar a la función ``integracion``, se le dará los parámetros: ``1, 2, f4``. 

     def f4(x:Double): Double = (2 * x + 1) / (math.pow(x, 2) + x)
     integracion(1,2,f4)


5.

En este ejercicio se define una función ``f5``. En este caso se necesitaba usar el ``número e (Número de Euler)``, por lo que se utilizó su valor aproximado, el cuál es: ``2.7182818284``. Los valores de ``a`` y ``b`` serán ``0`` y ``1``. Por lo tanto al llamar a la función ``integracion``, se le dará los parámetros: ``0, 1, f5``.

     def f5(x: Double): Double= math.pow(2.7182818284, x)
     integracion(0,1,f5)


6.

En este ejercicio se define una función ``f6``. En este caso es necesario realizar una raíz cuadrada, para lo cual se podía ralizar de varias formas, algunas de ellas son usar la función ``math.pow()`` de la siguiente manera: ``math.pow((x - 1), 1/2)`` o también se puede usar una función para la raíz cuadrada, la cual es ``math.sqrt()`` de la siguiente manera ``math.sqrt(x - 1)``, en este ejercició usé la función ``math.sqrt()``. Los valores de ``a`` y ``b`` serán ``2`` y ``3``. Por lo tanto al llamar a la función ``integracion``, se le dará los parámetros: ``2, 3, f6``. 

     def f6(x:Double): Double = 1 / math.sqrt(x - 1)
     integracion(2,3,f6)


7.

En este ejercicio se define una función ``f7``, y los valores de ``a`` y ``b`` serán ``0`` y ``1``. Por lo tanto al llamar a la función ``integracion``, se le dará los parámetros: ``0, 1, f7``.

     def f7(x: Double): Double = 1 / (1 + math.pow(x, 2))
     integracion(0,1,f7)


Para calcular el error que se presenta en cada aproximación, es necesario usar la fórmula: El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido. ``|valorEsperado - valorObtenido|``

Para pasar esto a código, lo primero es definir una función llamada ``errorAproximacion``, la cual tiene como parámetos el valor esperado, que está dado en cada ejercicio de la imagen presentada anteriormente, y el valor obtenido, que fue el resultado de los procesos realizados anteriormente.

El valor esperado es el valor ``valorEsperado`` de tipo ``Double`` y el valor obtenido es el valor ``valorObtenido`` de tipo ``Double``. La función ``errorAproximacion`` devolverá un valor de tipo ``Double``. En la función ``errorAproximacion`` se está usando la función ``math.abs()``, la cuál sirve para obtener el valor absoluto de un valor, por lo tanto se está calculando el valor absoluto de la resta entre el valor esperado y el valor obtenido.

     def errorAproximacion (valorEsperado: Double, valorObtenido: Double): Double = {
       math.abs(valorEsperado - valorObtenido)
     }

1.

En este ejercicio se está almacenando el resultado de usar la función ``errorAproximacion`` en el valor ``errorAproximacion1``. La función ``errorAproximacion`` tiene como parámetros ``7.33``, que es el ``valorEsperado`` y el resultado de la función ``integración`` con los parámetros ``3, 5, f1`` es el ``valorObtenido``.

     val errorAproximacion1 = errorAproximacion(7.33, integracion(3,5,f1))

2.

En este ejercicio se está almacenando el resultado de usar la función ``errorAproximacion`` en el valor ``errorAproximacion2``. La función ``errorAproximacion`` tiene como parámetros ``8``, que es el ``valorEsperado`` y el resultado de la función ``integración`` con los parámetros ``0, 2, f2`` es el ``valorObtenido``.

     val errorAproximacion2 = errorAproximacion(8, integracion(0,2,f2))

3.

En este ejercicio se está almacenando el resultado de usar la función ``errorAproximacion`` en el valor ``errorAproximacion3``. La función ``errorAproximacion`` tiene como parámetros ``3.333``, que es el ``valorEsperado`` y el resultado de la función ``integración`` con los parámetros ``-1, 1, f3`` es el ``valorObtenido``.

     val errorAproximacion3 = errorAproximacion(3.333, integracion(-1,1,f3))

4.

En este ejercicio se está almacenando el resultado de usar la función ``errorAproximacion`` en el valor ``errorAproximacion4``. La función ``errorAproximacion`` tiene como parámetros ``1.09861``, que es el ``valorEsperado`` y el resultado de la función ``integración`` con los parámetros ``1, 2, f4`` es el ``valorObtenido``.

     val errorAproximacion4 = errorAproximacion(1.09861, integracion(1,2,f4))

5.

En este ejercicio se está almacenando el resultado de usar la función ``errorAproximacion`` en el valor ``errorAproximacion5``. La función ``errorAproximacion`` tiene como parámetros ``1.71828``, que es el ``valorEsperado`` y el resultado de la función ``integración`` con los parámetros ``0, 1, f5`` es el ``valorObtenido``.

     val errorAproximacion5 = errorAproximacion(1.71828, integracion(0,1,f5))

6.

En este ejercicio se está almacenando el resultado de usar la función ``errorAproximacion`` en el valor ``errorAproximacion6``. La función ``errorAproximacion`` tiene como parámetros ``0.828427``, que es el ``valorEsperado`` y el resultado de la función ``integración`` con los parámetros ``2, 3, f6`` es el ``valorObtenido``.
     val errorAproximacion6 = errorAproximacion(0.828427, integracion(2,3,f6))

7.

En este ejercicio se está almacenando el resultado de usar la función ``errorAproximacion`` en el valor ``errorAproximacion2``. La función ``errorAproximacion`` tiene como parámetros ``0.785398``, que es el ``valorEsperado`` y el resultado de la función ``integración`` con los parámetros ``0, 1, f7`` es el ``valorObtenido``.

     val errorAproximacion7 = errorAproximacion(0.785398, integracion(0,1,f7))

De esta forma se calcula el error en la aproximación.