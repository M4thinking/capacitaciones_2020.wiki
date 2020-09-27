# Bitácora 1: Creando mi primer mapa
#### Sebastián Guzmán 20.636.416-5


Comenzando la capacitación 1, se introdujo el concepto de robótica, además de información general y la necesidad de llevar un registro del progreso semana a semana mediante bitácoras. Se presentaron algunos proyectos relativos a mejorar la vida en Duckietown, para finalmente presentar una guía demostrativa con el fin de comenzar con la primera misión. 

La primera misión semanal consistió en ¡Crear nuestro propio mapa!. Con algunas especificaciones mínimas:
* 5x3 baldosas
* 1 baldosa de pasto
* 8 patos en diferentes posiciones
* 1 objeto a elección de adorno en el pasto

Para enfrentar el desafío, primeramente observé la capacitación en dos ocaciones adicionales a la ''en vivo''.

Luego planifiqué la construcción del mapa mediante un esquema gráfico como se muestra a continuación (basandome en el esquema de la capacitación):

<p align="center">
  <b>Figura 1: Modelo 2D de Duckietown</b><br>
  <a href="https://imgur.com/cYeA7ci"><img src="https://i.imgur.com/cYeA7cil.png" title="source: imgur.com" />
</p>
-> Figura 1:Modelo 2D de Duckitown <-
A continuación, me guié de otros mapas en la carpeta _maps_ y utilicé **thingiverse** para conseguir todos los **.stl** para el mapa y luego los pasé a **.obj** a través de **meshmixer**. Finalmente, ubiqué todos los patos y objetos de adorno (además de las señaléticas).

En general la capacitación fue de mucha ayuda, me entregó todas las herramientas para realizar el mapa, entre ellas, **thingiverse** y **meshmixer**, sin dejar de lado el contenido práctico como la expliación de las configuraciones dentro de los mapas, los objetos y las texturas. Ahora bien, a pesar de tener todas las herramientas, no fue tan fácil al comienzo. Conseguir convertir los **.stl** a **.obj** dentro de la carpeta ''meshes'' fue probablemente lo más dificíl; y lo segundo más difícil, fue orientar bien los objetos dentro del mapa.

Realizando un conteo, el mapa creado contiene:
* 8x7 baldosas
* 12 son baldosas de pasto
* Existen 28 patos en diferentes posiciones
* Hay 11 objetos extra, entre ellos, más de 1 en el pasto.


Por tanto... **¡El desafío semanal a sido completado!**

Aprendí que la manera mas fácil de orientar un objeto sin complicarse, es ejecutando el mapa y girando en la posición que se quiere que tenga el objeto, luego registramos el angulo que el simulador entrega y este nos dirá como orientar nuestro objeto. También aprendí que no es necesario utilizar convertidores de .stl a .obj si se utiliza meshmixer, ya que al exportar el archivo modificado, se da directamente esta opción. Además de esto, aprendí a usar mejor la consola para introducirme al ambiente de gym-duckietown y que la orientación del simulador para los ejes es _eje X_ hacia el _Este_ y para el _eje Y_ hacia el _Sur_, lo que al comienzo es un poco contraintuitivo, pero después se hace natural.

Como reflexión personal:
#### ¡Echando a perder se aprende!
