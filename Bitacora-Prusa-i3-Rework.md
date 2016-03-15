      La idea de esta vitacora es volcar en esta pagina todas esas cosas que nos complicaron la vida, que nos resultaron utiles, o nos orientaron de alguna forma para acercarnos al fin ultimo de imprimir. Estas experiencias serán presentadas en el orden en que nostros encaramos la impresora, de forma que sea una inmersion paso a paso en nuestra experiencia, pero contada desde el conocimiento adquirido. 

# Algunos conceptos bien basicos

**Primero lo Primero, Que es que:**  El tema es muy extenso, les recomiendo que lean, busquen, averiguen e investiguen. Para el bien de esta bitacora primero vamos a hacer una breve descripcion de algunas cosas fundamentales relacionadas con el modelado por deposicion de material fundido o Fused deposition modeling (FDM).

**Para que sirve: ** Es importante tener espectativas claras y ajustadas de la realidad, si bien hay aplicaciones en medicina, nanotecnologia, gastronomia, arquitectura, etc. Su uso mas comun es el de prototipado rapido (sobre todo con las impresoras hogareñas construidas por hobbistas), si se logra una buena impresion las piezas tienen bastante buen aspecto y son resistentes ( mas o menos segun el material que se utilice para la impresion).

**Que materiales se usan para imprimir:** Hay varios, los mas comunes son PLA y ABS. El primero un compuesto biodegradable con el que se imprime a menor temperatura y es mas delicado. El segundo es un tipo de plastico, no se degrada NUNCA, se funde a mayor temperatura, lo que supone una complejidad extra (nostros arrancamos con este ultimo y no sentimos que fuera una complicacion) aunque su resistencia es mayor. Tmabien hay otro materiales flexibles o reciclados de botella pet, y muchos mas. Si desean incursionar con otros materiales asegurense de de conocer los aspectos relacionados, ejemplo: la toxicidad, temperatura de fusion y demas caracteristicas.

# Experiencias personales

**el Marco:** Elegimos marco de madera, mdf de 0,9 (finalmente era de 0,6). Era bonito, bueno y barato... cuando consultamos a los que "saben" nos dijeron que incluso por las absorcion de las vibraciones podriamos obtener mejores redultados que en uno mas rigido. La diferencia en dinero era bastante y el presupuesto bajo, no se discutio mas.

Si me preguntan si volveria a comprar de madera?No, No volveria a comprarlo.

La verdad no me arrepiento de haberlo comprado en su momento, fue la mejor desicion dadas las condiciones. Lo pintamos y posteriormente tuvimos que atarlo a una base de madera con precintos y cruzarle unas varillas roscadas (arriba y abajo) en las aletas verticales que van hacia atras x que se doblaban x el peso. Claramente la impresora no esta pensada para usar marco de mdf mucho menos de ese grosor... pero esto es Argentina y estamos a costumbrados a estos menesteres... Si hoy tuviese que volver a comparar y me alcanzara el presupuesto compraria de aluminio o acrilico. Si el presupuesto no acompañase, volveria al marco de MDF pero con la precaucion de realizarle las mejoras desde el principio.

**Electronica y Mecanica:**  Con la electronica y la mecánica no hay mucho para elegir, al principiante le recomiendo comprar nuevo y estandard:

* Arduino Mega 2560 (si anda bien puede ser usado ;) 
* RAMPS 1.4.
* Poleas y Correas GT20.
* Motores Nema17 de Alto torque y de 0.9° (los 2 para el eje Z se suelen comprar de bajo torque, no tuvimos problemas con estos ultimos).
* Drivers, si son Pololu mejor, pero a veces no se consiguen. Nostros usamos unos "similares" y por ahora no nos trajeron problemas.
* Endstop, se suelen usar 3, uno para cada eje [XYZ], nosotros conseguimos unos muy cancheros con plaquetita y todo, la verdad es que los comunes que se consiguen en tu casa de electronica amiga sirven sin problema. una posible mejora es agregarle 3 endstop mas, si uno se descuida puede llevar los ejes por fuera del rango de la impresora, pudiendo incurrir en: desde descalibrarla hasta romper partes de plastico (nos ha pasado).
* Resistencia tipo cartucho de 100k y cama caliente de 20x20 son estandard (la cama lleva un vidrio un poco mas chico, no se usa directo por que la cama no es plana y se deforma al calentarse).
* Termistores, preguntarle al vendedor el tipo de termistor, ya que hay varios modelos que sensan distinto la temperatura y hay que declararlo en el Marlin (Programa que se instala en el Arduino), aca recomiendo conseguir otra forma de medir la temperatura para poder validar el buen funcionamiento, en nuestro caso funciono de una pero igual lo validamos con un multimetro con termometro.

**Pantalla LCD con lector de tarjeta:** La verdad es bonito y nos puede evitar tener todo el tiempo conectada la impresora a un PC, pero no es necesario, sobre todo al principio que hay mucha prueba y error, y desde la pc se tiene mas herramientas que despues les comento.

