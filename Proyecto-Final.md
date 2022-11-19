# Introducción

Como una de las propuestas más populares actualmente para mejorar el costo/beneficio en los recursos necesarios para desarrollar y ejecutar programas, tenemos a servicio de cloud computing. 

Como parte de este proyecto crearemos una cuenta en Google Cloud y con esto una maquina virtual que tendrá como sistema operativo Linux y dentro de este ambiente ejecutaremos las actividades previamente analizadas para así comparar sus resultados con el de nuestro equipo fisico.


# Desarrollo

## 1. Crear cuenta en Google Cloud

Entramos a la página https://cloud.google.com y damos click en "Comenzar sin costo"

-1

Procedemos al llenado de datos y damos click en "Continuar"

-2

Seguimos llenando datos solicitados

-3

Damos click en "INICIAR PRUEBA GRATUITA"

-4

Llenamos una pequeña encuesta y damos click en "LISTO"

-5

Después de este proceso seremos llevados a esta página

-6

## 2. Crear instancia de virtual machine

Procederemos a crear una nueva instancia de virtual machine dando click en la barra lateral izquierda, después en "Compute Engine" y de ahí a "Instancias de VM"

-7

Damos click en "Habilitar"

-8

Damos click en cualquiera de los dos botones de "CREAR INSTANCIA"

-9

Le asignamos un nombre a la virtual machine y configuramos

-10

Damos click en "CAMBIAR" donde configuraremos Ubuntu como sistema operativo

-11 y 12

Para finalizar damos click en "CREAR"

-13

## Tutorial virtual machine

Dentro de la recién creada virtual machine, podremos abrir la terminal dando click en en el triangulo de SSH y "Abrir en otra ventana del navegador"

-14

Procederemos a ejecutar los siguientes comandos:
`sudo apt-get update` para actualizar

-15

`sudo apt-get install nano` como editor de programas dentro de la vm
`sudo apt-get install gcc` para ejecutar programas en c

-16 

Después de las instalaciones subimos nuestro primer archivo dando click en "SUBIR ARCHIVO"

-17 y 18

Para compilar el archivo usamos `gcc -fopenmp 1_3.c` en este caso "1_3.c es el nombre de nuestro archivo y para ejecutarlo `/.a.out`

-19

Para modificar el archivo usamos `nano 1_3.c` , ya realizados los cambios necesarios tecleamos `Ctrl + X` y luego `Y` para confirmar los cambios y después `Enter` para guardar 

-20


# Resultados