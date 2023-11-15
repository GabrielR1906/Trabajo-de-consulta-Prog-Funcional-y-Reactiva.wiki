# Calcula el error que se presenta en cada aproximación. 
## El error es igual al valor absoluto de la resta entre el valor esperado y el valor obtenido, así:

`|ValorEsperado - ValorObtenido`


![captura 4](https://github.com/GabrielR1906/Trabajo-de-consulta-Prog-Funcional-y-Reactiva/assets/115769618/bf0855f7-3202-4084-a213-e3e8b6d814de)

Para calcular el error, debes elaborar una función que haga el cálculo respectivo.

### 1.
     val errorAproximacion1 = errorAproximacion(7.33, integracion(3,5,f1))
### 2.
     val errorAproximacion2 = errorAproximacion(8, integracion(0,2,f2))
### 3.
     val errorAproximacion3 = errorAproximacion(3.333, integracion(-1,1,f3))
### 4.
     val errorAproximacion4 = errorAproximacion(1.09861, integracion(1,2,f4))
### 5.
     val errorAproximacion5 = errorAproximacion(1.71828, integracion(0,1,f5))
### 6.
     val errorAproximacion6 = errorAproximacion(0.828427, integracion(2,3,f6))
### 7.
     val errorAproximacion7 = errorAproximacion(0.785398, integracion(0,1,f7))