<ul>
    <li><h3>Visitas por minuto a la página principal de la empresa</h3>
      <div>
        <h4>Tiempo de respuesta vs porcentaje de error</h4>
        <p align="justify">Para medir la cantidad de usuarios concurrentes que la aplicacion puede soportar se realizaron pruebas de estrés con la herramienta Jmeter. En este caso especifico se realizaron pruebas con varios valores de hilos que representan la cantidad de usuarios concurrentes accediendo a la pagina principal de una empresa. Para cada uno de los valores escogidos (10, 20, 50, 80, 100, 120, 125) se midió el tiempo promedio de respuesta y el porcentaje de error que se daba en la totalidad de las peticiones. El resultado de esta prueba fue el siguiente:</p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20A/AP1.jpg">
        </div>
        <p align="justify">Se realizaron las pruebas de estrés sobre la página principal de la empresa, en donde se crearon 120 solicitudes concurrentes, durante un minuto; para un total de 5.464 peticiones que se soportaron exitosamente por el servidor como se evidencia en el siguiente gráfico. El porcentaje de falla para 120 hilos en un minuto (5.464 peticiones) es de 0%; por otra parte, para 125 hilos en un minuto (5.573 peticiones) fue de 1.49%</p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20A/Comportamiento%20Peticiones%20120.PNG">
        </div>
        <p>Así mismo, se crearon 125 solicitudes concurrentes, durante un minuto; para un total de 5.573 peticiones. Algunos peticiones generaron time out como se evidencia en el siguiente gráfico:</p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20A/Comportamiento%20Peticiones.PNG">
        </div>
      </div>
        <p>En los gráficos de tiempo de respuesta, vemos un comportamiento más estable para las peticiones de 120 hilos (gráfico de la izquierda), en cambio para el gráfico de 125 hilos (gráfico de la derecha) se tiene mayor latencia en la respuesta para las peticiones.</p>
        <div align="center">
            <img width=40% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20A/Tiempo%20de%20respuesta%20120.png">
            <img width=40% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20A/Tiempo%20de%20respuesta%20125.png">
        </div>
        <h4>Uso de CPU</h4>
        <p align="justify">A medida en que se realizaban las pruebas con los hilos encontramos que el uso de la CPU aumentaba exponencialmente. A continuación la gráfica que muestra el comportamiento del consumo de la CPU: </p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20A/Uso%20Procesamiento.PNG">
        </div>
    </li>  
    <li><h3>Imágenes procesadas por minuto</h3>  
        <p align="justify">Para medir la cantidad de usuarios realizando la subida de una imagen que la aplicación puede soportar se realizaron pruebas de estrés con la herramienta Jmeter. En este caso especifico se realizaron pruebas con varios valores de hilos que representan la cantidad de usuarios realizando la operacion de carga de la imagen. Para cada uno de los valores escogidos (60, 120, 300, 600, 800, 900, 920, 950, 1000, 1050) se midió el tiempo promedio de respuesta y el porcentaje de error que se daba en la totalidad de las peticiones. El resultado de esta prueba fue el siguiente:</p>  
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20A/AP2.jpg">
        </div>
<p align="justify">Se realizaron las pruebas de estrés sobre la página principal de la empresa, en donde se crearon 1000 solicitudes concurrentes, durante un minuto; para un total de 1000 peticiones que se soportaron exitosamente por el servidor como se evidencia en el siguiente gráfico. El porcentaje de falla para 1000 hilos en un minuto (1000 peticiones) es de 0%; por otra parte, para 1050 hilos en un minuto (1050 peticiones) fue de 13.02%</p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20A/Test2/4.jpeg">
        </div>
        <p>Así mismo, se crearon 1050 solicitudes concurrentes, durante un minuto; para un total de 1050 peticiones. Algunos peticiones generaron time out como se evidencia en el siguiente gráfico:</p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20A/Test2/5.jpeg">
        </div>
<p>En los gráficos de tiempo de respuesta, vemos un comportamiento más estable para las peticiones de 1000 hilos (gráfico de la izquierda), en cambio para el gráfico de 1050 hilos (gráfico de la derecha) se tiene mayor latencia en la respuesta para las peticiones.</p>
        <div align="center">
            <img width=40% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20A/Test2/6.jpeg">
            <img width=40% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20A/Test2/3.jpeg">
        </div>
        <h4>Uso de CPU de la base de datos</h4>
        <p align="justify">A medida en que se realizaban las pruebas con los hilos encontramos que el uso de la CPU de la base de datos aumenta de manera constante. A continuación la gráfica que muestra el comportamiento del consumo de la CPU: </p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20A/Test2/2.jpeg">
        </div>
        <h4>Error por exceso de peticiones</h4>
        <p align="justify">Al realizar demasiadas peticiones concurrentes se muestra el siguiente mensaje de error en el sitio web: </p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%202/Pruebas%20Modelo%20A/Test2/1.jpeg">
        </div>
    </li>  
</ul>