**Varillas varias:** Las varillas rectificadas se pueden rescatar de impresoras viejas si es que las consiguen, y las roscadas se compran en la ferreteria amiga, sino por lo general te venden los kits con todas las varillas asi que si no conseguis las rectificadas moris con un reventa.

**Tornillos Varios:** Mi recomendacion es ir con la lista a la bulonera y comprar todo segun especificaciones de la lista de materiales (y un poco mas tambien, nunca falta el tornillo o la tuerca que sale volando vaya uno a saber donde) aca van a ver un mix de tamaños y estandares, se nota que los muchachos de reprap la armaron con lo que tenian a mano.

**Kit de piezas:**  Basicamente cada uno entiende de forma muy distinta lo que es una buena impresion, y te das cuenta cuando a las piezas se le despegan los filamentos o se quiebran tratando de hacerlas entrar donde van. Tuvimos que comprar 2 juegos de piezas y ambas tuvieron alguna pieza que se partio, incluso de la primer compra reclamamos algunas partes, pero como discutis que no las rompiste por mala manipulacion? En fin, si consiguen un amigo que se las imprima mejor, ofrezcanle comprar sus propio plastico y de paso ya les queda. La impresion de buenas piezas lleva tiempo y quien las quiere vender pretende sacarlas como chorizos. Les recomiendo usar ABS para todas las piezas.

**Fuente de Alimentacion:** La fuente bien puede ser una ATX, no obstante hay que verificar que tenga al menos 20A en la seccion de 12v, nosotros conseguimos una de servidor que entrega 60a, lo que nos evito sorpresas, aqui les recomiendo que si no estan muy duchos en el tema compren directamente una fuente de las recomendadas para la impresora.

**Cables y Conectores Dupont:** Les recomiendo comprar cables de largo acorde a las distancias que van a recorrer y esto solo lo van a saber si presenten la fuenta y la ramps+arduino en distintas posiciones hasta que definan el lugar ideal. intenten cablear por un solo lado y tengan en cuenta la ventilacion de la ramps.

**Hotend:** Como en todo hay varias opciones, de hecho hay 2 o 3 desarollos nacionales, nosotros optamos por el Argento v6 ya que recibimos buenas criticas del Argento con todo el mundo que hablamos y la verdad no nos podemos quejar.

**Plastico:** Elegimos ABS por que somos machos y nos la bancamos, bueno, no... en realidad queriamos piezas mas resistentes ya que todavia no sabiamos muy que posibilidades nos daba la impresora, creo que no nos equivocamos en la seleccion.

**Marlin:** Es el soft que hay que cargarle al arduino y encargado de interpretar el archivo de impresion (GCODE) y dar las instrucciones correctas a los motores para la impresion.

**Calibrar la Impresora:** Una vez pregunte con toda la inocencia "Que es calibrar la impresora" y no tuve una respuesta clara, solo balbuceos... La calibracion es el proceso de ajustar la cantidad de pasos que dan los motores para alcanzar dimensiones en escalas del Milimetro, Centimetro etc, tambien incluye calcular la altura de la cama ideal para que el primer plastico que salga, podemos decir la primera capa, se adhiera al vidrio correctamente. Estos valores hay que cambiarlos en la configuracion del Marlin, por lo que cada ajuste a estos valores que hagamos en nuestra PC como resultados de varias pruebas y mediciones, deben ser transferidas nuevamente al arduino para su ejecucion.

**Software de impresion:** Es un software de apoyo a la impresion que se usa en la pc, los mas conocidos son Cura, Slicer y Pronterface, todos libres y gratuitos, Cura y Pronterface funcionan tambien en Linux. Desde este soft podremos controlar remotamente la impresora, mover los ejex, calentar la cama o el hotend y enviar un archivo para su impresion, tambien permiten cambiar aspectos de la impresion como grueso de cada hilada, velocidad de los motores, Etc. NOTA: Esta informacion ya viene en los archivos .stl o GCODE, pero estos soft nos permiten ir modificando estos valores para encontrar los ideales.

**Prueba y Error:** Impimir es mas prueba y error que ciencia, por lo que les recomiendo que al ir probando solo observen de a un detalle a la vez, por ejemplo si se despega de la cama o si se tapa la boquilla del hotend puede ser la altura de la cama, si se despega de un lado puede ser nivelacion de la cama... Si las hiladas no se pegan bien entre si pueden ser varias cosas: temperatura, calibracion del eje z, no hay sufieciente caudal de plastico, se enfio muy rapido y una infinidad de cosas mas, por lo que ir eliminando de a una la vez es lo mejor.

NO esperen imprimir en la primera, a la impresora hay que conocerla para que imprima bien.

Espero que esta bitacora o guia del principiante les sirva para estar mejor preparados a la hora de decidir comprar los componentes o de armar.

Saludos y que impriman lindo!
