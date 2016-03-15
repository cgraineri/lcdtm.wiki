**# Bitacora**
      La idea a es volcar en esta pagina todas esas cosas que nos complicaron la vida, que nos resultaron utiles, o nos orientaron de alguna forma para acercarnos al fin ultimo, imprimir. Estas experiencias serán presentadas de la forma en que nostrois conocimos la impresora, de forma que sea una inmersion paso a paso en nuestra experiencia con esta impresora, pero contada desde el conocimiento adquirido. 

# Algunos conceptos bien basicos

**Primero lo Primero, Que es que:**  El tema es muy extenso, les recomiendo que lean, busquen, averiguen e investiguen. Para el bien de esta charla vamos a hacer una breve descripcion de algunas cosas fundamentales relacionadas con el modelado deposicion de material fundido o Fused deposition modeling (FDM).

**Para que sirve: ** Es importante tener espectativas claras y ajustadas de la realidad, si bien hay aplicaciones en medicina, nanotecnologia, gastronomia, arquitectura, etc. Su uso mas comun es el de prototipado rapido (sobre todo con las impresoras hogareñas construidas por hobbistas), si se logra una buena impresion las piezas tienen bastante buen aspecto y son resistentes, acorde al material que se utilice para la impresion.

**Que materiales se usan para imprimir:** Hay varios, los mas comunes son PLA y ABS. El primero un compuesto biodegradable, que se imprime a menor temperatura, es mas delicado y se degrada con el tiempo. El segundo es un tipo de plastico, no se degrada NUNCA, se funde a mayor temperatura, lo que supone una complejidad extra (nostros arrancamos con este ultimo y no sentimos que sea mas complicado de manejar) pero su resistencia es mayor a la friccion y traccion. Tmabien hay otro materiales flexibles o reciclados de botella pet, etc. Si desean incursionar con otros materiales asegurense de de conocer los aspectos relacionados a la toxicidad, temperatura de fusion y demas caracteristicas.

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

**Tornillos Varios: **Mi recomendacion es ir con la lista a la bulonera y comprar todo segun especificaciones de la lista de materiales (y un poco mas tambien, nunca falta el tornillo o la tuerca que sale volando vaya uno a saber donde) aca van a ver un mix de tamaños y estandares, se nota que los muchachos de reprap la armaron con lo que tenian a mano.

**Kit de piezas:**  Basicamente cada uno entiende de forma muy distinta lo que es una buena impresion, y te das cuenta cuando a las piezas se le despegan los filamentos o se quiebran tratando de hacerlas entrar donde van. Tuvimos que comprar 2 juegos de piezas y ambas tuvieron alguna pieza que se partio, incluso de la primer compra reclamamos algunas partes, pero como discutis que no las rompiste por mala manipulacion? En fin, si consiguen un amigo que se las imprima mejor, ofrezcanle comprar sus propio plastico y de paso ya les queda. La impresion de buenas piezas lleva tiempo y quien las quiere vender pretende sacarlas como chorizos. Les recomiendo usar ABS para todas las piezas.
