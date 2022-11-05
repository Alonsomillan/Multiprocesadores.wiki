### Objetivo:
El objetivo de esta activad es que usando dos diferentes imágenes (<700 pixeles por lado y >2000 pixeles por lado) realizar el efecto de desenfoque y rotación de la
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

### Codigo
```c
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>
#define NUM_THREADS 20

void blurring(char outputImage[], int sizeM);
int main()
{
const double startTime = omp_get_wtime();
  #pragma omp parallel
    {
        #pragma omp sections
        {
        #pragma omp section
            blurring("ra_bn0.bmp", 1);
        #pragma omp section
            blurring("ra_bn1.bmp", 3);
        #pragma omp section
            blurring("ra_bn2.bmp", 5);
        #pragma omp section
            blurring("ra_bn3.bmp", 7);
        #pragma omp section
            blurring("ra_bn4.bmp", 9);
        #pragma omp section
            blurring("ra_bn5.bmp", 11);
        #pragma omp section
            blurring("ra_bn6.bmp", 13);
        #pragma omp section
            blurring("ra_bn7.bmp", 15);
        #pragma omp section
            blurring("ra_bn8.bmp", 17);
        #pragma omp section
            blurring("ra_bn9.bmp", 19); 
        #pragma omp section
            blurring("ra_bn10.bmp", 21);
        #pragma omp section
            blurring("ra_bn11.bmp", 23);
        #pragma omp section
            blurring("ra_bn12.bmp", 25);
        #pragma omp section
            blurring("ra_bn13.bmp", 27);
        #pragma omp section
            blurring("ra_bn14.bmp", 29);
        #pragma omp section
            blurring("ra_bn15.bmp", 31);
        #pragma omp section
            blurring("ra_bn16.bmp", 33);
        #pragma omp section
            blurring("ra_bn17.bmp", 35);
        #pragma omp section
            blurring("ra_bn18.bmp", 37);
        #pragma omp section
            blurring("ra_bn19.bmp", 39);         
        }
    }
  const double endTime = omp_get_wtime();
  
  printf("Tiempo=%f\n", endTime-startTime);
  return 0;
}

void blurring(char outputImageName[], int sizeM){
  FILE *image, *outputImage, *lecturas;
  image = fopen("rab1.bmp","rb");                 //Imagen original a transformar
  outputImage = fopen(outputImageName,"wb");      //Imagen transformada
  long ancho;
  long alto;
  unsigned char r, g, b;    //Pixel
  unsigned char* ptr;

  unsigned char xx[54];
  long cuenta = 0, anchoR = 0, altoR = 0, anchoM = 0, altoM = 0;
  long sum;
  int iR, jR;
  for(int i = 0; i < 54; i++) {
    xx[i] = fgetc(image);
    fputc(xx[i], outputImage);      //Copia cabecera a nueva imagen
  }
  ancho = (long)xx[20]*65536 + (long)xx[19]*256 + (long)xx[18];
  alto = (long)xx[24]*65536 + (long)xx[23]*256 + (long)xx[22];
  //printf("largo img %li\n",alto);
  //printf("ancho img %li\n",ancho);

  ptr = (unsigned char*)malloc(alto*ancho*3* sizeof(unsigned char));
  omp_set_num_threads(NUM_THREADS);
    
  unsigned char foto[alto][ancho], fotoB[alto][ancho];
  unsigned char pixel;
  
    for(int i = 0; i < alto; i++){
      for(int j = 0; j < ancho; j++){
        b = fgetc(image);
        g = fgetc(image);
        r = fgetc(image);

        pixel = 0.21*r + 0.72*g + 0.07*b;
        foto[i][j] = pixel;
        fotoB[i][j] = pixel;
      }
    }

    anchoR = ancho/sizeM;
    altoR = alto/sizeM;
    anchoM = ancho%sizeM;
    altoM = alto%sizeM;

    int inicioX,inicioY,cierreX,cierreY,ladoX,ladoY;
    //casi toda la imagen se representa aquí
    for(int i = 0; i < alto; i++){
      //iR=i*sizeM;
      for(int j = 0; j < ancho; j++){
        //jR=j*sizeM;
        if(i < sizeM){
          inicioX = 0;
          cierreX = i+sizeM;
          ladoX = i+sizeM;
        } else if(i >= alto-sizeM){
          inicioX = i-sizeM;
          cierreX = alto;
          ladoX = alto-i+sizeM;
        }else{
          inicioX = i-sizeM;
          cierreX = i+sizeM;
          ladoX = sizeM*2+1;
        }
    
        if(j < sizeM){
          inicioY = 0;
          cierreY = j+sizeM;
          ladoY = j+sizeM;
        }else if(j >= ancho-sizeM){
          inicioY = j-sizeM;
          cierreY = ancho;
          ladoY = ancho-j+sizeM;
        }else{
          inicioY = j-sizeM;
          cierreY = j+sizeM;
          ladoY = sizeM*2+1;
        }
        sum = 0;
        for(int x = inicioX; x < cierreX; x++){
          for(int y = inicioY; y < cierreY; y++){
            sum += foto[x][y];
          }
        }
        sum = sum/(ladoX*ladoY);
        fotoB[i][j] = sum;
      }
    }
   
  //asignacion a imagen
  cuenta = 0;
  for(int i = 0; i < alto; i++){
    for(int j = 0; j < ancho; j++){
      ptr[cuenta] = fotoB[i][j]; //b
      ptr[cuenta+1] = fotoB[i][j]; //g
      ptr[cuenta+2] = fotoB[i][j]; //r
      cuenta++;
    }
  }       

  //Grises
  
  #pragma omp parallel
  {
    #pragma omp for schedule(dynamic)
    for (int i = 0; i < alto*ancho; ++i) {
      fputc(ptr[i], outputImage);
      fputc(ptr[i+1], outputImage);
      fputc(ptr[i+2], outputImage);
    }
  }
  free(ptr);
  fclose(image);
  fclose(outputImage);
  
}
```


### Resultados:

![image](https://user-images.githubusercontent.com/75091603/200101319-d4c05d04-c17d-49de-a797-2b5e5fe67bb4.png)

Imagen original

https://drive.google.com/drive/folders/1YMa3fu8HwqmVsMYIPeOFW4WhODq40wiJ?usp=share_link

GIF

![image](https://user-images.githubusercontent.com/75091603/200094761-edc3cb0e-d093-4129-80f5-8c5a6ba76969.png)

Imagen original


https://drive.google.com/drive/folders/1YMa3fu8HwqmVsMYIPeOFW4WhODq40wiJ?usp=share_link

GIF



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