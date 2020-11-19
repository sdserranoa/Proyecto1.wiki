<img src="https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%204/arquitectura.png">
<p align="justify">En el diagrama de arquitectura tenemos el uso de cuatro servicios de AWS:</p>
<ul>
    <li>Amazon SQS: Utilizado para el encolamiento de los mensajes pendientes por procesar por el worker</li>
    <li>Amazon CloudFront: Permite el acceso a las imágenes almacenadas en S3 de forma más eficiente</li>
    <li>Amazon S3: Servicio utilizado para almacenar las imágenes cargadas por un diseñador y la imagen convertida</li>
    <li>Amazon EC2: En esta instancia de tipo t2.micro se tiene configurada la base de datos no relacional Mongo</li>
</ul>
<p align="justify">El sitio web se encuentra desplegado en un dyno de Heroku, que hace uso del add on MemCachier para el almacenamiento de la información de sesión del usuario. Así mismo, para el almacenamiento de la información se establece una conexión a la base de datos Mongo alojada en la instancia EC2 de AWS.</p>
<p align="justify">Por otra parte, el worker se encuentra desplegado en otro dyno el cual fue configurado a través del buildpack "heroku-buildpack-shell" con el fin que durante su compilación se reconociera como un script de shell. Para el correcto funcionamiento del worker fue necesario agregar otros buildpacks como los son: awscli (permite la conexión a los servicios de una cuenta en AWS), heroku-buildpach-mongo (permite la realización de consultas a la base de datos mongo) y heroku-buildpack-jp (permite la conversión de strings a formato json). Por último, se usaron los add ons Heroku Scheduler y Mailgun para establecer una ejecución programada del script y realizar el envío de correos electrónicos.</p>