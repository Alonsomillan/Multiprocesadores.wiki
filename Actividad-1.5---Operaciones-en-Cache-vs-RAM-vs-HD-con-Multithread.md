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

Codigo para obtener el tiempo de lecto/escrituta de la memoria cache
```c
#include <stdio.h>
#include <omp.h>

static long num_pasos =  1000000000; // Definimos el número de pasos
double paso;

#define NUM_THREADS 200 // Definimos el número de threads

void main(){
	int i, nthreads;
	double pi, sum[NUM_THREADS], t1, t2, tiempo; // Definimos constantes
	paso = 1.0/num_pasos; // Definimos el paso que se va a evaluar
	omp_set_num_threads(NUM_THREADS);
	const double startTime = omp_get_wtime();
	t1 = omp_get_wtime();
	#pragma omp parallel
	{
	int i, id, nthrds; 
	double x;
		id = omp_get_thread_num(); // Se captura la etiqueta del hilo que entra
		nthrds = omp_get_num_threads();
		if (id==0) nthreads = nthrds;
		for (i = id, sum[id]=0.0; i<num_pasos; i=i+nthrds){
				x =  (i+0.5)*paso; // Definimos el punto que se evalua
				sum [id]+=4.0/(1.0+x*x);
		}
	}

	for (i=0, pi=0.0; i<nthreads; i++){
			pi+=sum[i]*paso;
	}

	t2=omp_get_wtime();
	const double endTime = omp_get_wtime();
	tiempo = t2-t1; // Calculamos e imprimimos los resultados y tiempo
	printf("pi=(%lf)\n",pi);
	printf("tomo (%lf) segundos\n",(endTime-startTime));
}
```
Codigo para obtener el tiempo de lecto/escrituta de la memoria RAM
```c
//lecto escritura en RAM
#include <stdio.h>
#include <omp.h>
#include <math.h>
#define NUM_THREADS 6
int N = 10000000;

double h,t[0],w[0],ab;
FILE *fptr;
void iteracion(int N,FILE *x);

double w0=0.5,a=0,b=2;
int i;
int main()
{ omp_set_num_threads(NUM_THREADS);
const double startTime = omp_get_wtime();      
fptr=fopen("EulerRAM.txt","w");
printf("Numero de pasos:%d \n", N);
fprintf(fptr, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
    //empezamos pragma aqui
    //fprintf(fptr, "%f\t %f\n", a, w);
    #pragma omp parallel
{
        #pragma omp sections
    {
        #pragma omp section 
            (void)iteracion(10000000,fptr);
    }
}       
//terminamos prgrama aqui

    for(i=0;i<N;i++){
        fprintf(fptr, "%f\t %f\n", t[i], w[i]);
    }
    const double endTime = omp_get_wtime();
    printf("tomo (%lf) segundos\n",(endTime-startTime));
    fclose(fptr);
    return (0);
}

void iteracion(int N, FILE *x)
{   
    //double h,t[N],w[N],ab;
    h=(b-a)/N;
    w[0] = w0;
    t[0] = a;
    for(i=0;i<N;i++){
        t[i]=a+(h*i);
        w[i]=w[i-1]+h*(1+t[i-1]*t[i-1]-w[i-1]); //para elinciso 3 agregamos funcoines aqui
    }
}    

```

