
![Diagrama de despliegue](https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Diagrama%20de%20despliegue_C.png)
<p align="justify">Como se puede ver en el diagrama anterior para el despliegue de esta arquitectura se utilizó el servicio de balanceo de carga para manejar y distribuir las peticiones a las instancias del grupo de auto escalamiento (t2.micro). Para el worker se utilizó otro grupo de auto escalamiento de instancias (t2.micro) las cuales mantienen una conexión con un cliente NFS que está en una instancia t2.micro que ofrece el servicio de almacenamiento de imágenes. A su vez estos dos grupos de escalamiento tienen una conexión con la base de datos que se encuentra ubicada en el servicio RDS que ofrece AWS en donde se tiene una base de datos MySQL.</p>

