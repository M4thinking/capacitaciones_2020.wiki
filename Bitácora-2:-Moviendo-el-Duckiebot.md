# Bitácora 2: Moviendo el Duckiebot
#### Sebastián Guzmán 20.636.416-5

* Mencionar las actividades realizadas respecto al curso y el​ desafío semanal

Durante la capacitación 2 se habló acerca de la recolección de información mediante noticias acerca de robótica y temas atingentes al módulo, como temas a considerar antes de la confección de nuestros proyectos futuros. Se habló de comandos útiles para la consola de *Conda* y algunas consideraciones respecto al uso de *Google Colab* para el entrenamiento con IA y  el uso de *Python* para el control de los Duckiebots. Dando este último el pie para hablar del desafío semanal, _definir las acciones que moviesen el duckiebot_.
* ¿Cómo enfrentaste el desafío?

Para llevar a cabo la misión, primeramente creé una cuenta en GitHub para luego entrar al repositorio de capacitaciones_2020 de Duckietown-Chile y aplicar fork a los archivos que se debían modificar. Así, una vez teniendo las carpetas cap1 y cap2, procedí a agregar las teclas de movimiento faltantes en el archivo *mov_duckiebot.py*, asignando dos valores al array de cada tecla faltante:


    if key == ord('a'):
        action = np.array([0.22,0.44])

    if key == ord('s'):
        action = np.array([-0.44, 0.0])

    if key == ord('d'):
        action = np.array([0.22, -0.44])

    ###TURBO###
    if key == ord(' '):
    	action = np.array([0.88, 0.0]) # creo que funciona solo hacia adelante

* ¿Fueron de utilidad los conceptos vistos en clases? ¿Por qué?

Para poder realizar tanto el código como el cargarlos al repositorio de git, fueron de mucha ayuda el video de la capacitación 2 tanto como el canal de discord de capacitaciones_2020. Para llevar a cabo la actividad fueron necesarios los conceptos vistos en clases, porque los comandos usados en general no eran intuitivos y el código estaba escondido entre carpetas, lo cual dificultaba a priori su acceso.

* ¿Qué fue lo más complejo del desafío y cómo lo desarrollaste?

 Entre otras cosas, tuve algunos inconvenientes como ejecutar *mov_duckiebot.py* por primera vez, también con como subir el cambio del repositorio a git mediante el comando add (buscando en internet, me dí cuenta que **git add .** carga todos los archivos sin la necesidad de hacerlo uno a uno) y finalmente como acceder a mi usuario desde la consola de Git Bash, mediante **git config user.name "USER"**.

* Si no alcanzaste a realizar todo ¿A qué se debió? ¿Qué acciones podrías realizar para
enfrentar estas dificultades?

Lo pedido fue basicamente agregar a *mov_duckiebot.py* las teclas faltantes para moverse, lo cual realicé y además agregué una tecla extra de "Turbo", la cual permite andar más rápido por el mapa, además, la modificación del archivo debío ser subida a GitHub, lo cual también esta completado. Adicional a esto, se expresó la necesidad de tener todos nuestros avances subidos al repositorio, por lo cual también subí el mapa creado para la capcitación 1, **mapato.yaml**, junto a los objetos utilizados en su confección.

* ¿Qué aprendizajes obtuviste al realizar el desafío?

Como dije anteriormente, aprendí a bajar, modificar y subir archivos a la plataforma de *GitHub* junto a respectivos "atajos", también aprendí que el movimiento dentro del entorno de *gym-duckietown* viene determinado por vectores dentro de arrays compatibles con *Python*.

#### ¡Echando a perder se aprende!