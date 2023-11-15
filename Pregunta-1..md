# 1. Crear una función con nombre (integracion) que use el método de Simpson para calcular el valor aproximado de cualquier función. Se recomienda Analizar lo siguiente:

     def integracion(a: Double, b: Double, f: Double => Double): Double  = {

       (b - a) * ((f(a) + 4 * f((a + b) / 2) + f(b)) / 6)

     }
### 1. El tipo de dato que devolverá la función integracion
     Devolverá un Double
### 2. ¿Cuáles son los parámetros que recibe la función? 
     La función está usando como parámetro 2 valores de tipo Double: a y b. Además usa
    como parámetro una función que tiene como parámetro un Double y devuelve otro Double