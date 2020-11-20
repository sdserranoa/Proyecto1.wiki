<ul>
    <li><h3>Visitas por minuto a la página principal de la empresa</h3>
      <div>
        <h4>Tiempo de respuesta vs porcentaje de error</h4>
        <p align="justify">Para medir la cantidad de usuarios concurrentes que la aplicación puede soportar se realizaron pruebas de estrés con la herramienta Jmeter. En este caso específico se realizaron pruebas con varios valores de hilos que representan la cantidad de usuarios concurrentes accediendo a la página principal de una empresa. Para cada uno de los valores escogidos (200, 400, 500, 600 y 900) se midió el tiempo promedio de respuesta y el porcentaje de error que se daba en la totalidad de las peticiones. El resultado de esta prueba fue el siguiente:</p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%204/Test%201/Time%20response.png">
        </div>
        <p align="justify">En la siguiente gráfica se evidencia el escalamiento durante la ejecución de las pruebas:</p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%204/Test%201/Autoscaling%20results.png">
        </div>
        <p align="justify">Se realizaron las pruebas de estrés sobre la página principal de la empresa, en donde se crearon 400 solicitudes concurrentes, durante un minuto; para un total de 2571 peticiones que se soportaron exitosamente por el auto escalamiento de las instancias. El porcentaje de error para 400 hilos en un minuto (2571 peticiones) es de 8.83%; por otra parte, para 500 hilos en un minuto (3359 peticiones) fue de 15.78%. El proceso de auto escalamiento se configuró con un máximo de 4 instancias.</p>
      </div>
        <p>Para complementar la información anterior, se visualizan las gráficas de tiempos de respuesta para 200, 400 y 500 peticiones concurrentes, en la gráfica de 200 peticiones, se evidencia cómo el auto escalamiento reduce y logra estabilizar un poco más los tiempos de respuesta.</p>
        <table style="width:100%">
          <tr align="center">
            <th><b>Tiempos de respuesta para 200 peticiones concurrentes</b></th>
            <th><b>Tiempos de respuesta para 400 peticiones concurrentes</b></th>
          </tr>
          <tr align="center">
            <th><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%204/Test%201/200.png" ></th>
            <th><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%204/Test%201/400.png" ></th>
          </tr>
          <tr align="center">
            <th><b>Tiempos de respuesta para 500 peticiones concurrentes</b></th>
          </tr>
          <tr align="center">
            <td><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%204/Test%201/500.png"></td>
          </tr>
        </table>
        <h4>Estrategia de auto escalamiento</h4>
        <p align="justify">Se definió como política de auto escalamiento cuando el tiempo de cola de las solicitudes supere un umbral de 100 ms. El proceso de desescalado se realiza cuando el umbral de respuesta permanece por debajo de los 50ms. Así mismo, se estableció el rango de escalado de 1 a 4 dynos.</p>
        <img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%204/Test%201/Autoscaling%20config.png" >
    </li> 
</ul>