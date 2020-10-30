
![Diagrama de despliegue](https://github.com/sdserranoa/Proyecto1/blob/master/Entrega%203/Modelo%20C/Diagrama%20de%20despliegue_C.png)
<p align="justify">Como se puede ver en el diagrama anterior para el despliegue de esta arquitectura se utilizó el servicio de balanceo de carga para manejar y distribuir las peticiones en las instancias del grupo de escalamiento basado en t2.micro. Para el worker se utilizó otro grupo de escalamiento de instancias t2.micro las cuales mantienen una conexion con un cliente NFS a una instancia t2.micro que ofrece el servicio de almacenamiento de imagenes. A su vez estos dos grupos de escalamiento tienen una conexión con la base de datos que se encuentra montada en el servicio de RDS que ofrece AWS en donde se tiene una base de datos MySQL.</p>

