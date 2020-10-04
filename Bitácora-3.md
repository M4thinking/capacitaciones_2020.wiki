# Programando un detector de patos
#### Sebastián Guzmán 20.636.416-5


Durante la Capacitación 3 **Introducción a la visión computacional**, se revisaron ciertos proyectos relacionados con este tema y alcances de las herramientas de visión computacional en general, luego de esto, entramos en el detalle de herramientas básicas que como alumnos debiamos implementar para poder completar el desafío propuesto: **programar un detector de patos por color**.

Este desafío consistió en modificar un archivo python bajado del git de **capacitaciones_2020** llamado _det_pato.py_, el cual debía detectar patos mediante su color característico, amarillo patito, así, utilizando los comandos y funciones aprendidas en la capacitación (sin ellas probablemente no hubiese completado la misión), fuí probando color por color mediante una _mascara_ de OpenCV para encontrar el código de color en formato HSV (de OpenCV) que mejor filtraba a los patos de su entorno.

Una vez conseguido esto, que fue en definitiva lo más difícil de la misión, introduje todo el código en _det_pato.py_ (ya que primeramente lo probé en _Jupyter Notebook_) ¡y no funcionó! Comencé a percatarme de que había sucedido, luego de dos horas, comprendí que el código de color que leía el Jupyter donde estaba probando todo, no tenía la misma librería OpenCV que el archivo _det_pato.py_, tuve que realizar la detección nuevamente y porfín funcionó, como se muestra a continuación:

Luego planifiqué la construcción del mapa mediante un esquema gráfico como se muestra a continuación (basandome en el esquema de la capacitación):
<p align="center">
  <b>Figura 1: Entorno de detección y mascara filtradora</b><br>
  <a href="https://i.imgur.com/3OzgDOx.png"><img src="https://i.imgur.com/3OzgDOx.png" title="source: imgur.com" />
</p>

Ahora faltaba conseguir el borde de detección en el mapa original, para lo cual utilicé las funciones predeterminadas de OpenCV dadas durante la capacitación y en el git de capacitaciones, las cuales en comienzo fueron bastante dificiles de entender, para lo cual recurrí a la documentación de OpenCV, a foros donde se comentan problemas usuales y también pedí ayuda a los integrantes de la comunidad de *Duckietown-Chile* por canales de Discord. Una vez comprendido a cabalidad el procedimiento, implementé la detección rectangular de patos y me sentí aliviado alfin.

<p align="center">
  <b>Figura 1: Entorno de detección y mascara filtradora</b><br>
  <a href="https://i.imgur.com/RpiPYTo.png"><img src="https://i.imgur.com/RpiPYTo.png" title="source: imgur.com" />
</p>

Regulé mejor los filtros, erode y dilate, el rango de color y el área minima de detección, y finalmente _det_pato.py_ fue capaz de detectar a todos los patos cercanos con bastante precisión, además de las lineas del piso, que guían el camino de las calles. Como estas lineas son de un color bastante similar a los patos, no fue difícil darle un buen acabado final a todo el programa.

Como aprendizaje propio, me llevo el como utilizar herramientas básicas de OpenCV y como funcionan los códigos de colores RGB y HSV, así tambien como implmentar la ejecución rápida de los programas en el promt de anaconda, por toda la practica que adquirí todas las veces que se crasheo el programa mientras lo configuraba.

**Comentario** Para correr _det_pato.py_ utilicé mi propio mapa _mapato.yaml_ por lo que debe cambiarle tal aspecto al código o descargar el mapa en cap1.

Como reflexión personal:
#### ¡Echando a perder se aprende!