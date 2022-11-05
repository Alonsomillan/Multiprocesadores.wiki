### Introducción y Objetivo:
El objetivo de esta actividad es el desarrollar un programa en c que a través de
threads y usando malloc para mejorar el tiempo de ejecución, permita cambiar una
imagen a color en escala de grises además de a) invertir con respecto a la
horizontal y b) vertical de una imagen .bmp normal (700x700) y una gran formato
(más de 2000 pixeles en ancho o alto).

### Desarrollo:
Para el desarrollo de esta actividad lo primero que se hizo fue conseguir dos
imágenes que cumplieran con los requisitos de tamaño, siendo la primera de
700*700 y la segunda de 3840 * 2160, ya teniendo estas imágenes nos
encontramos en que están en formato .jpg, por lo que se procedió a convertilas en
formato .bmp con ayuda de una herramienta Online.
Ya con las imágenes en este formato lo siguiente fue ponerlos como entrada en el
programa en el con ayuda de malloc para mejor manejo de información y los
threads en diferentes formatos tales como shedule se logro convertir la imagen a
blanco y negro sin perdida de información, después de esto se procedió con el
algoritmo en el que se iba guardando una copia de la posición original de los
pixeles para crear una copia de estos en el que se encontraran en diferentes
ordenes tales como frotarla en su horizontal, su vertical o ambas.

### Codigo
```c
#include <stdio.h>
#include <stdlib.h>
#include <omp.h>

#define NUM_THREADS 20

void mirror();
void invert();

int main()
{
    invert();
    return 0;
}

void mirror(){

    omp_set_num_threads(NUM_THREADS);
    FILE *image, *outputImage, *lecturas;
    image = fopen("ra1.bmp","rb");         
    outputImage = fopen("ram1.bmp","wb");  \
 
    long ancho;
    long alto;

    unsigned char r, g, b;               //Pixel

    unsigned char xx[54]; 

      for(int i=0; i<54; i++){
        xx[i] = fgetc(image);
        fputc(xx[i], outputImage);
      }
      

    ancho = (long)xx[20]*65536+(long)xx[19]*256+(long)xx[18];
    alto  = (long)xx[24]*65536+(long)xx[23]*256+(long)xx[22];
    long n = ancho*alto;

    unsigned char* arr_in = (unsigned char*)malloc(n*3*sizeof(unsigned char));

   
      for(int i=0; i<n; i++){

       b = fgetc(image);
       g = fgetc(image);
       r = fgetc(image);

       unsigned char pixel = 0.21*r+0.72*g+0.07*b;

       arr_in[i]=pixel;

    }

    #pragma omp parallel
    {
    int k;

    #pragma omp for schedule(dynamic)
    for (int i=1;i<=(alto);i++){
        for (int j=0;j<(ancho);j++){        
        k = (ancho * i) - j;
        putc(arr_in[k],outputImage);
        putc(arr_in[k],outputImage);
        putc(arr_in[k],outputImage);              
    }
    }
    }

    fclose(image);
    fclose(outputImage);
}

void invert(){

    omp_set_num_threads(NUM_THREADS);
    FILE *image, *outputImage, *lecturas;
    image = fopen("ra1.bmp","rb");         
    outputImage = fopen("rai1.bmp","wb");  \
 
    long ancho;
    long alto;

    unsigned char r, g, b;               //Pixel

    unsigned char xx[54]; 

      for(int i=0; i<54; i++){
        xx[i] = fgetc(image);
        fputc(xx[i], outputImage);
      }
      

    ancho = (long)xx[20]*65536+(long)xx[19]*256+(long)xx[18];
    alto  = (long)xx[24]*65536+(long)xx[23]*256+(long)xx[22];
    long n = ancho*alto;

    unsigned char* arr_in = (unsigned char*)malloc(n*3*sizeof(unsigned char));

   
      for(int i=0; i<n; i++){

       b = fgetc(image);
       g = fgetc(image);
       r = fgetc(image);

       unsigned char pixel = 0.21*r+0.72*g+0.07*b;

       arr_in[n-i]=pixel;

    }

    #pragma omp parallel
    {
    int k;

    #pragma omp for schedule(dynamic)
    for (int i=1;i<=(alto);i++){
        for (int j=0;j<(ancho);j++){        
        k = (ancho * i) - j;
        putc(arr_in[k],outputImage);
        putc(arr_in[k],outputImage);
        putc(arr_in[k],outputImage);              
    }
    }
    }

    fclose(image);
    fclose(outputImage);
}
```

### Resultados:

![image](https://user-images.githubusercontent.com/75091603/200094451-11cdf64a-5faf-4d6c-bc72-faa73145b03a.png)

Imagen original


![image](https://user-images.githubusercontent.com/75091603/200094502-e32b0388-3e31-4fda-9c3d-2ba45439c237.png)

Imagen 700*700 en blanco y negro


![image](https://user-images.githubusercontent.com/75091603/200094508-73252821-0b1d-4b9d-a732-5969aa195769.png)

Imagen 700*700 en blanco y negro invertida respecto a la horizontal


![image](https://user-images.githubusercontent.com/75091603/200094519-dcdfd048-8d87-415d-99af-bd1da5beb5c3.png)

Imagen 700*700 en blanco y negro invertida respecto a la vertical


![image](https://user-images.githubusercontent.com/75091603/200094527-707de9d0-9db2-4bb5-a060-7af8888f26c7.png)

Imagen 700*700 en blanco y negro invertida respecto a la vertical y horizontal


![image](https://user-images.githubusercontent.com/75091603/200094761-edc3cb0e-d093-4129-80f5-8c5a6ba76969.png)

Imagen original


![image](https://user-images.githubusercontent.com/75091603/200094581-52bcfdd3-09a1-4977-b994-8c477e28ac8c.png)

Imagen 3840*2160 en blanco y negro


![image](https://user-images.githubusercontent.com/75091603/200094591-793520f3-ec35-484e-828d-fc4bc4d0b204.png)

Imagen 3840*2160 en blanco y negro invertida respecto a la horizontal


![image](https://user-images.githubusercontent.com/75091603/200094600-afcb30ca-e06d-4be9-b70c-269148e4986b.png)

Imagen 3840*2160 en blanco y negro invertida respecto a la vertical


![image](https://user-images.githubusercontent.com/75091603/200094606-7b1b6554-75bd-41f2-8e7b-16f402505181.png)

Imagen 3840*2160 en blanco y negro invertida respecto a la horizontal y vertical


### Conclusión:
En conclusión podemos decir que garcías a los threads podemos procesar
imágenes con mucha mayor velocidad, aunque nos enfrentamos a la perdida de
información dependiendo de como llamemos a los threads ya que estos se llaman
aleatoriamente, pero pedidos en orden nos podemos evitar este problema aunque
se vuelva ligeramente mas lento, las ventajas que nos da usar los threads en
comparación de no usarlos tal vez no lo podamos notar en imágenes pequeñas
como la primera pero sin duda a medida en el que el contenido se vuelve mas
pesado, las ventajas de usar threads también se vuelven mas notorias.

### Referencias:
J. L. Hennesey, D. A. Patterson (2012)
Computer Architecture: A quantitative approach
Morgan Kaufmann

Barbara Chapman, Gabriele Jost, Ruud vander Pas (2008)
Using OpenMP
The MIT Press

Shameen Akhter, Jason Roberts (2006)
Multi-Core Programming: Increasing erformance through Software Multi-Threading