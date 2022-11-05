### Objetivo:
Usando el programa del área bajo la curva, determine el número de threads óptimo para
el cálculo de la solución con el mayor número de puntos que permita la arquitectura de su
procesador. Debe mostrar una gráfica que permita observar cómo determinó su resultado
y la selección de número de threads en cada prueba.

### Desarrollo:
Para llevar a cabo esta actividad primariamente tuvimos que desarrollar un programa que
resolviera una integral de la manera en que calculaba pequeños rectángulos debajo de la
curva de la integral, llevando al máximo número de rectángulos que fuera posible a
nuestro sistema operativo resolver, en mi caso fue de 1.0xe9.
Después creamos otro programa que resolviera la misma integral, pero esta vez con
OpenMP, se variaron los números de threads a usar, se tomo nota del tiempo en que
tomaba el programa a correr en cada caso y se observaron los siguientes resultados.

### Resultados:

![image](https://user-images.githubusercontent.com/75091603/200093524-bd55780d-e779-4357-bf60-e18660cc29a2.png)

En total se realizaron 17 pruebas en la que el número de threads fue aumentando de
manera que se pudieran ver diferencias y se paró de realizar pruebas cuando el resultado
dejo de variar.

![image](https://user-images.githubusercontent.com/75091603/200093532-089dcd5b-db9f-4e89-88fb-25be24f04a25.png)
Como podemos observar entre 1 y 10 threads el tiempo de ejecución fue aumentando,
después, de 11 a 40 el tiempo fue reduciendo, finalmente de 41 en adelante el tiempo de
ejecución se mantuvo constante.

### Conclusión:
En conclusión, podemos decir que el número de threads óptimo para la ejecución de este
programa se encuentra alrededor de los 45 threads, pues con un número menor a este
podría llevar más tiempo de ejecución, mientras que con un numero mayor sería un
desperdicio de recursos pues el tiempo de ejecución es básicamente el mismo.

### Referencias:
J. L. Hennesey, D. A. Patterson (2012)
Computer Architecture: A quantitative approach
Morgan Kaufmann

Barbara Chapman, Gabriele Jost, Ruud vander Pas (2008)
Using OpenMP
The MIT Press

Shameen Akhter, Jason Roberts (2006)
Multi-Core Programming: Increasing erformance through Software Multi-Threading

