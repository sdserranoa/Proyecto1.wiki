Durante las tres semanas de realización del ejercicio, en donde desplegamos los modelos C y D, nos encontramos con algunos problemas y limitaciones que detallamos a continuación:
<ol>
<li>Se realizó la configuración de auto escalamiento y se modificaron los tiempos en que las instancias deberían ejecutar. Para efectos de las pruebas se definió en la política de escalado que cuando el promedio de CPU sea mayor al 40% inicie. Sin embargo, el tiempo para que la instancia sea operativa se encuentra entre 3 y 5 minutos; lo cual, afectó el desempeño en las pruebas puesto que era necesario probar con un tiempo mayor al establecido en la guía (1 minuto).</li>
<li>El cambio de ambiente de desarrollo a producción presentó diferentes errores, lo cual obligó a realizar las pruebas en el ambiente de desarrollo</li>
<li>En el caso de que las instancias presenten porcentajes de error bastante altos la aplicacion para de responder y la aplicacion colapsa por completo</li>
<ol>