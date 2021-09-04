# Actividad 1.6

Se desarrollaron 2 programas que resuelvan las siguientes ecuaciones diferenciales de forma numérica usando el método de Runge-Kutta de orden 4:

![](https://github.com/Adrianalb/Actividad-1.6/blob/main/ecuaciones.JPG)

en el intervalo [0,π] (con 50, mil puntos en el intervalo de evaluación). Para todas las ecuaciones la condición inicial es y(0)=π/4. 

Uno de los programas desarrollados lo hace de forma secuencial y el otro en forma paralela usando task level parallelism (TLP). 

## Secuencial
![](https://github.com/Adrianalb/Actividad-1.6/blob/main/Ejecucion%20Secuencial.JPG)


## Paralela
![](https://github.com/Adrianalb/Actividad-1.6/blob/main/Ejecucion%20Paralela.JPG)

Todo esto tomando en cuenta que la PC utilizada para la resolución de las ecuaciones cuenta con 16GB de RAM, corre Windows 10 con un procesador Intel Core i7 de séptima generación de 4 núcleos.


