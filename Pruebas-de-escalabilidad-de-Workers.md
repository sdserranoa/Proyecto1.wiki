<ul>
    <li><h3>Imágenes procesadas por minuto</h3>      
      <div>
        <h4>Tiempo de respuesta vs porcentaje de error</h4>
        <p align="justify">Para medir la cantidad de usuarios concurrentes que la aplicación puede soportar se realizaron pruebas de estrés con la herramienta Jmeter. En este caso especifico se realizaron pruebas con varios valores de hilos que representan la cantidad de usuarios concurrentes  realizando la operación de carga de la imagen. Para cada uno de los valores escogidos (50, 80, 100, 200) se midió el tiempo promedio de respuesta y el porcentaje de error que se daba en la totalidad de las peticiones. El resultado de esta prueba fue el siguiente:</p>
        <div align="center">
            <img width=60% src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%204/Test%202/Response%20time.png">
        </div>
        <p align="justify">Se realizaron las pruebas de estrés para la carga de un diseño, en donde se crearon 80 solicitudes concurrentes, durante un minuto; para un total de 80 peticiones que se soportaron exitosamente por el auto escalamiento de las instancias. El porcentaje de error para 80 hilos en un minuto (80 peticiones) es de 0%; por otra parte, para 100 hilos en un minuto (100 peticiones) fue de 39%.</p>
      </div>
        <table style="width:100%">
          <tr align="center">
            <th><b>Uso de CPU para 50 hilos</b></th>
            <th><b>Uso de CPU para 80 hilos</b></th>
          </tr>
          <tr align="center">
            <th><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%204/Test%202/50_2.png" ></th>
            <th><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%204/Test%202/80_2.png" ></th>
          </tr>
          <tr align="center">
            <th><b>Uso de CPU para 100 hilos</b></th>
            <th><b>Uso de CPU para 200 hilos</b></th>
          </tr>
          <tr align="center">
            <td><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%204/Test%202/100_2.png"></td>
            <td><img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%204/Test%202/200_2.png"></td>
          </tr>
        </table>
    </li>  
</ul>