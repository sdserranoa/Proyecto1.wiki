En esta sección comparamos los resultados obtenidos entre los dos modelos al realizar las pruebas de carga con cada uno de los casos de prueba

<h1>Caso de Prueba: Visitas por minuto a la página principal de la empresa</h1>
<h3>Pruebas de estrés sobre el Modelo de Despliegue C</h3>
<table >
  <tr>
    <th>No. Hilos</th>
    <th>Tiempo de respuesta (ms)</th>
    <th>Min</th>
    <th>Max</th>
    <th>% Error</th>
    <th>No. Peticiones</th>
    <th>No. Peticiones error</th>
    <th>No. Peticiones correctas</th>
  </tr>
  <tr>
    <th>100</th>
    <th>3557</th>
    <th>234</th>
    <th>60865</th>
    <th>6.43%</th>
    <th>8521</th>
    <th>547.9003</th>
    <th>7973.0997</th>
  </tr>
  <tr>
    <th>1220</th>
    <th>3392</th>
    <th>238</th>
    <th>61220</th>
    <th>7.41%</th>
    <th>10686	</th>
    <th>791.8326</th>
    <th>9894.1674</th>
  </tr>
  <tr>
    <th>150</th>
    <th>3618</th>
    <th>235</th>
    <th>61209</th>
    <th>5.78%</th>
    <th>12586</th>
    <th>727.4708</th>
    <th>11858.5292</th>
  </tr>
  <tr>
    <th>200</th>
    <th>27092709</th>
    <th>197</th>
    <th>61230</th>
    <th>4.92%</th>
    <th>22336</th>
    <th>1098.9312</th>
    <th>21237.0688</th>
  </tr>
  <tr>
    <th>400</th>
    <th>7285</th>
    <th>198</th>
    <th>61232</th>
    <th>10.03%</th>
    <th>16942</th>
    <th>1699.2826</th>
    <th>15242.7174</th>
  </tr>
  <tr>
    <th>500</th>
    <th>12428</th>
    <th>239</th>
    <th>62238</th>
    <th>23.84%</th>
    <th>12351</th>
    <th>2944.4784</th>
    <th>9406.5216</th>
  </tr>
</table>
<h3>Pruebas de estrés sobre el Modelo de Despliegue D</h3>
<table >
  <tr>
    <th>No. Hilos</th>
    <th>Tiempo de respuesta (ms)</th>
    <th>Min</th>
    <th>Max</th>
    <th>% Error</th>
    <th>No. Peticiones</th>
    <th>No. Peticiones error</th>
    <th>No. Peticiones correctas</th>
  </tr>
  <tr>
    <th>500</th>
    <th>5875</th>
    <th>253</th>
    <th>57546</th>
    <th>2.82%</th>
    <th>2160</th>
    <th>60.912</th>
    <th>2099.088</th>
  </tr>
  <tr>
    <th>800</th>
    <th>8625</th>
    <th>250</th>
    <th>61433</th>
    <th>3.1%</th>
    <th>2420</th>
    <th>75.02</th>
    <th>2344.98</th>
  </tr>
  <tr>
    <th>850</th>
    <th>11073</th>
    <th>262</th>
    <th>62491</th>
    <th>3.97%</th>
    <th>4600</th>
    <th>182.62</th>
    <th>4417.38</th>
  </tr>
  <tr>
    <th>900</th>
    <th>11693</th>
    <th>251</th>
    <th>62454</th>
    <th>9.69%</th>
    <th>5269</th>
    <th>615.9461</th>
    <th>4653.0539</th>
  </tr>
  <tr>
    <th>1000</th>
    <th>14815</th>
    <th>252</th>
    <th>62599</th>
    <th>20.63%</th>
    <th>4300</th>
    <th>887.09</th>
    <th>3412.91</th>
  </tr>
  <tr>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
  </tr>
</table>

<h1>Caso de Prueba: Imágenes procesadas por minuto</h1>
<h3>Pruebas de estrés sobre el Modelo de Despliegue C</h3>
<table >
  <tr>
    <th>No. Hilos</th>
    <th>Tiempo de respuesta (ms)</th>
    <th>Min</th>
    <th>Max</th>
    <th>% Error</th>
    <th>No. Peticiones</th>
    <th>No. Peticiones error</th>
    <th>No. Peticiones correctas</th>
  </tr>
  <tr>
    <th>700</th>
    <th>1475</th>
    <th>863</th>
    <th>7275</th>
    <th>0.57%</th>
    <th>700</th>
    <th>3.99</th>
    <th>696.01</th>
  </tr>
  <tr>
    <th>800</th>
    <th>2659</th>
    <th>882</th>
    <th>22766</th>
    <th>1.50%</th>
    <th>800</th>
    <th>12</th>
    <th>788</th>
  </tr>
  <tr>
    <th>900</th>
    <th>5070</th>
    <th>889</th>
    <th>36021</th>
    <th>2.11%</th>
    <th>900</th>
    <th>18.99</th>
    <th>881.01</th>
  </tr>
  <tr>
    <th>1000</th>
    <th>6696</th>
    <th>896</th>
    <th>45901</th>
    <th>3.10%</th>
    <th>1000</th>
    <th>31</th>
    <th>969</th>
  </tr>
  <tr>
    <th>1200</th>
    <th>1940</th>
    <th>946</th>
    <th>14487</th>
    <th>0.00%</th>
    <th>1200</th>
    <th>0</th>
    <th>1200</th>
  </tr>
  <tr>
    <th>1500</th>
    <th>32253</th>
    <th>1216</th>
    <th>109263</th>
    <th>10.00%</th>
    <th>1500</th>
    <th>150</th>
    <th>1350</th>
  </tr>
</table>

<h3>Pruebas de estrés sobre el Modelo de Despliegue D</h3>
<table >
  <tr>
    <th>No. Hilos</th>
    <th>Tiempo de respuesta (ms)</th>
    <th>Min</th>
    <th>Max</th>
    <th>% Error</th>
    <th>No. Peticiones</th>
    <th>No. Peticiones error</th>
    <th>No. Peticiones correctas</th>
  </tr>
  <tr>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
  </tr>
  <tr>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
  </tr>
  <tr>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
  </tr>
  <tr>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
  </tr>
  <tr>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
  </tr>
  <tr>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
    <th></th>
  </tr>
</table>