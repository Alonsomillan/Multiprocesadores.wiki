### Objetivo:
Desarrollar los programas necesarios para medir:
1) Velocidad de lecto-escritura de la memoria RAM de su equipo mediante threads
en comparación con la cache
2) Velocidad de lecto-escritura del disco duro de su equipo mediante threads en
comparación con la cache
3) La operación matemática(exponencial, potencia, trigonométrica, etc.) más lenta
en comparación con la suma.

### Desarrollo:
Para el desarrollo de esta actividad se tuvieron que realizar 3 códigos diferentes,
de los cuales 2 ya se habían desarrollado anteriormente para actividades previas y
solo se tuvieron que hacer ciertas modificaciones para que la ejecución de estos
nos regresara lo que necesitábamos respecto a la actividad.
Cada programa se ejecuto con el uso de 6 threads y con 10,000,000 pasos para
que pudiéramos comparar los resultados con exactamente las mismas variables.
El primer código realiza una integral usando unicamente la cache como memoria y
con suma de cuadrados, nos regresa el valor de pi y el tiempo de ejecución.
El segundo código realiza la ecuación de Euler utilizando el disco duro(HD) como
medio de almacenamiento, nos regresa el valor y el tiempo de ejecución.
El tercer código realiza igualmente la ecuación de Euler pero esta vez con array
para que esta vez se almacene en la RAM, dándonos como salida el valor y
tiempo de ejecución.
Para la tercera parte de esta actividad se cambio la operación principal del primer
código y se multiplico el numero de pasos empleado por 10 para tener una mayor
diferencia del tiempo.

### Codigo
```c



```

### Resultados:

![image](https://user-images.githubusercontent.com/75091603/200093641-0685471e-129a-4b96-83f4-01b02d65e29d.png)

Velocidad de lecto escritura de la memoria cache


![image](https://user-images.githubusercontent.com/75091603/200093674-beb27e65-1986-4124-b119-abc4aa92921d.png)

Velocidad de lecto escritura del disco duro


![image](https://user-images.githubusercontent.com/75091603/200093688-49369424-f3e8-4642-bf0a-63fbce4d0d62.png)

Velocidad de lecto escritura de la memoria RAM


![image](https://user-images.githubusercontent.com/75091603/200093701-1005faf7-2841-4360-94c9-5cd9a7543ff5.png)

Velocidad de lecto escritura de la memoria cache con coseno


![image](https://user-images.githubusercontent.com/75091603/200093751-1d19c18f-408d-4f8e-a8a9-0d586e119938.png)

Velocidad de lecto escritura de la memoria cache con potencia


![image](https://user-images.githubusercontent.com/75091603/200093759-47312f7d-ea6b-4d41-9be7-80845201babd.png)

Velocidad de lecto escritura de la memoria cache con exponencial


### Conclusión:
En conclusión podemos ver que la lecto escritura usando la memoria RAM toma
mil veces mas en comparación de lo que toma usando la memoria cache y que
toma cien veces mas usando el disco duro en comparación de la memoria cache.
Y que de las tres operaciones la exponencial es la que toma mas tiempo, mientras
que la potencia es la que menos toma.

### Referencias:
J. L. Hennesey, D. A. Patterson (2012)
Computer Architecture: A quantitative approach
Morgan Kaufmann

Barbara Chapman, Gabriele Jost, Ruud vander Pas (2008)
Using OpenMP
The MIT Press

Shameen Akhter, Jason Roberts (2006)
Multi-Core Programming: Increasing erformance through Software Multi-Threading
