### Introducción y Objetivo:
En esta actividad se ejecutó un código con diferentes números de threads y se
graficaron los resultados.

### Desarrollo:
Para la elaboración de esta actividad se ejecutó el código proporcionado por el
profesor (Procesadores múltiples en acción) con 3, 6, 9, 12, 15 y 18 threads, para
cada uno de estos casos se ejecuto 15 veces el código para poder realizar una
grafica en la que se mostrara la forma en que cada uno de los threads solicitados
atiende al llamado.

### Codigo
```c
#include <stdio.h>
#include <omp.h>
#define NUM_THREADS 3 //Se prueba con 3, 6, 9, 12, 15 y 18 threads.

int main()
{
        omp_set_num_threads(NUM_THREADS);
#pragma omp parallel
    {
        int ID = omp_get_thread_num();
        printf("\nProcesadores(%d) ", ID);
        printf("Multiples(%d) ", ID);
        printf("en accion(%d) ", ID);
    }
}
```
### Resultados:
En las siguientes graficas se muestran el número de veces en las que se repitió
como primer thread disponible uno de estos en los diferentes casos.
En el eje X se muestra el numero del thread que atendió al llamado y en el eje Y el
numero de veces que se repitió.

![image](https://user-images.githubusercontent.com/75091603/200093180-b75b3246-9073-44c9-b732-64586f59211a.png)

![image](https://user-images.githubusercontent.com/75091603/200093190-4a707abb-36ab-4aa4-a487-7939bb971703.png)

![image](https://user-images.githubusercontent.com/75091603/200093198-96a4a7c7-4a34-4950-93e8-7ad661c9aa86.png)

![image](https://user-images.githubusercontent.com/75091603/200093207-975937bc-4308-45b6-ba4e-6dfa725766f5.png)

![image](https://user-images.githubusercontent.com/75091603/200093213-7508742b-8db0-4756-ada9-71bd9bcd32e4.png)

![image](https://user-images.githubusercontent.com/75091603/200093220-1f52b166-efea-48d3-ae42-8973cee49322.png)


### Conclusión:
En conclusión, podemos observar que en la gran mayoría de los casos el número
que más se repitió fue el del thread 1 y que, aunque el número de threads
disponibles aumentaba en cada caso los primeros threads casi siempre eran de
los primeros 4.

### Referencias:
J. L. Hennesey, D. A. Patterson (2012)
Computer Architecture: A quantitative approach
Morgan Kaufmann

Barbara Chapman, Gabriele Jost, Ruud vander Pas (2008)
Using OpenMP
The MIT Press

Shameen Akhter, Jason Roberts (2006)
Multi-Core Programming: Increasing erformance through Software Multi-Threading