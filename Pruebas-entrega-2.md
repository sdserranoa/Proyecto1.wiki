En esta sección comparamos los resultados obtenidos entre los dos modelos al realizar las pruebas de carga con cada uno de los casos de prueba

<h1>Caso de Prueba: Visitas por minuto a la página principal de la empresa</h1>
<h3>Pruebas de estrés sobre el Modelo de Despliegue A</h3>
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
    <th>10</th>
    <th>283</th>
    <th>211</th>
    <th>1899</th>
    <th>0</th>
    <th>2137</th>
    <th>0</th>
    <th>2137</th>
  </tr>
  <tr>
    <th>20</th>
    <th>348</th>
    <th>213</th>
    <th>2188</th>
    <th>0</th>
    <th>3485</th>
    <th>0</th>
    <th>3485</th>
  </tr>
  <tr>
    <th>50</th>
    <th>562</th>
    <th>231</th>
    <th>2604</th>
    <th>0</th>
    <th>5394</th>
    <th>0</th>
    <th>5394</th>
  </tr>
  <tr>
    <th>80</th>
    <th>892</th>
    <th>272</th>
    <th>2598</th>
    <th>0</th>
    <th>5469</th>
    <th>0</th>
    <th>5469</th>
  </tr>
  <tr>
    <th>100</th>
    <th>1126</th>
    <th>276</th>
    <th>3366</th>
    <th>0</th>
    <th>5426</th>
    <th>0</th>
    <th>5426</th>
  </tr>
  <tr>
    <th>120</th>
    <th>1349</th>
    <th>202</th>
    <th>3504</th>
    <th>0.06</th>
    <th>5438</th>
    <th>3.2628</th>
    <th>5434.7372</th>
  </tr>
  <tr>
    <th>125</th>
    <th>1373</th>
    <th>195</th>
    <th>3473</th>
    <th>1.33</th>
    <th>5568</th>
    <th>74.0544</th>
    <th>5493.9456</th>
  </tr>
</table>
<h3>Pruebas de estrés sobre el Modelo de Despliegue B</h3>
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
    <th>10</th>
    <th>253</th>
    <th>212</th>
    <th>1232</th>
    <th>0</th>
    <th>2389</th>
    <th>0</th>
    <th>2389</th>
  </tr>
  <tr>
    <th>20</th>
    <th>292</th>
    <th>214</th>
    <th>1816</th>
    <th>0</th>
    <th>4140</th>
    <th>0</th>
    <th>2389</th>
  </tr>
  <tr>
    <th>50</th>
    <th>407</th>
    <th>216</th>
    <th>1592</th>
    <th>0</th>
    <th>7454</th>
    <th>0</th>
    <th>7454</th>
  </tr>
  <tr>
    <th>80</th>
    <th>647</th>
    <th>254</th>
    <th>2412</th>
    <th>0</th>
    <th>7509</th>
    <th>0</th>
    <th>7509</th>
  </tr>
  <tr>
    <th>100</th>
    <th>822</th>
    <th>260</th>
    <th>4087</th>
    <th>0</th>
    <th>7411</th>
    <th>0</th>
    <th>7411</th>
  </tr>
  <tr>
    <th>120</th>
    <th>997</th>
    <th>205</th>
    <th>3098</th>
    <th>0.2</th>
    <th>7353</th>
    <th>14.706</th>
    <th>7338.294</th>
  </tr>
  <tr>
    <th>125</th>
    <th>1027</th>
    <th>206</th>
    <th>3262</th>
    <th>0.19</th>
    <th>7436</th>
    <th>14.1284</th>
    <th>7421.8716</th>
  </tr>
  <tr>
    <th>130</th>
    <th>1043</th>
    <th>203</th>
    <th>3261</th>
    <th>0.34</th>
    <th>7601</th>
    <th>25.8434</th>
    <th>7575.1566</th>
  </tr>
  <tr>
    <th>133</th>
    <th>1049</th>
    <th>198</th>
    <th>3282</th>
    <th>3.31</th>
    <th>7740</th>
    <th>256.194</th>
    <th>7483.806</th>
  </tr>
  <tr>
    <th>135</th>
    <th>1031</th>
    <th>199</th>
    <th>3297</th>
    <th>6.12</th>
    <th>7984</th>
    <th>488.6208</th>
    <th>7495.3792</th>
  </tr>
  <tr>
    <th>140</th>
    <th>975</th>
    <th>198</th>
    <th>3376</th>
    <th>16.84</th>
    <th>8776</th>
    <th>1477.8784</th>
    <th>7298.1216</th>
  </tr>
</table>

<h1>Caso de Prueba: Imágenes procesadas por minuto</h1>
<h3>Pruebas de estrés sobre el Modelo de Despliegue A</h3>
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
    <th>60</th>
    <th>600</th>
    <th>581</th>
    <th>636</th>
    <th>0</th>
    <th>60</th>
    <th>0</th>
    <th>60</th>
  </tr>
  <tr>
    <th>120</th>
    <th>599</th>
    <th>578</th>
    <th>720</th>
    <th>0</th>
    <th>120</th>
    <th>0</th>
    <th>120</th>
  </tr>
  <tr>
    <th>300</th>
    <th>611</th>
    <th>573</th>
    <th>1187</th>
    <th>0</th>
    <th>300</th>
    <th>0</th>
    <th>300</th>
  </tr>
  <tr>
    <th>600</th>
    <th>635</th>
    <th>577</th>
    <th>1963</th>
    <th>0</th>
    <th>600</th>
    <th>0</th>
    <th>600</th>
  </tr>
  <tr>
    <th>900</th>
    <th>1367</th>
    <th>612</th>
    <th>6108</th>
    <th>0</th>
    <th>900</th>
    <th>0</th>
    <th>900</th>
  </tr>
  <tr>
    <th>920</th>
    <th>885</th>
    <th>610</th>
    <th>2682</th>
    <th>0</th>
    <th>920</th>
    <th>0</th>
    <th>920</th>
  </tr>
  <tr>
    <th>950</th>
    <th>1642</th>
    <th>660</th>
    <th>3659</th>
    <th>0</th>
    <th>950</th>
    <th>0</th>
    <th>950</th>
  </tr>
  <tr>
    <th>1000</th>
    <th>3339</th>
    <th>1565</th>
    <th>5270</th>
    <th>0</th>
    <th>1000</th>
    <th>0</th>
    <th>1000</th>
  </tr>
  <tr>
    <th>1050</th>
    <th>4351</th>
    <th>641</th>
    <th>8925</th>
    <th>1.24</th>
    <th>1050</th>
    <th>13.02</th>
    <th>1036.98</th>
  </tr>
</table>

<h3>Pruebas de estrés sobre el Modelo de Despliegue B</h3>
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