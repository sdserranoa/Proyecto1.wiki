<ul>
    <li><h3>Visitas por minuto a la página principal de la empresa</h3>
      <div>
        <h4>Tiempo de respuesta vs porcentaje de error</h4>
        <p align="justify">Para medir la cantidad de usuarios concurrentes que la aplicación puede soportar se realizaron pruebas de estrés con la herramienta Jmeter. En este caso especifico se realizaron pruebas con varios valores de hilos que representan la cantidad de usuarios concurrentes accediendo a la página principal de una empresa. Para cada uno de los valores escogidos (100, 120, 150, 200, 400, 500) se midió el tiempo promedio de respuesta y el porcentaje de error que se daba en la totalidad de las peticiones. El resultado de esta prueba fue el siguiente:</p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test1/Tiempo%20de%20respuesta%20y%20error.png">
        </div>
        <p align="justify">Se realizaron las pruebas de estrés sobre la página principal de la empresa, en donde se crearon 200 solicitudes concurrentes, durante un minuto; para un total de 22.336 peticiones que se soportaron exitosamente por el auto escalamiento de las instancias. El porcentaje de error para 200 hilos en un minuto (22.336peticiones) es de 4.92%; por otra parte, para 400 hilos en un minuto (16.942 peticiones) fue de 10.03%. También se observa en la gráfica anterior que en las primeras peticiones concurrentes hay un porcentaje de error más alto, a medida que se realizan más peticiones empieza a realizarse el auto escalamiento en los servicios lo cual reduce el porcentaje de error hasta llegar a un punto donde nuevamente aumenta el porcentaje de error pero ya no hay más instancias para escalar.</p>
      </div>
        <p>Para complementar la información anterior, se visualizan las gráficas de tiempos de respuesta para 100, 150, 200 y 400 peticiones concurrentes, en la gráfica de 200 peticiones, se evidencia cómo el auto escalamiento reduce y logra estabilizar un poco más los tiempos de respuesta.</p>
        <table style="width:100%">
          <tr align="center">
            <th><b>Tiempos de respuesta para 100 peticiones concurrentes</b></th>
            <th><b>Tiempos de respuesta para 150 peticiones concurrentes</b></th>
          </tr>
          <tr align="center">
            <th><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test1/Response%20Time%20Graph_100.png" ></th>
            <th><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test1/Response%20Time%20Graph_150.png" ></th>
          </tr>
          <tr align="center">
            <th><b>Tiempos de respuesta para 200 peticiones concurrentes</b></th>
            <th><b>Tiempos de respuesta para 400 peticiones concurrentes</b></th>
          </tr>
          <tr align="center">
            <td><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test1/Response%20Time%20Graph_200.png"></td>
            <td><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test1/Response%20Time%20Graph_400.png"></td>
          </tr>
        </table>
        <h4>Uso de CPU</h4>
        <p align="justify">A medida en que se realizaban las pruebas con los hilos encontramos que el uso de la CPU se mantenía en un promedio del 40% ya que al realizarse el auto escalamiento permitía hacer un balance de las peticiones evitando la sobrecarga de trabajo en una sola instancia. A continuación la gráfica que muestra el comportamiento del consumo de la CPU:</p>
        <table style="width:100%">
          <tr align="center">
            <th><b>Uso de CPU para 100 hilos</b></th>
            <th><b>Uso de CPU para 150 hilos</b></th>
          </tr>
          <tr align="center">
            <th><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test1/100.png" ></th>
            <th><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test1/150_con%20original.png" ></th>
          </tr>
          <tr align="center">
            <th><b>Uso de CPU para 200 hilos</b></th>
            <th><b>Uso de CPU para 400 hilos</b></th>
          </tr>
          <tr align="center">
            <td><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test1/200.png"></td>
            <td><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test1/400_con_original.png"></td>
          </tr>
        </table>
    </li>  
    <li><h3>Imágenes procesadas por minuto</h3>      
      <div>
        <h4>Tiempo de respuesta vs porcentaje de error</h4>
        <p align="justify">Para medir la cantidad de usuarios concurrentes que la aplicación puede soportar se realizaron pruebas de estrés con la herramienta Jmeter. En este caso especifico se realizaron pruebas con varios valores de hilos que representan la cantidad de usuarios concurrentes  realizando la operación de carga de la imagen. Para cada uno de los valores escogidos (900, 1.000, 1.200, 1.500) se midió el tiempo promedio de respuesta y el porcentaje de error que se daba en la totalidad de las peticiones. El resultado de esta prueba fue el siguiente:</p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test2/Tiempo%20de%20respuesta%20y%20error.png">
        </div>
        <p align="justify">Se realizaron las pruebas de estrés para la carga de un diseño, en donde se crearon 1.200 solicitudes concurrentes, durante un minuto; para un total de 1.200 peticiones que se soportaron exitosamente por el auto escalamiento de las instancias. El porcentaje de error para 1200 hilos en un minuto (1.200  peticiones) es de 0%; por otra parte, para 1.500 hilos en un minuto (1.500 peticiones) fue de 10%. También se observa en la gráfica anterior que en las primeras peticiones concurrentes hay un porcentaje de error más alto, a medida que se realizan más peticiones empieza a realizarse el auto escalamiento en los servicios lo cual reduce el porcentaje de error hasta llegar a un punto donde aumenta nuevamente el porcentaje de error pero ya no hay más instancias para escalar.</p>
      </div>
        <p>Para complementar la información anterior, se visualizan las gráficas de tiempos de respuesta para 900, 1.000, 1.200 y 1.500 peticiones concurrentes, en la gráfica de 1.200 peticiones, se evidencia cómo el auto escalamiento reduce y logra estabilizar un poco más los tiempos de respuesta.</p>
        <table style="width:100%">
          <tr align="center">
            <th><b>Tiempos de respuesta para 900 peticiones concurrentes</b></th>
            <th><b>Tiempos de respuesta para 1000 peticiones concurrentes</b></th>
          </tr>
          <tr align="center">
            <th><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test2/Response%20Time%20Graph_900.PNG" ></th>
            <th><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test2/Response%20Time%20Graph_1000.PNG" ></th>
          </tr>
          <tr align="center">
            <th><b>Tiempos de respuesta para 1200 peticiones concurrentes</b></th>
            <th><b>Tiempos de respuesta para 1500 peticiones concurrentes</b></th>
          </tr>
          <tr align="center">
            <td><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test2/Response%20Time%20Graph_1200.PNG"></td>
            <td><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test2/Response%20Time%20Graph_1500.PNG"></td>
          </tr>
        </table>
        <h4>Uso de CPU</h4>
        <p align="justify">A medida en que se realizaban las pruebas con los hilos encontramos que el uso de la CPU se mantenía en un promedio del 40% ya que al realizarse el auto escalamiento permitía hacer un balance de las peticiones evitando la sobrecarga de trabajo en una sola instancia. A continuación se presentan dos tablas que muestran el comportamiento del consumo de la CPU para las instancias del Webserver y para las instancias del Worker:</p>
        <h5>Uso de CPU - WebServer</h5>
        <table style="width:100%">
          <tr align="center">
            <th><b>Uso de CPU para 900 hilos</b></th>
            <th><b>Uso de CPU para 1000 hilos</b></th>
          </tr>
          <tr align="center">
            <th><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test2/Webserver_900.png" ></th>
            <th><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test2/Webserver_1000.png" ></th>
          </tr>
          <tr align="center">
            <th><b>Uso de CPU para 1200 hilos</b></th>
            <th><b>Uso de CPU para 1500 hilos</b></th>
          </tr>
          <tr align="center">
            <td><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test2/Webserver_1200.png"></td>
            <td><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test2/Webserver_1500.png"></td>
          </tr>
        </table>
        <h5>Uso de CPU - Worker</h5>
        <table style="width:100%">
          <tr align="center">
            <th><b>Uso de CPU para 900 hilos</b></th>
            <th><b>Uso de CPU para 1000 hilos</b></th>
          </tr>
          <tr align="center">
            <th><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test2/Cron_900.png" ></th>
            <th><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test2/Cron_1000.png" ></th>
          </tr>
          <tr align="center">
            <th><b>Uso de CPU para 1200 hilos</b></th>
            <th><b>Uso de CPU para 1500 hilos</b></th>
          </tr>
          <tr align="center">
            <td><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test2/Cron_1200.png"></td>
            <td><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Test2/Cron_1500.png"></td>
          </tr>
        </table>
    </li>  
</ul>