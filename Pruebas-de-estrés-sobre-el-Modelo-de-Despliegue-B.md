<ul>
    <li><h3>Visitas por minuto a la página principal de la empresa</h3>
      <div>
        <h4>Tiempo de respuesta vs porcentaje de error</h4>
        <p align="justify">Para medir la cantidad de usuarios concurrentes que la aplicación puede soportar se realizaron pruebas de estrés con la herramienta Jmeter. En este caso especifico se realizaron pruebas con varios valores de hilos que representan la cantidad de usuarios concurrentes accediendo a la página principal de una empresa. Para cada uno de los valores escogidos (10, 20, 50, 80, 100, 120, 125, 130, 133,135,140) se midió el tiempo promedio de respuesta y el porcentaje de error que se daba en la totalidad de las peticiones. El resultado de esta prueba fue el siguiente:</p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20B/BP1.jpg">
        </div>
        <p align="justify">Se realizaron las pruebas de estrés sobre la página principal de la empresa, en donde se crearon 100 solicitudes concurrentes, durante un minuto; para un total de 7411 peticiones que se soportaron exitosamente por el servidor como se evidencia en el siguiente gráfico. El porcentaje de falla para 120 hilos en un minuto (7411 peticiones) es de 0%; por otra parte, para 120 hilos en un minuto (7353 peticiones) fue de 0.2%</p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20B/Comportamiento%20Peticiones_B_1_100.jpeg">
        </div>
        <p>Así mismo, se crearon 120 solicitudes concurrentes, durante un minuto; para un total de 7353 peticiones. Algunos peticiones generaron time out como se evidencia en el siguiente gráfico:</p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20B/Comportamiento%20Peticiones_B_1_120.jpeg">
        </div>
      </div>
        <p>En las siguientes gráficas vemos un comportamiento muy similar en los tiempos de respuesta, la gráfica de la izquierda pertenece a los tiempos de respuesta para las peticiones con 100 hilos y la gráfica de la derecha corresponde a las peticiones con 120 hilos.</p>
        <div align="center">
            <img width=40% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20B/Tiempo%20de%20respuesta%20131.png">
            <img width=40% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20B/Tiempo%20de%20respuesta%20131.png">
        </div>
        <h4>Uso de CPU</h4>
        <p align="justify">A medida en que se realizaban las pruebas con los hilos encontramos que el uso de la CPU aumentaba exponencialmente. A continuación la gráfica que muestra el comportamiento del consumo de la CPU:</p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20B/Uso%20Procesamiento.PNG">
        </div>
    </li>  
    <li><h3>Imágenes procesadas por minuto</h3>      
        <p align="justify">Para medir la cantidad de usuarios realizando la subida de una imagen que la aplicación puede soportar se realizaron pruebas de estrés con la herramienta Jmeter. En este caso especifico se realizaron pruebas con varios valores de hilos que representan la cantidad de usuarios realizando la operacion de carga de la imagen. Para cada uno de los valores escogidos (60, 120, 300, 600, 750, 900, 1000, 1020, 1100) se midió el tiempo promedio de respuesta y el porcentaje de error que se daba en la totalidad de las peticiones. El resultado de esta prueba fue el siguiente:</p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20B/BP2.jpg">
        </div>
<p align="justify">Se realizaron las pruebas de estrés sobre la página principal de la empresa, en donde se crearon 1000 solicitudes concurrentes, durante un minuto; para un total de 1000 peticiones que se soportaron exitosamente por el servidor como se evidencia en el siguiente gráfico. El porcentaje de falla para 1000 hilos en un minuto (1000 peticiones) es de 0%; por otra parte, para 1020 hilos en un minuto (1020 peticiones) fue de 13.02%</p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20B/Test2/1.jpeg">
        </div>
        <p>Así mismo, se crearon 1020 solicitudes concurrentes, durante un minuto; para un total de 1020 peticiones. Algunos peticiones generaron time out como se evidencia en el siguiente gráfico:</p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20B/Test2/2.jpg">
        </div>
        <p>En los gráficos de tiempo de respuesta, vemos un comportamiento más estable para las peticiones de 1000 hilos (gráfico de la izquierda), en cambio para el gráfico de 1020 hilos (gráfico de la derecha) se tiene mayor latencia en la respuesta para las peticiones.</p>
        <div align="center">
            <img width=40% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20B/Test2/3.jpg">
            <img width=40% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20B/Test2/4.jpeg">
        </div>
        <h4>Uso de CPU</h4>
        <p align="justify">En las siguientes gráficas se muestra el comportamiento de la CPU para el worker (imagen izquierda) y el webserver (imagen derecha): </p>
        <div align="center">
            <img width=40% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20B/Test2/5.jpeg">
            <img width=40% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20B/Test2/6.jpeg">
        </div>
    </li>  
</ul>