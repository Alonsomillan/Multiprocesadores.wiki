# Introducción

Como una de las propuestas más populares actualmente para mejorar el costo/beneficio en los recursos necesarios para desarrollar y ejecutar programas, tenemos a servicio de cloud computing. 

Como parte de este proyecto crearemos una cuenta en Google Cloud y con esto una maquina virtual que tendrá como sistema operativo Linux y dentro de este ambiente ejecutaremos las actividades previamente analizadas para así comparar sus resultados con el de nuestro equipo fisico.


# Desarrollo

## 1. Crear cuenta en Google Cloud

Entramos a la página https://cloud.google.com y damos click en "Comenzar sin costo"

![1](https://user-images.githubusercontent.com/75091603/202873312-3173058d-c510-4e65-9189-0e7099100618.png)


Procedemos al llenado de datos y damos click en "Continuar"

![2](https://user-images.githubusercontent.com/75091603/202873317-d261b4dd-099f-422b-a316-1c294452ea15.png)

Seguimos llenando datos solicitados

![3](https://user-images.githubusercontent.com/75091603/202873319-d9745798-20d2-4789-9981-4fd7352d6005.png)


Damos click en "INICIAR PRUEBA GRATUITA"

![4](https://user-images.githubusercontent.com/75091603/202873324-5ff7b6c1-70c2-4c0f-8aba-454206e974c0.png)


Llenamos una pequeña encuesta y damos click en "LISTO"

![5](https://user-images.githubusercontent.com/75091603/202873326-ebf57ed3-3f1e-464a-b1e3-7ad692176acf.png)

Después de este proceso seremos llevados a esta página

![6](https://user-images.githubusercontent.com/75091603/202873328-7875ca99-21ee-495e-9e1c-1230c22565c2.png)

## 2. Crear instancia de virtual machine

Procederemos a crear una nueva instancia de virtual machine dando click en la barra lateral izquierda, después en "Compute Engine" y de ahí a "Instancias de VM"

![7](https://user-images.githubusercontent.com/75091603/202873331-4b8cce6f-3909-4058-91c3-9b059fef462d.png)

Damos click en "Habilitar"

![8](https://user-images.githubusercontent.com/75091603/202873336-0f77eec6-7505-4de0-aa4a-3b5fcb6af62d.png)

Damos click en cualquiera de los dos botones de "CREAR INSTANCIA"

![9](https://user-images.githubusercontent.com/75091603/202873337-859f4348-0735-4dce-9329-b6f3030c9697.png)

Le asignamos un nombre a la virtual machine y configuramos

![10](https://user-images.githubusercontent.com/75091603/202873339-1ab215b9-cf79-4dda-a56a-f2c45a520d65.png)


Damos click en "CAMBIAR" donde configuraremos Ubuntu como sistema operativo

![11](https://user-images.githubusercontent.com/75091603/202873344-cda33e2f-c5c0-4a90-99b8-a30ff7f5f333.png)
![12](https://user-images.githubusercontent.com/75091603/202873346-24e41243-0fef-4483-a79b-ce69fa1bcd2b.png)

Para finalizar damos click en "CREAR"

![13](https://user-images.githubusercontent.com/75091603/202873360-43c1dd65-8f0c-4b9b-a32b-5f6442c976ca.png)

## Tutorial virtual machine

Dentro de la recién creada virtual machine, podremos abrir la terminal dando click en en el triangulo de SSH y "Abrir en otra ventana del navegador"

![14](https://user-images.githubusercontent.com/75091603/202873362-120b8cf8-51a3-4360-afef-5c9a913979a7.png)

Procederemos a ejecutar los siguientes comandos:
`sudo apt-get update` para actualizar

![15](https://user-images.githubusercontent.com/75091603/202873363-95cbc3d7-f0e7-4b81-92c4-8529e866dc5b.png)

`sudo apt-get install nano` como editor de programas dentro de la vm
`sudo apt-get install gcc` para ejecutar programas en c

![16](https://user-images.githubusercontent.com/75091603/202873366-4950ce56-1d8f-4fc7-99c7-13a17b2aa0b3.png)

Después de las instalaciones subimos nuestro primer archivo dando click en "SUBIR ARCHIVO"

![17](https://user-images.githubusercontent.com/75091603/202873370-35d673cf-da51-4885-98af-04bcec984c50.png)

![18](https://user-images.githubusercontent.com/75091603/202873371-6447166b-c287-49e7-9cb2-0dc9a61ab335.png)

Para compilar el archivo usamos `gcc -fopenmp 1_3.c` en este caso "1_3.c es el nombre de nuestro archivo y para ejecutarlo `/.a.out`

![19](https://user-images.githubusercontent.com/75091603/202873373-009225c9-8e1b-4292-af87-6fedbc583b59.png)

Para modificar el archivo usamos `nano 1_3.c` , ya realizados los cambios necesarios tecleamos `Ctrl + X` y luego `Y` para confirmar los cambios y después `Enter` para guardar 

![20](https://user-images.githubusercontent.com/75091603/202873375-4b944dcd-f73e-4335-8e22-70d74fffe277.png)


# Resultados

En esta sección, se hace una comparativa de los resultados de la ejecución de los códigos en mi computadora vs la VM. Como apoyo, se realizo una comparativa de de las especificaciones de cada máquina. 

| Características  | Virtual Machine  | PC               |
|------------------|------------------|------------------|
|Sistema Operativo |Linux: Ubuntu 18.04 LTS| Linux: Ubuntu 22.04 LTS| 
| Procesador       |Intel(R) Xeon(R) CPU @ 2.20GHz| Intel(R) Core(TM) i7-7500U CPU @ 2.70GHz|
| Núcleos          | 2                |  2               |
| Memorias RAM     | 4.00 Gb          |  20.00 Gb        |
| Almacenamiento   | 10 Gb            |  750 Gb          |

## Actividad 1.3

En esta actividad se ejecutó el código en ambas máquinas con 3, 6, 9, 12, 15 y 18 threads, para cada uno de estos casos se ejecuto 15 veces el código para poder realizar una gráfica en la que se mostrara la comparación de la forma en que cada uno de los threads solicitados atiende al llamado.

3 threads:

![3](https://user-images.githubusercontent.com/75091603/203122872-eb4e3200-b4fc-46c4-8e7b-8486cb84f741.png)

6 threads:

![6](https://user-images.githubusercontent.com/75091603/203122882-902fdc18-b774-4794-9e6d-15bbb0db29a6.png)

9 threads:

![9](https://user-images.githubusercontent.com/75091603/203122894-8da92630-73ef-47ce-a6f4-ea845df6736d.png)

12 threads:

![12](https://user-images.githubusercontent.com/75091603/203122912-272f1521-0d1e-4966-8458-4a6debe8c9f2.png)

15 threads:

![15](https://user-images.githubusercontent.com/75091603/203122920-acc06f96-070e-42d6-a8d8-cfb2af29b8a6.png)

18 threads:

![18](https://user-images.githubusercontent.com/75091603/203122934-b8954b4d-8251-4137-a252-a10e048d0790.png)

Como podemos observar en ambos casos la mayoría de las ocasiones es uno de los primero 3 threads el ser el primer llamado, sin embargo en la PC si se llegan a ver otros threads de vez en cuando, en la virtual machine el thread 1 tuvo un gran protagonismo llevándose mas del 90% de los experimentos. No sabría decir a que se debe esto pues ambos corren Linux como para culpar al sistema operativo por dicha diferencia.


## Actividad 1.4

Usando un programa que calcula el área bajo la curva, se determinara el número de threads óptimo para el cálculo de la solución con el mayor número de puntos que permita la arquitectura del procesador. Para representar la respuesta se mostrara una tabla y una gráfica que permita visualizar como se llego al resultado y la selección del thread en cada prueba. Para hacer uso de los threads utilizamos la librería OpenMp con su función `#pragma omp parallel` para realizar la paralelización de los threads.  

![1](https://user-images.githubusercontent.com/75091603/203113673-e30724dd-80d0-447c-bf33-3bdf83d81bd8.png)

El número de pasos que se utilizo fue 1,000,000,000 , dándonos un primer tiempo de 16.22 en VM y 4.12 en PC con un thread, de ahí fuimos aumentado hasta 160 y se obtuvieron los resultados expuestos a continuación.

| Threads | Tiempo(sec) VM | Tiempo(sec) PC |
|---------|----------------|----------------|
| 1 |  16.22  | 4.12 |
| 5 | 12.46   | 10.93 |
| 10 |  9.29  | 14.84 |
| 20 |  8.73  | 4.88 |
| 30 |  8.85  | 4.53 |
| 40 |  8.97  | 2.74 |
| 50 |  8.27  | 2.00 |
| 60 |  8.57  | 2.11 |
| 70 | 8.26   | 2.63 |
| 80 |  8.59  | 2.32 |
| 90 |  8.45  | 2.06 |
| 100|  8.34  | 2.65 |
| 120|   8.40  | 2.35 |
| 140|  8.37   | 2.03 |
| 160|  8.28   | 2.38 |


![2](https://user-images.githubusercontent.com/75091603/203113733-00cde1eb-406b-4c9b-8b9f-069b18600d80.png)

En total se realizaron 15 pruebas en cada uno de los equipos y como podemos ver los resultados son similares puesto que en ambos el tiempo se estabiliza a partir de alrededor de los 40 y aunque a la virtual machine le toma 4 veces el tiempo que la PC podemos decir que para ambos casos el número de threads optimo a utilizar seria al rededor de los 45 puesto que utilizar menos tomaría más tiempo pero utilizar mas nos da el mismo tiempo pero desperdiciaremos recursos.


## Actividad 1.5

En esta actividad veremos la comparación de tiempos al hacer paralelismo con los threads en las diferentes memorias de los equipos, siendo estas: RAM, cache y Disco duro, viendo cual es el tiempo de ejecución en cada una de ellas, así como también el tiempo de ejecución de diferentes operaciones matemáticas.

Establecemos un número común de threads y pasos.

| | VM | PC |
|-----|-----|----|
|Threads| 6 | 6 |
|# Pasos| 1000000| 1000000|

1. La velocidad de lecto-escritura de la memoria caché es de:

| | VM | PC |
|------|------|------|
|Tiempo(seg) Caché| 8.2562 | 0.0695|

2. La velocidad de lecto-escritura de la memoria RAM es de:

| | VM | PC |
|------|------|------|
|Tiempo(seg) RAM| 113.2314 | 66.4527 |

3. La velocidad de lecto-escritura del Disco Duro es de:

| | VM | PC |
|------|------|------|
|Tiempo(seg)| 1.2676 | 6.3293 |

4. La operación matemática mas lenta ejecutándose en la memoria Caché.

|Función matemática| VM | PC |
|-------------|------|------|
|Potencia| 9.23 | 2.56|
|Exponencial| 8.74| 2.03| 
|Seno| 9.12 | 2.14|
|Coseno| 9.73| 2.42|
|Raíz cuadrada| 8.63|  2.03|

Como podemos observar los tiempos de ejecución son mejores en la PC, esto se debe a que mi computadora tiene mejores prestaciones que la virtual machine, a excepción de disco duro, pues el sistema operativo linux de mi computadora lo tengo instalado en un disco duro muy viejo y lento de mi computadora, en este aspecto la virtual machine tuvo mejor desempeño. En las operaciones matemáticas observamos en la tabla de resultados que el mejor tiempo se encontró en la raíz cuadrada.

## Actividad 2.1

En la siguiente actividad se procesaran dos imágenes en formato .bmp para cambiarlas a escala de grises y después rotarlas en diferentes orientaciones utilizado la libreria OpenMP y sus funciones `#pragma omp parallel` y `#pragma omp sections` para la paralelizacion de las tareas a ejecutar.

Como resultado obtuvimos exactamente las mismas imágenes de salida en la virtual machine y en la PC, para agregar un parámetro de comparación se incluyo el tiempo de ejecución que tomo para rotar cada imagen.

| Acción | Tamaño | VM | PC |
|--------|----------|------|------|
|Blanco y negro |700*700 |.1031| .0152|
|B y N invertida horizontal| 700*700| .6541| .0364|
|B y N invertida vertical|700*700|.6325|.0356|
|B y N invertida vertical y horizontal|700*700|.6845|.03752|
|Blanco y negro |3840*2160|.2847| .03342|
|B y N invertida horizontal| 3840*2160| .8316| .1596|
|B y N invertida vertical|3840*2160|.8476|.1482|
|B y N invertida vertical y horizontal|3840*2160|.9613|.1834|

Como podemos observar en en la tabla anterior, se obtuvieron mejores tiempos en la PC, esto debido a su mayor capacidad de prestaciones en sus especificaciones, también podemos observar que el tiempo aumento considerablemente en la imagen de mayor tamaño.

## Actividad 2.2

Para esta ultima actividad se tomo la imagen original de la actividad anterior y esta vez se le aplico un blurring mediante paralelismo de threads con la librería OpenMP, se realizara una tabla en la que se toman los tiempos para poder hacer una comparación de la PC vs la virtual machine.

| Tamaño de matrices| Tamaño de imagen| VM | PC |
|--------|----------|------|------|
| 1 - 39 | 700*700  | 53.2237| 36.1863|
| 1 - 39 | 3840*2160| 170.6155| 123.3411| 

De igual manera el tiempo de ejecución para la imagen de mayor tamaño fue mayor en ambos dispositivos y al igual que en la actividad anterior el tiempo de ejecución fue ligeramente menor en la PC.

En la siguiente imagen podemos ver como se crearon todos los archivos de imágenes por cada matriz de blurreo.

![1](https://user-images.githubusercontent.com/75091603/203227189-eee58f8e-3d75-4bac-b6ba-91a8a14f19e1.png)

# Conclusión

Para concluir podemos decir que el procesamiento en la nube es de gran ayuda pues este ayuda a las pequeñas y grandes empresas a ahorrar mucho dinero y tiempo en equipos físicos pues con la nube solo contratas el equipo y las prestaciones que necesitas en el momento y si necesitas mas contratar mas o menos en caso de lo contrario, así como también no tener que preocuparse por el espacio y mantenimiento que este tipo de equipos necesitan. Y que gracias al crecimiento que han tenido, actualmente somos capaces de realizar programas que se ejecuten en paralelo desde la nube, sacando así un aun mayor provecho de estos recursos. 


