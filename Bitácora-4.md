# Una parada de emergencia babyyyy (8)
Durante la capacitación 4 sobre "Visión 3D - Para interactuar con el mundo" repasamos los sistemas de coordenadas usuales en 2D y 3D, además de transformaciones lineales básicas, como son las traslaciones y las rotaciones, mediante matrices. Definimos una pose en función de la posición y la orientación en el espacio junto a su matriz homogénea asociada. Luego de esto, aprendimos como determinar la distancia aproximada de un objeto dado su tamaño real y un poco acerca de calibración de cámaras.  


Para enfrentar el desafió semanal de estimar la distancia de objetos vistos en imagenes. Prodecí a ver la capacitación, luego hice mis dudas al final de la clase, bajé *cap4* del repositorio de _Duckietown-Chile_, apliqué los comandos recomendados en el **README.md** e introdujé el detector de patos **det_pato.py** al código de la parada de emergencia **emergency_stop.py**. Probé las fórmulas para la distancia focal que derivan del Teorema de Thales y ajusté el valor de **f*dr=C**, para detener al duckiebot justo antes de chocar con los patos para lo cual fuí ajustando el valor de C. A continuación se muestran los resultados más importantes:

<p align="center">
  <b>Figura 1: Entorno de trabajo</b><br>
  <a href="https://imgur.com/G4BNDWT"><img src="https://i.imgur.com/G4BNDWTm.png" title="source: imgur.com" /></a>
</p>
<p align="center">
<b>Figura 2: Entorno de detección</b><br>
  <a href="https://imgur.com/JmpuotR"><img src="https://i.imgur.com/JmpuotRm.png" title="source: imgur.com" /></a>
</p>
<p align="center">
<b>Figura 3: Parada de emergencia por proximidad</b><br>
  <a href="https://imgur.com/CmH7zuQ"><img src="https://i.imgur.com/CmH7zuQm.png" title="source: imgur.com" /></a>
</p>

Los conceptos vistos en clases fueron de mucha ayuda, ya que sin esta forma de entender como funciona la cámara pinhole, no hubiese podido entender la relación de la imagen real con la virtual. Además de esto, se presentó de manera breve el código que debiamos realizar, donde había una forma algo peculiar de calcular la distancia euclidiana entre el pato y el duckiebot. Cosa que probablemente yo no hubiese sido capaz de encontrar a buenas y primeras.
Lo más difícil de llevar a cabo fue encontrar la constante C correcta y como hacer efectiva la parada de emergencia, cambiando el mov_duckiebot por el mínimo entre la posición y el movimiento nulo (si no era así, el duckiebot no se movía en absoluto).

Dicho todo esto, se da por cumplido el desafío, ya que funciona de buena manera la parada de emergencia, junto a la detección del pato a distancia, que es precisamente resultado de la fusión de esta capacitación con la anterior. Para enfrentar mis dificultades, igualmente siempre comento en discord o durante los horarios de consulta.

En conclusión, aprendí como aplicar un tono rojo a la imagen del mapa, junto a la representación virtual de objetos a cierta distancia e imponer restricciones de movimiento al duckiebot.

Como reflexión personal:
#### ¡Echando a perder se aprende!

