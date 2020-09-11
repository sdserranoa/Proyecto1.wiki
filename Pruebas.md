<h1>Pruebas</h1>

Pruebas de carga en el servidor 

Como pruebas de carga para el servidor se configuró un ambiente de ejecucion normal en el cual se realizaron peticiones HTTP con los metodos GET. Como resultado de esta prueba se obtuvo la siguiente grafica.

<img src="https://github.com/sdserranoa/Proyecto1/blob/master/Get%201000%20dise%C3%B1os.PNG">

Como se puede ver en la imagen se utilizaron 100 hilos de ejecución con una subida de 5 segundos. Como se puede ver en la imagen el servidor respondió positivamtne a la carga asignada y como concecuencia se procedió a aumentar la carga

Como una segunda prueba se utilizaron 1000 hilos de ejecucion con lo que se obtuvo la siguiente grafica

<img src="https://github.com/sdserranoa/Proyecto1/blob/master/100%20dise%C3%B1os%20.PNG">

Como se puede observar en las imagenes el servidor responde de manera positiva a todas las peticiones de la aplicacion Jmeter


<h1>Consideraciones</h1>
Es necesario aumentar la cantidad de cores en el procesador y aumentar el tamaño de la memoria RAM, las pruebas se realizaron sobre una máquina virtual con 4GB de RAM, 712MB de caché y 1 CORE del procesador que trabaja a 2.60GHz. Lo que no permite atender varias solicitudes y provoca que el servicio se degrade.

