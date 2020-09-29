<h1>Modelo de Despliegue A</h1>
<p>Este modelo tiene como objetivo realizar el despliegue del Web Server, Worker, y File Server en la misma instancia/máquina virtual. Para esto se realizó la configuración de una instancia en AWS con las siguientes características:</p>
<ul>
    <li><b>Tipo de instancia:</b> t2.micro</li>
    <li><b>Sistema Operativo:</b> Ubuntu server 20.04 LTS</li>
    <li><b>Almacenamiento:</b> 8 GB</li>
    <li><b>Memoria RAM:</b> 1 GB</li>
</ul>

<h1>Modelo de Despliegue B</h1>
<p>Este modelo tiene como objetivo realizar el despliegue del Web Server, Worker, y File Server en tres instancias/máquinas virtuales diferentes. Todas las instancias tienen las siguientes características:</p>
<ul>
    <li><b>Tipo de instancia:</b> t2.micro</li>
    <li><b>Sistema Operativo:</b> Ubuntu server 20.04 LTS</li>
    <li><b>Almacenamiento:</b> 8 GB</li>
    <li><b>Memoria RAM:</b> 1 GB</li>
</ul>

<p>A continuación se especifican las dependencias utilizadas para la configuración del proyecto:</p>
<h3>Web Server</h3>
<ul>
   <li>Ruby version 2.6.6</li>
   <li>Rails version 5.0.7.2</li>
   <li>Nodejs version  12.18.3</li>
   <li>Yarn version 1.22.4</li>
   <li>Bundler version 2.1.4</li>
   <li>Webpacker version  4.3.0</li>
   <li>Bootstrap version 4.5.2</li>
   <li>MySQL client version  8.0.21</li>
   <li>NFS Client</li>
</ul>

<h3>Worker</h3>
<ul>
   <li>ImageMagick version  6.9.10-23 Q16</li>
   <li>MySQL client version 8.0.21</li>
   <li>NFS Client</li>
</ul>

<h3>File Server</h3>
<ul>
   <li>NFS Server</li>
</ul>