<ul>
    <li><h3>Visitas por minuto a la página principal de la empresa</h3>
      <div>
        <h4>Tiempo de respuesta vs porcentaje de error</h4>
        <p align="justify">Para medir la cantidad de usuarios concurrentes que la aplicación puede soportar se realizaron pruebas de estrés con la herramienta Jmeter. En este caso especifico se realizaron pruebas con varios valores de hilos que representan la cantidad de usuarios concurrentes accediendo a la página principal de una empresa. Para cada uno de los valores escogidos (500, 800, 850, 900, 1000) se midió el tiempo promedio de respuesta y el porcentaje de error que se daba en la totalidad de las peticiones. El resultado de esta prueba fue el siguiente:</p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20D/Test1/Tiempo%20de%20respuesta%20y%20error.png">
        </div>
        <p align="justify">Se realizaron las pruebas de estrés sobre la página principal de la empresa, en donde se crearon 850 solicitudes concurrentes, durante un minuto; para un total de 182.62 peticiones que se soportaron exitosamente por el auto escalamiento de las instancias. El porcentaje de error para 850 hilos en un minuto (182.62 peticiones) es de 3.97%; por otra parte, para 900 hilos en un minuto (615.9461 peticiones) fue de 9.69%. También se observa en la gráfica anterior que en las primeras peticiones concurrentes hay un porcentaje de error más alto, a medida que se realizan más peticiones empieza a realizarse el auto escalamiento en los servicios lo cual reduce el porcentaje de error hasta llegar a un punto donde nuevamente aumenta el porcentaje de error pero ya no hay más instancias para escalar.</p>
      </div>
        <p>Para complementar la información anterior, se visualizan las gráficas de tiempos de respuesta para 100, 150, 200 y 400 peticiones concurrentes, en la gráfica de 200 peticiones, se evidencia cómo el auto escalamiento reduce y logra estabilizar un poco más los tiempos de respuesta.</p>
        <table style="width:100%">
          <tr align="center">
            <th><b>Tiempos de respuesta para 500 peticiones concurrentes</b></th>
            <th><b>Tiempos de respuesta para 800 peticiones concurrentes</b></th>
          </tr>
          <tr align="center">
            <th><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20D/Test1/500.png" ></th>
            <th><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20D/Test1/800.png" ></th>
          </tr>
          <tr align="center">
            <th><b>Tiempos de respuesta para 850 peticiones concurrentes</b></th>
          </tr>
          <tr align="center">
            <td><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20D/Test1/850.png"></td>
          </tr>
        </table>
        <h4>Uso de CPU</h4>
        <p align="justify">A medida en que se realizaban las pruebas con los hilos encontramos que el uso de la CPU se mantenía en un promedio del 61.2% ya que al realizarse el auto escalamiento permitía hacer un balance de las peticiones evitando la sobrecarga de trabajo en una sola instancia. A continuación la gráfica que muestra el comportamiento del consumo de la CPU:</p>
        <img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20D/Test1/Total.PNG" >
    </li>  
    <li><h3>Imágenes procesadas por minuto</h3>      
      <div>
        <h4>Tiempo de respuesta vs porcentaje de error</h4>
        <p align="justify">Para medir la cantidad de usuarios concurrentes que la aplicación puede soportar se realizaron pruebas de estrés con la herramienta Jmeter. En este caso especifico se realizaron pruebas con varios valores de hilos que representan la cantidad de usuarios concurrentes  realizando la operación de carga de la imagen. Para cada uno de los valores escogidos (1.200, 1.500 1.800, 2.000) se midió el tiempo promedio de respuesta y el porcentaje de error que se daba en la totalidad de las peticiones. El resultado de esta prueba fue el siguiente:</p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20D/Test2/Tiempo%20de%20respuesta%20y%20error.png">
        </div>
        <p align="justify">Se realizaron las pruebas de estrés para la carga de un diseño, en donde se crearon 1800 solicitudes concurrentes, durante un minuto; para un total de 1800 peticiones que se soportaron exitosamente por el auto escalamiento de las instancias. El porcentaje de error para 1800 hilos en un minuto (1800  peticiones) es de 9.27%; por otra parte, para 2000 hilos en un minuto (2000 peticiones) fue de 18.35%. También se observa en la gráfica anterior que en las primeras peticiones concurrentes hay un porcentaje de error más alto, a medida que se realizan más peticiones empieza a realizarse el auto escalamiento en los servicios lo cual reduce el porcentaje de error hasta llegar a un punto donde aumenta nuevamente el porcentaje de error pero ya no hay más instancias para escalar.</p>
      </div>
        <p>Para complementar la información anterior, se visualizan las gráficas de tiempos de respuesta para 1.200, 1.500 1.800, 2.000 peticiones concurrentes, en la gráfica de 1.800 peticiones, se evidencia cómo el auto escalamiento reduce y logra estabilizar un poco más los tiempos de respuesta.</p>
        <table style="width:100%">
          <tr align="center">
            <th><b>Uso de CPU para 1.200 hilos</b></th>
            <th><b>Uso de CPU para 1.500 hilos</b></th>
          </tr>
          <tr align="center">
            <th><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20D/Test2/1200.png" ></th>
            <th><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20D/Test2/1500.png" ></th>
          </tr>
          <tr align="center">
            <th><b>Uso de CPU para 1.800 hilos</b></th>
            <th><b>Uso de CPU para 2.000 hilos</b></th>
          </tr>
          <tr align="center">
            <td><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20D/Test2/1800.png"></td>
            <td><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20D/Test2/2000.png"></td>
          </tr>
        </table>
        <h4>Uso de CPU</h4>
        <img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20D/Test2/Total.PNG">
    </li>  
</ul>