Codigo para obtener el tiempo de lecto/escrituta de memoria del HD
```c
//lecto escritura en el disco duro
#include <stdio.h>
#include <omp.h>
#include <math.h>
#define NUM_THREADS 6
//esto es task
   FILE *fptr;
   FILE *fptr1;
   FILE *fptr2;
   FILE *fptr3;
   FILE *fptr4;
   FILE *fptr5;
void iteracion(int N,FILE *x);

int main()
{  omp_set_num_threads(NUM_THREADS);

   fptr=fopen("Euler_n_0.txt","w");
   fptr1=fopen("Euler_n_1.txt","w");
   fptr2=fopen("Euler_n_2.txt","w");
   fptr3=fopen("Euler_n_3.txt","w");
   fptr4=fopen("Euler_n_4.txt","w");
   fptr5=fopen("Euler_n_5.txt","w");

const double startTime = omp_get_wtime();

   #pragma omp parallel
{
     #pragma omp sections
    {
       #pragma omp section
         (void)iteracion(20,fptr);//20//2000900//80
       #pragma omp section
         (void)iteracion(200,fptr1);//200//2000400//85
       #pragma omp section
         (void)iteracion(2000,fptr2);//2000//2000700//82
       #pragma omp section
         (void)iteracion(20000,fptr3);//20000//2000800//83
       #pragma omp section
         (void)iteracion(200000,fptr4);//200000//2000500//84
       #pragma omp section
         (void)iteracion(2000000,fptr5);//2000000//2000100//86
   }
}

const double endTime = omp_get_wtime();
	printf("tomo (%lf) segundos\n",(endTime-startTime));

   fclose(fptr);
   fclose(fptr1);
   fclose(fptr2);
   fclose(fptr3);
   fclose(fptr4);
   fclose(fptr5);
   return (0);}
void iteracion(int N, FILE *x)
{
	printf("Numero de pasos:%d Atendido por thread:%d\n", N,omp_get_thread_num());
	fprintf(x, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
      double h,t,w,ab;
      double w0=0.5,a=0,b=2;
      int i;
      w=w0;
      fprintf(x, "%f\t %f\n", a, w);
      for(i=0;i<N;i++){
          h=(b-a)/N;
          t=a+(h*i);
          ab=t*t;
          w=w+h*(1+(t-w,2));
          fprintf(x, "%f\t %f \t numero de thread:%d\n", t+h, w,omp_get_thread_num());
         } }
```


Codigo para obtener el tiempo de lecto/escrituta de memoria del 
```c
#include <stdio.h>
#include <omp.h>
#include <math.h>
#define NUM_THREADS 6

   FILE *fptr;
   FILE *fptr1;
   FILE *fptr2;
   FILE *fptr3;
   FILE *fptr4;
   FILE *fptr5;
void iteracion(int N,FILE *x);

int main()
{  omp_set_num_threads(NUM_THREADS);

   fptr=fopen("Euler_n_0.txt","w");
   fptr1=fopen("Euler_n_1.txt","w");
   fptr2=fopen("Euler_n_2.txt","w");
   fptr3=fopen("Euler_n_3.txt","w");
   fptr4=fopen("Euler_n_4.txt","w");
   fptr5=fopen("Euler_n_5.txt","w");

   #pragma omp parallel
{
     #pragma omp sections
    {
       #pragma omp section
         (void)iteracion(80,fptr);//20//2000900
       #pragma omp section
         (void)iteracion(85,fptr1);//200//2000400
       #pragma omp section
         (void)iteracion(82,fptr2);//2000//2000700
       #pragma omp section
         (void)iteracion(83,fptr3);//20000//2000800
       #pragma omp section
         (void)iteracion(84,fptr4);//200000//2000500
       #pragma omp section
         (void)iteracion(86,fptr5);//2000000//2000100
   }
}
   fclose(fptr);
   fclose(fptr1);
   fclose(fptr2);
   fclose(fptr3);
   fclose(fptr4);
   fclose(fptr5);
   return (0);}
void iteracion(int N, FILE *x)
{
	printf("Numero de pasos:%d Atendido por thread:%d\n", N,omp_get_thread_num());
	fprintf(x, "Datos que encuentra el metodo de Euler(variable ind.\t variable dep.\t numero de thread)\n");
      double h,t,w,ab;
      double w0=0.5,a=0,b=2;
      int i;
      w=w0;
      fprintf(x, "%f\t %f\n", a, w);
      for(i=0;i<N;i++){
          h=(b-a)/N;
          t=a+(h*i);
          ab=t*t;
          w=w+h*(1+pow(t-w,2));
          fprintf(x, "%f\t %f \t numero de thread:%d\n", t+h, w,omp_get_thread_num());
         } }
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
