
![Diagrama de despliegue](https://user-images.githubusercontent.com/47216137/97652827-5bbe9800-1a2d-11eb-9589-dfef4bd9bceb.png)
<p align="justify">Como se puede ver en el diagrama anterior para el despliegue de esta arquitectura se utilizó el servicio de balanceo de carga para manejar y distribuir las peticiones a las instancias del grupo de auto escalamiento (t2.micro). Para el worker se utilizó otro grupo de auto escalamiento de instancias (t2.micro) las cuales mantienen una conexión con un cliente NFS que está en una instancia t2.micro que ofrece el servicio de almacenamiento de imágenes. A su vez estos dos grupos de escalamiento tienen una conexión con la base de datos que se encuentra ubicada en el servicio RDS que ofrece AWS en donde se tiene una base de datos MySQL.</p>

