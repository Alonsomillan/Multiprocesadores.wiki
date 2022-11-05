### Objetivo:
El objetivo de esta activad es que usando dos diferentes imágenes (<700 pixeles
por lado y >2000 pixeles por lado) realizar el efecto de desenfoque y rotación de la
imagen, estas tareas se deben de ejecutar de manera paralela y compara el
tiempo de ejecución con respecto a la misma tarea realizada pero sin el uso de
threads. Como resultado de su proceso, se deben generar 2 archivos .gif (usando
algún servicio en la red), con los archivos generados. Al menos 20 imágenes
dentro de cada .gif.

### Desarrollo:
Para el desarrollo de esta actividad lo primero que se hizo fue conseguir dos
imágenes que cumplieran con los requisitos de tamaño, siendo la primera de
700*700 y la segunda de 3840*2160, ya teniendo estas imágenes nos
encontramos en que están en formato .jpg, por lo que se procedió a convertilas en
formato .bmp con ayuda de una herramienta Online.
Ya con las imágenes en este formato lo siguiente fue ponerlos como entrada en el
programa en el con ayuda de malloc para mejor manejo de información y los
threads en diferentes formatos tales como shedule y sections se logro convertir la
imagen a blanco y negro sin perdida de información, después de esto se procedió
con el algoritmo en el que se iba guardando una copia de la posición original de
los pixeles para crear una copia de estos en el que se encontraran rotada, con
esto procedimos a aplicar el algoritmo de blurring a la imagen, 19 veces, este
consiste en multiplicar el valor del pixel por el promedio de sus pixeles vecinos.
Esto nos dio como resultado 20 imágenes, contando la original, cada una de estas
imágenes se ve mas borrosa que la anterior y con el uso de una herramienta
online se realizo un gif con estas imágenes, repitiendo el mismo proceso para
ambas imágenes.
Después con las mismas imágenes originales se procedió a pasarlas por
prácticamente el mismo código, unicamente quitando la parte en el que la tarea seejecuta de forma paralela, para así poder comparar los tiempos de ejecución entre
el código con threads y el código sin threads.

### Resultados:





### Conclusión:
En conclusión podemos ver que es mas rápido usar los threads ya que sin ellos
toma casi el doble del tiempo y que mi computadora no tuvo el potencial para
poder hacer la segunda imagen.

### Referencias:
J. L. Hennesey, D. A. Patterson (2012)
Computer Architecture: A quantitative approach
Morgan Kaufmann

Barbara Chapman, Gabriele Jost, Ruud vander Pas (2008)
Using OpenMP
The MIT Press

Shameen Akhter, Jason Roberts (2006)
Multi-Core Programming: Increasing erformance through Software Multi-Threading