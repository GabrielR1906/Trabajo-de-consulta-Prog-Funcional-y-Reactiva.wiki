# Aproxima el valor de las siguientes integrales definidas usando la función integracion creada en el paso 1.

![captura 4](https://github.com/GabrielR1906/Trabajo-de-consulta-Prog-Funcional-y-Reactiva/assets/115769618/e8eb7813-a68f-49fa-827c-6c1cd43002a7)

### 1.

     def f1(x: Double): Double = -math.pow(x, 2) + 8 * x - 12
     integracion(3,5,f1)


### 2.

     def f2(x:Double): Double = 3 * math.pow(x, 2)
     integracion(0,2,f2)


### 3.

     def f3(x:Double): Double = x + 2 * math.pow(x, 2) - math.pow(x, 3) + 5 * math.pow(x,4)
     integracion(-1,1,f3)


### 4.

     def f4(x:Double): Double = (2 * x + 1) / (math.pow(x, 2) + x)
     integracion(1,2,f4)


### 5.

     def f5(x: Double): Double= math.pow(2.7182818284, x)
     integracion(0,1,f5)


### 6.

     def f6(x:Double): Double = 1 / math.sqrt(x - 1)
     integracion(2,3,f6)


### 7.

     def f7(x: Double): Double = 1 / (1 + math.pow(x, 2))
     integracion(0,1,f7)

