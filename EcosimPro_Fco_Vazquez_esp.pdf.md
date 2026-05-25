# Introduccion al Modelado y Simulacion con EcosimPro

Francisco Vázquez • Jorge Jiménez • Juan Garrido • Antonio Belmonte

PEARSON

EcosimPro

Modelling and Simulation Software

# Introduccion al modelado y simulacion con EcosimPro

813V0

本公司董事会及全体董事保证本公告内容不存在任何虚假记载、误导性陈述或者重大遗漏，并对其内容的真实性、准确性和完整性承担个别及连带责任。

AOCTOUBIB

A

# Introduccion al modelado y simulacion con EcosimPro

Francisco Vázquez

Jorge Jiménez

Juan Garrido

Antonio Belmonte

Universidad de Córdoba

Área de Ingeniería de sistemas y Automática

Prentice Hall

es un sello editorial de

PEARSON

Datas de catalogación bibliográfica

# Introduccion al modelado y la simulacion con EcosimPro

Francisco Vázquez, Jorge Jiménez, Juan Garrido y Antonio Belmonte

PEARSON EDUCACION, S. A., Madrid, 2010

ISBN: 978-84-8322-681-0

Materia: 004.4 Software

Formato: $195 \times 250 \mathrm{~mm}$

Páginas: 272

Todoosdedechosherservados.

Queda probidba, salvo exception prevista en la ley, qualier forma de reproduccion, distribucion, comunicacion publica y transformacion de esta obra sin contear con autorizacion de los titules de propidad intelectual. La infracion de los derechos mentionados peut ser constitutiva de delito contra la propidad intelectual (arts. 270 y sgs. Codigo Penal).

# De esta edition:

© 2010 PEARSON EDUCACION, S.A.

Ribera del Loira, 28

28042 Madrid (Espana)

ISBN:978-84-8322-681-0

Deposito Legal: M. 20.787-2010

Este libro fue escrito bajo contrato para Empresarios Agrupados Internacional S.A., una compañero privada propietaria de EcosimPro, una herramienta para el modelado de sistemas dinamicos.

Este libro fue preparado por un equipo de investigacion (PRINIA, TEP226) perteneciente a la Universidad de Cordoba, Espana.

# Equipo editorial:

Editor: Jesús Domínguez

Tecnico editorial: Susana Canedo

# Equipo de produccion:

Director: Jose A. Clares

Tecnico: Tini Cardoso

Cubierta: Equipo de diseño de Pearson Educación, S.A.

Composicion: COPIBOOK, S.L.

Impreso por: Lavel, S.A.

Nota sobre enlaces a páginas web ajenas: Este libro pueda incluir enlaces a sitios web gestionados por terceros y ajenos a PEARSON EDUCACION, S.A. que se incluyen solo con finalidad informativa. PEARSON EDUCACION, S.A. no asume nunca tipo de responsabilidad por los días y perjuicios derivados del uso de los datos personales que pueda hacer un tercero encargado del mantenimiento de las páginas web ajenas a PEARSON EDUCACION, S.A. y delFunciamento, accesibilityo mantenimiento de los situos web no gestionados por PEARSON EDUCACION, S.A. Las referencias se proportionscen en el estado en que se encontrartran en el momento de publicacion sin garantias, expresas o implicitas, sobre la informacion que se proportionscione enellas.

Impreso en Espana - Printed in Spain

# Contenido

PROLOGO IX

AGRADECIMIENTOS XI

CAPITULO 1 EcosimPro y los lenguajes de MOO. 1

1.1 Introduccion. 1   
1.2Tipos de modelos 7   
1.3 Lenguajes de modelado orientado a objetos (MOO) 11

1.3.1 Alquos conceptos de modelado orientados a objetos. 13

1.4 Cmo descargarse EcosimPro y los ejemplos del libro . 20

CAPITULO 2 Primeros pasos con EcosimPro 21

2.1 Sistema de primer orden 21   
2.2 Tiro parabólico 35   
2.3 Oscilador de Van der Pol 43   
2.4 Pelota rebotando 47   
2.5 Sistema mecanico 52   
2.6 Calefactor. 57   
2.7 Ciclistas 60   
2.8 Dinamica de povlaciones 64   
2.9 Deposito. 66   
2.10Diodo 74

CAPITULO 3 Construccion de librarias 79

3.1 Introduccion. 79   
3.2 Creación de una libría electrica 79

3.2.1 Análisis 80   
3.2.2 Creación de terminales: clase Port 82   
3.2.3 Creando la libreria MY_ELECTRIC_LIB 83   
3.2.4 Creación de los componentes 84   
3.2.5 Componente resistencia 85   
3.2.6 Componentes condensador e inductor 87

3.2.7 Componente fuente de tension 88   
3.2.8 Componente fuente de corriente constante 90   
3.2.9 Componente tierra 91   
3.2.10 Refinamento de los componentes 91   
3.2.11 Construccion de un circuito a partir de los componentes 94   
3.2.12 Cmo asociar iconos a los componentes 97   
3.2.13 Construccion de un circuito de forma grifica 102   
3.2.14 Control de versiones de la librezza 106

3.3 Creación de una libría mecnática 107

3.3.1 Análisis de los componentes 107   
3.3.2 Implementación en EcosimPro 108   
3.3.3Diseño de los iconos para la liberia mecanica 113   
3.3.4 Simulación de un movimiento armónico simple 113   
3.3.5 Simulación con Rozimiento viscoso 114

CAPITULO 4 Librerias de EcosimPro. 115

4.1 Introduccion. 115   
4.2 Configuración inicial del entorno. 116   
4.3 Librería de control. 119

4.3.1 Puerto y componentes 119   
4.3.2 Ejemplos 119

4.4 Libreria mecaica 146

4.4.1 Puerto y componentes 146   
4.4.2 Ejemplos 147

4.5 LibreríaTERMICA 159

4.5.1 Puerto y componentes. 159   
4.5.2 Ejemplo. 160

4.6 Librería electrica 163

4.6.1 Puerto y componentes. 163   
4.6.2 Ejemplos 164

CAPITULO 5 Treatmento matematico del modelo. 173

5.1Tratimiento de ecuaciones en EcosimPro 173

5.1.1 Generación automática de ecuaciones 173   
5.2 Asignacion de la causidad. 183   
5.2.1 Ejemplo preliminar. 183   
5.2.2 Asignacion de causidad en EcosimPro 186

5.3 Lazos algebraicos 193   
5.3.1 Lazos lineales 193   
5.3.2 Lazos no lineales 195   
5.3.3 SeLECTION devariables de tearing o algebras 196   
5.4 Sistemas singulares 199

5.4.1IIndice de un systema 200   
5.4.2 Algorithm de Pantelides 200   
5.4.3 Sistemas de alto indices 203   
5.4.4 Ejemplo del pendulo en cartesianas 205

5.5Tratamente de eventos 211   
5.6 Metodos numéricos. 213

5.6.1 Resolucion de sistemas lineales:metodo LU. 214   
5.6.2 Resolucion de sistemas no lineales:metodo de Newton. 216

5.7 Métodos de integrazione en EcosimPro 219

5.7.1 Métodos de Runge-Kutta. 220   
5.7.2 Meteo DASSL 225

# CAPITULO 6 Conexión con除外 software 227

6.1 Introduccion 227   
6.2 Aplicaciones DECK 227   
6.3 Conexión con C++ 232   
6.4 Conexión con Microsoft Excel. 238   
6.5 Conexión con Microsoft Visual Basic 240   
6.6 Conexión con Matlab/Simulink 247

# Glosario 253

# Referencias 255

# I ndice 257

![](images/1c733050754940d12670f96ea11228dde840a0dfac63cb1e72600527416aa1bf.jpg)

# Prólogo

Todoos que hemos contribuido al desarrollo de EcosimPro nos congratulamos de ver en el mercado editorial un libro introduccorio al uso de esta herramienta de simulacion. Cuando se nos planteo la posibididad de collaborar con la edicion de este libro no lo dudas, pensamos que pueda poder a muchas personas interesadas por el mundo de la simulacion y que no enquirytran literatura adecuada que trate de un modo tan especifico este tema tan apasionante.

Hoy en día ya nadie pone en duda la calidad de la simulación para el diseño y descrirrollo de新品os productos. Se ha convertido en una技术水平 fundamental en muchas disciplinas para melhorar los diseños, acortar los tiempos de descarrollo y pruebas y, por supuesto, reducir los costes. Campos de本次活动ales como el aeroespacial, la automocion, la industria de proceso, química, energia, etc., llevan uso技术和 diseñas de simulación muchos años y hoy son herramrientas BASicas para cadaquier nuevo diseño.

La disciplina de la simulación continua y discrete ha evolución mucho durante los ultimos años y hoy existen herramrientas de simulación, queigungén una versitatidad y una potencia, que haceelinesanos eran impensables. Permiten modelar sistemas con un grado de precisionmuy alto, lo que unido al incremento de la potencia de los ordinadores actuales, hacer que se pueda hacer "diseno virtual" de productos y sistemas complejos antes de fabricarlos. Estoenpermite plantearvariasalternativasdediseno y posteriormente elegir lamás adecuada,lo que supone un salto importante respecto a las prácticas previas.

EcosimPro se enmarca dentro del area de las herramrientas de simulación 1D (una dimisión), es decide es valida para modelar sistemas en los que la geometría se ha simplificado y los componentes se intercambian flujos en 1D (por exemple un fluido, una corriente electrica, un par mecánico, una mezcla química, una Signals de control, etc.). Permite modelarrialquier tipo de sistemas representable por ecuaciones algebraico-diferenciales (DAE) y eventos discretos.

EcosimPro es del tipo de herramrientas de simulación que se denomina no-causal. Cuando se modelan los componentes no se exige al modelador queonga en el order de calco de las variables en las ecuaciones (tal como se hace en lenguajes tipo imperativo como FORTRAN o C), sino que se usa programacion declarativa. Asi, la herramienta transforma symbolicamente las ecuaciones para ajustarse al uso que se desea hacer del modelo. Es decir el mesmo modelado sirve para hacer multitude estudios de simulacion.

El libro queAquise presenta estábasado en los apuntes de clase que el profesor Francisco Vazquez y sus colegas de la Universidad de Cordoba han preparado paraenserar simulacionasus alumnos durante los ultimosanos.Creemos quepuedeser un Buen libro para ser uso en las universidades paraenserar esta disciplina y también servir como libro introductorio para 用户os de EcosimPro en el mundo empressarial.

Es importante decir que no todos los usuario de EcosimPro deben tener el mismonivel de conocimientos de la herramipta, ya que este pueda ser variable en funcional del tipo de uso que se quiera efectuar. Los usuario que llamanos de nivel 1 son los que necessitan un conocimiento muy amplio del lenguaje de modelado y la disciplina en la que工作的an,los de nivel 2 son los que modelan nuevo componentes basandose en liberrias y hechas y robustas.Los de navel 3 ya usesan modelos matematicos cerrados y se dedican arealizar multiples tips de calculos (estacionarios, transitorios, optimizacion, etc.).Por ultimo los de navel 4 son los que no necessitan ningun conocimiento de EcosimPro y usesan los modelos desdeothers entornos como ExcelMatlab,etc.y no necessitan ni tener instalado el producto.

Para hacer un mejor seguiniento del libro recomendamos la descarga de la version gratuite de EcosimPro de nuestra web www.ecosimpro.com y de los ejemplos del libro para querialquier alumno o persona interesadacoulda seguirlos con detalle y plantar modificaciones a los modelos. Este sera sin duda un ejercicio muyutil para tenerlas amplias posibilidades que ofrece la simulacion continua-discreta.

Esperamos que este libro sea de uso para cadaquier persona interesada en el mundo de la simulacion y pueda aportarle uno conocimientos que le permitan utiliser en su trabajo, estudio, etc.

PEDRO COBAS HERRERO,

Jefe del Equipo de Desarrollo de EcosimPro, Empresarios Agrupados Internacional, S.A.

Madrid,marca de 2010

# Agradecimientos

Los autores queremos agradecer a Empresarios Agrupados Internacional por su apoyo en la 创建ación de este libro. Creemos que este mundo de la simulación es una disciplina apasiónante que cada vez tiene más aplicaciones. Damos las gracias por la revisión de este libro a las siguientes personas: Pedro Cobas, Angel Barrasa, Fernando Carbonero, Almadena Rueda, Fernando Rodríguez-Lucas, Juan Carlos Arroyo, Bernardo de Blas, Antonio Rivero y Cristina Fernández y porultimate a las personas que han preparado la version inglesia Gillian Hodges, John Nelson y Grant Bracey.

FRANCISCO VAZQUEZ,

Responsible del equipo PRINIA de la Universidad de Cordoba

![](images/db40374484680c8ee3220424bf6c63bd303d4814ccb4922b672a8bd4ed7908b9.jpg)

# EcosimPro y los lenguajes de MOO

Capitulo

1

1.1

# Introduccion

En este libro se va a ilustrar mediante ejentes como modelar y similar sistemas emploando la metodología de Modelado Orientado a Objetos (MOO) mediante la herramienta EcosimPro. El concepto sistemas tiene multíples acepeciones,尤其是在 elcontexto de este libro se va a utiliser para denomar un objecto o una colección de objetivos cuyas propiedades se quieren estudio, con la finalidad de utiliser para análisis, Diseño, control, mejor de su rendimiento y/o de su conocimiento, etc. Con esta definición tan amplía, la mayoría de los objetivos, o colecciones de ellos, en是我国 entorno serian sistemas: una povlación de individuos que compiten por la comida, una pelota rebootando, un circuito electrico, un intercambiador de calor, dos depuestos acoplados, etc.

La mayoría de las propiedades de los sistemas sólo peut inflerse mediante la experimentación, que además permitirá responder a preguntas sobre el comportamiento dinámico y esta: de los mismos. La anterior definición de sistemas conduce a la delTERMino experimento:

Un experimento es el proceso de extraer datos de un sistemas mediante excitacion de sus entradas.

Por lo tanto, experimentar con un sistema consiste en aplicar un Conjunto de conditiones externas a sus entradas y observar la reacion que estas producen en sus salidas. Sin embargo, no siempre es possible realizar experimentos con sistemas reales, por diversos motivos, por lo que hay que recurrir a otheras tecnicas. Con el fin de poder evitar algunos de这些东西 problemas, se recurre al modelado. Por modelado se entende el estudio de los mecanismos internos de los sistemas, que

se obtiene mediante la utilizacion de leyes fisicas y sus relaciones. A partir de las definiciones previas de sistemas y experimento, se可以选择 definir ahora lo que significa el termino Modelo:

Un Modelo (M) para un sistema (S) y un experimento (E) es todo a lo que pueda aplicarse E para Obtener respuestos de S.

Como puede verse, la anterior definencia no implica que un modeloonga que codificarse necessariamente en un ordinador, excepte en este libro sera la forma habitual en la que apareceran los modelos.

Por othera parte, la simulacion es el proceso por el que el conocimiento del comportamento de un systemafisico es obtenido a partir de la observacion de la conducta de un modelo que lo representa. Teniendo en cuesta las definiriones anteriores, se peut decir que:

Una simulación es un experimento (E) realizado sobre un modelo (M).

Al igual que anteriormente, esta definacion no implica que la simulacion se lleve a cabo necessariamente mediante una computadora (ejentes de thison un tinel de viento o una maqueta de madera de un barco), aunque seran este subconjunto de simulaciones (las simulaciones matemáticas) las unicas que se trataran en las seguiente lines. Debe quedar clara la separacion existente entre los conceptos de simulacion y de modelado, tratados como si fuesen un solo concepto en el lenguaje profano. La simulacion es una forma bajo costosa y segura de experimentar con el systema, pero@cuyos resultados dependen de la bondad del modelo, es decir, de su dominio de validez, que indica el conjunto de experimentos para los que el modelo es uil. Se vera posterioriamente que EcosimPro hace uso perfectamente de thiseparacion de conceptos.

El uso de Telecoms de modelado y simulación可能导致 para comprobar y optimizar el Diseño de un sistema antes de su construction, poder aatar costosos erros de diseño, garantizar la calidad, augmentar la calidad, reducir el COST del producto, etc. Ejemplós cotidianos de areas de aplicacion son:

- Técnica e ingeniería: Diseño de coches, diseño de aviones,通讯aciones, energia, procesos químicos, procesos productivos, control, robotica, CAD, diagnósticos de fallos, electrónica, etc.   
- Ciencia: procesos biológicos,creamiento cellular,istema nervioso, evolución de los medicamentos en el organismo, propaganda y control de infermedades, física de la atmósfera, astronomía, hidrodinámica, etc.   
- Humanidades y ciencias sociales: economía, agricultura y alimentación, recursos naturales, banca,的政治a, dinámica deipelaciones, procesos de aprendizaje, movimientos migratorios, comportamento humano, etc.

Una caracterizacion de la confianza de la simulacion seuede representar mediante una espicie de arco iris (de Karplus) como el de la Figura 1.1.En el se muestran varias de las aplicaciones del modelado y simulacion de sistemas.Las areas mas oscuras indicaran los sistemas mas dificiles de modelar.Otras areas de conocimiento que no se representan,como termologia, hidrulica neumatica, etc.,estarian entre los sistemas mecancicos y los quimicos.

A lo长大o de los siguientes capitulos se describirán algunos ejemplos de modelado y simulación con sistemas de los différents ambitos mostrados en el arco iris anterior. Lógica-mente, se elegirán ejemplos de la derecha del arco iris.

![](images/c3a91be54f34bca05953aa6228f32892bf1e038b4295353e59071b5c078b3048.jpg)  
Figura 1.1   
Arco iris de Karplus.

A continuación se indica了一些 situaciones en las que el modelado y la simulación son herramrientas muy útiles para resolver problemas en ciencia e ingeniería:

- El sistemas fisico no está disponible. La simulación se realiza para determinar si se debe construir un sistemas proyectado.Esta aplicación se usa是多么 en ingeniería: Diseño de circuitos electrónicos, motores,estructuras,etc.

![](images/4952046f9ea2060c2bb2a0f948e8bd90c8c5a301dea50a157e39d45a9fe5acf6.jpg)  
Figura 1.2   
Circuito caotico con diodo tipo Chua, simulado con EcosimPro.

![](images/5b99f64b4e2e67b31b0e4852fe4accf1bba687ac745d287b8cb1b46dfd5c7414.jpg)

- El experimento puede ser peligrosso como, por exemple, los技术水平ados a cabo en el pilotaje de prototipos de aviones, cohetes, etc.

Dinamicas peligrosas (fotos cortesia de es.wikipedia.org).

![](images/9e00d8840e69a490cba0d1a6f14082cc435724397d25e718a1c7b0d7c872ec95.jpg)  
Figura 1.3

![](images/8f1df5e5b0df28450ee254688c85027f67fd21810eac3c835317b020595957f4.jpg)  
Planta de tratamiento de aguas.  
La Golondrina (Córdoba, España).

- El COSTE de la experimentación es muy alto, ya sea por el alto coste de los equipos de medicación o porque, simplemente, el sistemas no pueda detenerse, como el caso de las plantas energéticas, las de tratimiento de aguas, los procesos biológicos, etc.

Figura 1.4

Figura 1.5   
![](images/e84b79b6f2c10a8dc2085abbed6ac898c23aef362bdac052b0ca7039bd26450b.jpg)  
Modelo de la planta de tratamiento de aguas de La Golondrina (Córdoba, España) realizado con EcosimPro.

![](images/8a200833d09efc66b9f66b0ef937d8344a5be32498ac014afd9fd1d72f738cb3.jpg)

- Las constantes de tiempo del sistema son incompatibles con las del experimentador. Mediente simulación se pueda acelerar (proceso astrónomicos) o retardar (explosiones) los experimentos según convenga.

![](images/3be7321a264184bb2417222544400981613b33c91ca9c3c9e13d6aac65033254.jpg)

![](images/3213972313482132f0aec955327264a4b9d23772a8c1c5630f0853ece8ea53dd.jpg)  
Figura 1.6

Dinamicas  
muy rapiadas  
(combustiones) o  
muy lentas (dinamicas  
astronomicas).  
Imagenes de  
es.wikipedia.org.

- Las variables de control, variables de estado o parámetros del sistema puede no ser accesibles. En这些东西 la simulación permite acceder a todas las variables que tiene en cuenta del modelos, incluo榜首 del rango admissible por el sistemas fisico.   
- Otras razones peuvent ser la supresión de las perturbaciones, inevitables en los sistemas reales, la supresión de efectos de segundoorden, como no linealidades, etc. En这些东西 las simulación permite aislar los efectos particulares y tener una mejor comprensión del sistema.

Un exemple de modelado de sistemas reales en EcosimPro es la simulacion de la sonda lunar SMART-1, el primer vehiculo espacial europeo que empleo un systema primario de propulsion electrica (EPS). En la asigniente figura se muestra un esquema de los componentes reales que forman este proceso: propulsor,unidad de procesamento de energia, panel de control de presion y tanque de Xenon.

![](images/6969195ee795d1761df8aea37174154c2762c14a6f6050a01c35c12ba635b1ed.jpg)  
Figura 1.7

Principales   
components del   
sistema de propulsion   
elctrica del   
SMART-1.

La representation de este sistemas en EcosimPro es la asigniente:

Programa de simulación del EPS que incluye el Modelo de funciona el modelo de configuracion de la unidad de control de presión asi como它们 componentes de EcosimPro.

![](images/90b62c3ed32303230cb6316b79f2865047949f6040ff0a5584f47144aa3e49f9.jpg)  
Figura 1.8

La?siguiente figura muestra el comportamento delsystema:

Resultados de la simulación del SMART-1

![](images/af5ef3fa23d2a446e1d1026225fb6d9ea8085648dc1a8bb32fe8916bff0a197f.jpg)  
Figura 1.9

# 1.2

# Tipos de modelos

La mayor parte de este libro trata de como construir modelos de sistemas fisicos reales mediante EcosimPro. Antes de empezar la construccion de un modelo hay que recurrir a una de las dos fuentes de conocimiento de las propiedades de los sistemas. Una es la recopilacion de la experiencia de los expertos y de la literatura del area en cuestion. La othera fuente es el sistema en si mesmo. Observaciones del Sistema y experimentos con el son la base de todas las descripiones de sus propiedades. Por tanto, existen dos principios basics y bastardate differsentes para la construccion de modelos:

- Modelado fisico: consiste en descriminer el sistema en subsistemas con propiedades conocidas. Para sistemas技术和icos se utilizean las leyes naturales que los describen, obtenidas de la experiencia y de la literatura del area en cuestion, teniendo que introducir, en muchas occasions, hipotesis que los simplificen. Como caracteristicasfundamentales de los modelos obtenidos de esta forma se puedaunar amplio dominio de validez, la posibidad de incorporacion de los mecanismos basicos defuncionamento, la dificultad de su obtencion y la necessities de la experiencia y el conocimiento de los sistemas bajo estudio. La mayor de los ejemplos de los siguientes capitulos se basan en esta fuente de obtencion de modelos.   
- Identificacion: el(other principio Basics) consiste en using las observaciones de los sistemas para促成firar las propiedades del modelo a las del systema. En general se usa como complemento del método anterior. Entre sus caractéristicas generales se encontrarlas siguiencias:general normalmente modelos lineales,no se hace hipotesis previas, no seienen en cuenta los mecanismos internos del systema y se basan solamente en datos experimentales de entrada-salida (el systema es considerado una caja negra).

![](images/9d117b7bfe272cd383961e89b19a88e3ed2d1b2bb6b6b3c03e018ba020535f39.jpg)  
Figura 1.10 Identificacion de un intercambiador de calor.

Se pueda establercer distinctos criterios a la hora de clasificar los differentes temas de modelos matemáticos. Sin embargo, el criterio de clasificacion másutil, para los fines que persigue este libro, es el que distinguue las quatre categorias siguientes:

1) Modelos de tiempo continuo: la Figura 1.11 muestra como una variable cambia a lo largo del tiempo en un modelo de tiempo continuo.

![](images/095e5e5d218b4aa8e1ba4de8385a235b82aa78811cee040f68a071bc01b1b65d.jpg)  
Figura 1.11 Respecta de un Modelo en tiempo continuo.

Los modelos de tiempo continuo se caracterizan porque en intervalos finitos de tiempo, las variables de estado cambian sus valores infinitas vezes.

De esta forma,los modelos de este tipo está representados por conjuntos de ecuaciones diferencias. De entre los modelos de tiempo continuo se pueda distinguir dos categorías distinctas:

- Modelos de parámetros concentrados. Están descriños por ecuaciones diferenciales ordinarias (EDO u ODE, según acrónimo del castellano o del ingles), en general de la forma

$$
x ^ {\prime} = f (x, u, t) \tag {1.1}
$$

y con el caso especial para sistemas lineales de

$$
x ^ {\prime} = A x + B u \tag {1.2}
$$

o también mediante ecuaciones diferenciales algebraicas (EDA o DAE)

$$
f (x, x ^ {\prime}, u, t) = 0 \tag {1.3}
$$

$$
g (x, u, t) = 0
$$

- Modelos de parámetros distribuidos. Están descriiros por ecuaciones en derivadas parcerales (EDP) tales como la ecuación de difusión

$$
\frac {\partial u}{\partial t} = \sigma \cdot \frac {\partial^ {2} u}{\partial x ^ {2}} \tag {1.4}
$$

2) Modelos de tiempo discreto: la Figura 1.12 muestra la trayectoria exhibida por un modelo de tiempo discreto.

Figura 1.12   
![](images/aea4343c4bc8661e9189b379d1215e15eec97cd9406cdfabbe64884d6081c86f.jpg)  
Respuesta de un modelo en tiempo discreto.

Los modelos de tiempo discreto se caracterizan porque las variables sólo peuvent estar determinados instantes de tiempo.

En these modelos, por tanto, el eje temporal se discretiza. Se representan comúnmente por ecuaciones en diferencias (EDif), al menos cuando la discretización está espaciada de forma equidistante, tales como la",[6]

$$
x _ {k + 1} = f \left(x _ {k}, u _ {k}, t _ {k}\right) \tag {1.5}
$$

Los modelos de tiempo discrete se utilizean frecuentemente en ingeniería, sobre todo en sistemas controlados por computadora. Si una computadora se usa en unazo de control, esteultimate no pueda llavearse a cabo de forma continua,porque la generacion de la senal de control precisea de un tiempo determinado.De esta forma se discretiza el eje temporal, normalmente en intervalos equidistantes. Si este método se utilizes para controlar un sistema que es por si mismono continuo (como esnormally el caso) se habla de sistemas de control muestreados.

Los modelos de tiempo discreto peuvent ser también versiones discretizadas de sistemas continuos. Este es un hecho bastantecomings. Por exemple, si se discretiza el eje temporal de un modelo en el espacio de variables de estado de la Ecuacion (1.1) con un intervalo de discretizacion $\Delta t$ ,la derivada del estado sera

$$
\frac {x _ {k + 1} - x _ {k}}{t} \approx f \left(x _ {k}, u _ {k}, t _ {k}\right)
$$

o también

$$
x _ {k + 1} = x _ {k} + \Delta t \times f \left(x _ {k}, u _ {k}, t _ {k}\right) \tag {1.6}
$$

que proporcióna un modelo discreto. De hecho cuando se utilizes un ordinador para simular un modelos continuo,realmente se Tiene que discretizar el eje de los tiempos para evaporar el problema de los infinitos转型发展es antes comentados.

3) Modelos@cualitativos: son, en realizad, modelos discretos, excepte con la discretization del eje temporal no necessariamente equidiste. La Figura 1.13 muestra una trayectoria seguda por un Modelo de esta categorie.

Respuesta de un modelo qualitativo.

Figura 1.13   
![](images/624c2146631e0a08fe83eacbde7aba48927d0d3616c863a15d1181b8daa25f38.jpg)  
Respuesta de un Modelo de eventos discretos.

4) Modelos de sucesos o eventos discretos: en este, tanto el eje temporal como el eje de estado son continuos, pero differen de los modelos de tiempo continuo en que solo可以选择 occurrir un numero finito dechangios. La?siga figura muestra una trayectoria típica.

![](images/bb2eeec294248a6d34a7975523cc98401873f35f0eb803bb7438daf1fb3d8043.jpg)  
Figura 1.14

Dentro de este tipo se incluyen los modelos de colas de cajas en grandes almacenes, determinados procesos de fabricacion, la llegada de los coches a un peaje, etc. Este tipo de modelosrequiree de grandes dosis de matematica estadistica.

En capités posteriores se describirán modelos hibridos que incluyen comportimientos mixtos, ya que incluyen una parte continua,另外一个 discreta, y además, sus variablesmighten携带 ante determinados eventos.

# 1.3 Lenguajes de modelado orientado a objetos (MOO)

Los lenguajes de simulación han evolución desde la emulación de las calculadoras analógicas hacía la simulación digital, que dio comienzo con la resolución numérica de conjuntos de ecuaciones diferenciales (EDO), como los de la Ecuación (1.1). La mayoría de los-algoritmos de integrazione numérica se diseñaron para resolver este tipo de problema de variables de estado.

Posteriormente se reconoció que laquia ecuación podía reaparecer en varias ecuaciones de estado, y que sería más eficiente, desde un punto de vista comptacional,reassignar estas expresiones a variables (algebraicas) auxiliares. De esta forma,los modelos envariables de estado.tomaron una nuevo forma:

$$
x ^ {\prime} = f (x, z, u, t) \tag {1.7}
$$

$$
z = g (x, z, u, t)
$$

siendo $z$ el Conjunto de variables auxiliares que implicaban una restricción adicional. A este Conjunto se les denomina EDA en español o DAE en ingles, definidas en el apartado anterior.

Además, se dotó a algunos lenguajes de “ordenadores de ecuaciones” que permitiar al usuarioyardsar el Conjunto de ecuaciones en una secuencia arbitraria. Esto dio bajo un evolución de los enteros de simulación que trataron de incluir cierta “inteligencia” de forma que se evitara tener que书写ir el modelos con unconjunto de ecuaciones con la causality asignada de antemano, y de forma que dichas ecuaciones sean lo más parecidas possible al planteamiento natural del problema. De esta forma surgió el paradigmal Modelado Orientado a Objetos (MOO).Esta metodología se apoyo, como se verá en el Capitulo 5, en avances dedietentes materiales: el tratamiento simbólico de ecuaciones, la resolved numérica de DAE y, como no, en el desarrollo de los lenguajes de programación orientados a objetivos.

El concepto del modelado orientado a objetos (MOO) es relativamente reciente, surgindo practically en la &, de los noventa. Las ventajas de utiliser esta metodología en la programación clásica para resolver problemas de media y alta Complejidad está más que demostradas, como se tratará de justificar en capítulos posteriores,一向que paraarlo se elegirán ejemplos de muy baja Complejidad. En estas páginas se comentarán las caracteristicas comunes de这些东西 ejemplos, particularizadas en una de las herramrientas de programación orientada a objetos.Esta herramienta se llama EcosimPro y ha sido desarrollada por la Empresa Empresarios Agrupados Internacional S.A.

Los entornos orientados a objetivos presentan ciertas caracteristicas propias, debidas a sufresh filosofía de trabajo que se resumen a continuación, con análisis de la Figura 1.15.

En primer lugar, los MOO han heredado las caracteristicas propias de los lenguajes de programación orientados a objetos (POO), en los cuales se basan, de forma que ha impuesto unaresha visión en la creación de modelos, con una sintaxis que les permite ser mas estructurados,másflexibles,estarbasados en los principios de parametrizacion,reutilizacion, instanciación, encapsulacion...A estaresha sinitaxis se le dediaré al Capitulo 2,donde se incidiré enaquellos+puntosque diferencian este tipo de entornos de losdemás.

Diagrama de bloques del proceso de MOO.

![](images/488ba753e830f3fda81730a654034c62d4fbce3dff0d660d935a193f5d40b229.jpg)  
Figura 1.15

Una vez escrito un modelo, utilizing componentesAFPs, de librerias de texto, de librarias Graficas, heredando propiedades de othera implementationos, o de qualquera de las posibilidades que se comitant en el apartado citado en el punto anterior, es necessario obtener un Conjunto de ecuaciones que representen la dinamica del systema. En el Capitulo 2 se describirá la realizacion de modelos (componentes) basicos, en el 3 la creacion de librarias de componentes y en el 4 la realizacion de las librarias existentes.

Una vez obtenido dicho Conjunto de ecuaciones, esnecessary disponible las de una forma secuencial, ya que de esta forma trabajaequalquier entorno de simulacion.De esta forma, hay que definir en queorden se建立起cen las differentes ecuaciones,que incognita se va a despejar de cada una, como se resuelven los posibles lazos algebraicos, etc. Toda esta casaistica se revisa en el本身就是 Capitulo 5, que aborda el tratamiento del modelo, desde su extracion desde la sintaxis del languaje de modelado,hasta su preparacion para ser executado en un software de simulacion (EcosimPro lo incluye bajo del propio entorno de MOO). A este tratamiento,se le denomina generacion de una particion.

Las anteriores seront, en general, un conjunto de ecuaciones diferenciales ordinarias, jusqu'à con una série de ecuaciones algebraicas, que implican restricciones y relaciones entre variables. Estasrequireen de métodos matemáticos de simulación especialies, que se irán viendo a lo largo del Capitulo 5. Con这些东西 métodos se executará cada uno de los experimentos que se realizen con el modelo obtenido en los pasos previos.

TodoosotrosApartados en los que se descompone laarea de modelado y simulacion en un entorno de MOO no son independientes, por lo que se aclararacomo cada una de ellosdebe resolver la problemática propia y ademas "preparrer el terreno"para resolver problemas de fases posteriores.

La simulación y el modelado orientados a objetos proporciónan las suficientes caractéristicas para augmentar la Complejidad (encapsulation), habilan la reutilización de modelos (herencia y aggregación), y permiten crear modelos independentes que Sean fáciles de tener. El descrollo modular permite a un sistemaser modelado desde abajo hacer arriba, es decir, programando primero los componentes más.baidu para,a partir de ellos,ir desarrollandoothersmás complejos.Las librariasbasicasde componentessepuden combinarpara 创建 componentesa cada vez mas complejos utilizingdo dos métodos:

- Extension por herencia, a partir de componentes existentes.   
- Instanciación y connexion de componentes existentes.

Estas ideas se aplican para create componentes que representen un sistemas completo. Los componentes intermedios peuvent ser también simulados. Esto reduce ampliamente los tiempos de mantenimiento y dolorro.

# 1.3.1 Algunos conceptos de modelado orientado a objetos

Uno de los objetivos del modelado es encapsular la Complejidad. Consiste en分开ar los aspectos externos de los objetivos, a los cuales peuvent acceder及其他los objetivos, de los detailles internos de la implementacion del mesmo, que queden ocultos a los demas. Por exemple, un ingeniero可以选择 modelar un problema que consista en cientos de ecuaciones. Aparte el Modelo funcione perfectamente, sera probablemente dificil de seguir y comprehend, e imposible de reutilizar para resolver problemas similares. El MOO (modelado orientado a objetivos) hace mas fácil laarea del modelador grazias a la capacité de abstracion y encapsulacion de datos y comportimientos. Sus elementos principales son los componentes y las librarias. Estas encapsulan todos los elementos implicados en una disciplina particular, yuen ser realizadas por other librarias. Entre la terminologia habitual referida a los componentes se encuentra la asigniente:

Una vez o componente (estas dos son las expresiones realizadas commonmente en la sintaxis de los differentes lenguajés de MOO) es una descripción teórica de unaestructura y un comportamento de un componente fisico. Sus ecuaciones dinámicas (en el caso de que existan) y sus eventos discretos (si los hay) son incluidos en esta descripción. Los parámetros, puertos y datos constituyen la parte Pública, visible, de un componente. Las variables locales, su topología interna, la inicialización, la parte continua y discreta constituyen la parte privada de un componente. A esta parte privada pueda accederse desde un experimento, pero no desde(other componente.

Un objeto es una instanciación de un componente. Se caracteriza por un nombre únicos (no pueda haber dos instalencias con el mismo nombre en el mismo ambito), por algunos atributos (parámetros, puertos y variables) y por un comportimiento.

Un componente abstracto esaquel que no tiene significado real y se usa solo para unir un Conjunto de variables, ecuaciones y eventos discretos, que pueda ser heredados porothers.Ofrecen la ventaja de simplificar los componentes hijosutilizando un@cdogo ya verificado.En general seran componentes que no tienen instancia directas, pero@cuyos componentes hijos s las poseen.

La interfaz de un componente está compuesta por los puertos, o conexiones, los parámetros y los datos. Estos elementos son únicos y son visibles desde fuera, reforzando, de estaforma,la idea de la encapsulacion y favoreciendo la reutilizacion de los componentes. Los componentes se connectan a trovés de sus puertos. La definacion de un puerto incluye las variables de connexion y sus comportimientos y restricciones cuando se connectan a mas de un puerto.Definiendo el comportamento de los puertos, el systema es capaz de insertar automatistically varias ecuaciones de connexion, de forma que el usuario noonga que preocuparse de ellas. Para anadir un nuevo componente, el modelador solo tiene que preocuparse del comportamento interno de los componentes, pero no de las ecuaciones de connexion.

La herencia es lo que le da a los lenguajes de modelado orientado a bloques su capacité para partir interfaces y comportimientos. En todos los Campos de la simulación, cuando se disparrollan many components, pueda observarse que la mayoría comparte bastard de su comportamento dinámico. Los lenguajes de MOO peuvent reunir datos y ecuaciones comunes en uno componentes padres, que serán heridas por los componentes hijos. Esto permitte la 创建ion de librerías basadas en componentes padres con unorden de complejidad creciente. Un componente nuevo, el hijo, bajo en otro, su padre, incluirá los datos y los comportimientos dinámicos de este. En los siguientes capítulos se verán various ejemplos típicos.

La herencia es un mecanismo de compartmentación de información entre componentes (o classes) mediante la especialización. Un componente A pueda definirse como un subcomponente del componente B, bidiendose que B es un supercomponente de A. El hijo hereda todos los atributos definidos en su supercomponente, con lo cual pueda considerarse como un refinimiento o especialización del concepto general definido en su supercomponente, al cuales se leañaden新品as caracteristicas propias del subcomponente.

Generalmente, los lenguajes de MOO consideran que si los values de los atributos de un componente entran en contradicción con los heredados de su supercomponente, prevalcen en la clase los values locales.Esta propiedad es una forma de parametrizacion, ya que supone la modificacion de某些 de las propiedades para adaptar el modelo a sus differsentes aplicaciones. Para poderar este mecanismo en某些 enterornos existen las denominadas ecuaciones virtuales, que peuvent ser modificadas por la subclase sin que se produzan conflictos.

Cuando un componente solo puede tener un uncommon supercomponente se habla de herencia simple. En caso de que pueda heredar de más de uno, se denomina herencia multiple. La mayoría de los lenguajes de MOO permiten esteultimate tipo, es decir que un componente能把 heredar datos y comportimientos de uno o más componentes padres,disénados y depurados previamente.Esta capacité permite la creación de nouveaux componentes reutilizando partes de otros previamente 创建os.

El polymorfismo es un concepto ligado estrechamente a la reutilizacion de modelos. Modelos polymorficos son aquellos que tienen interfaces conestructuras equivalentes y que, ademas, tienen los mismos grados de libertad, con lo which能把 ser usados en el mesmocontexto e intercambiados sin necessities de alterar el resto del sistemas. Por grados de libertad se entiende la diferencia entre el numero de variables internas al modelos y el numero de ecuaciones. Frecuentemente los modelos polymorficos poseen un>mismo supercomponente en common:aquel en el que se define la interfaz.

La aggregación es una forma fuerte de asociación, en la cuales el的对象o está formado por componentes. En los lenguajés de MOO todos los elementos de modelado son componentes. Como se acababa de describir, un componente pueda heredar de除外 u otros y pueda tener multiple instancias o copias de除外 internamente. Este hecho refuerza la caractéristica de la reutilización, ya que permit a los componentes ser 创建ados a partir de除外 ya desarrollados. Este paradigma se aplicá de forma iterativa y sin limites. La Complejidad de un componente final puede estar oculta por esta aggregación de instantías internas a除外 componentes ya comprobados.

La abstracciónbine encentrarse en los aspectos esencias inherentes a un entidad eignor sus propiedades accidentales.En el desarrollo de un modeloesto significa centrarse en sus caracteristicas, lo que es y lo que hace,antes de decidir como deben implementarse.La abstraciones un modo de afrontar el problema de la complejidad de los sistemas degrandes proportionsiones, al posibilitar que various especialistas podan trabajo independientelemente en differsente partes del modelodelsins tenerqueconcer todos los detalles del restodelismo.Una forma de facilitarlaabstracionconsisteendiferenciar,en cada parte delmodelo,entre la interfay yla descripción interna.

Las librarias son los elementos basics con los que los lenguajes de MOO organizan la información que Manipulan. El propósito basics de una libreria es almacenar un Conjunto de elementos relacionados entre sí. EcosimPro incluye varías librarias basics que pueda ser modificadas por el usuario. La potencia de un entorno está en el número y la calidad de sus librarias. Además de mantener laarea de modelado bien organizada, las librarias proportiónan al entorno de modeladotherservicios como:

- Comprobar elementos obsoletos (componentes, puertos, datos, etc.) que deben recompilarse.   
- Encapsular los elementos, permitiendo aIIDentes librarias CONTENER ELEMENTOS con el mesmo nombre.

En la Figura 1.17 aparece un exempledonde se muestra el esquema de una central hidroeléctrica,modelada con EcosimPro a partir del modelado previo de sus elementos individuales.

Así, en una primera fase, deben modelarse y validarse (es decide, contrastar su dominio de validez con el sistema real) los elementos individuales, hasta llegar a la elaboración de componentes. Estos componentes peuvent, como se verá en el capítuloCEE, ser modelados a partir de sus ecuaciones constitutivas o a partir de sus curvas de comportamento. El caso concreto que se muestra ha sido modelado de esta segunda forma, a partir de las curvas de rendimiento-caudal obtenidas experimentalmente.

![](images/67e12d0b9635415e49f04f045732d95334cbd00c2d659313fedf34a418be8ccd.jpg)  
Figura 1.16

Fotografiaias

de centrales

hidroelectricas

de la cuestion del

Guadalquivir (Espana).

Diagrama EcosimPro de la central completeness.

Figura 1.17   
![](images/48ea42586b15a468ed1a43d38c73cfab31bba74d9f26e334c15116aaf27cf28c.jpg)  
Esquamático de una central de ciclo combinado.

Otro caso de uso de librerías que ponen de manifesto el character multidisciplinar de EcosimPro es el modelado de un ciclo combinado. Esta constituido basicamente por quatre éléments: una turbina de gas, una caldera de recuperación de calor, una turbina de vapor y la estructura de control (Figura 1.18).

![](images/2f848407905a75ea174b1392a1fb80183dcf53b60dfbc9d731f3b9f52d1b8ef2.jpg)  
Figura 1.18

En las siguientes figuras se muestra la evolución de los caudales y presiones del sistemas para un modo de funciona bajo.

![](images/4291db8e8e8ba7493ea18e5c9902d9e8cd801ce27c5a6825f9bdf01a1a352c23.jpg)  
Figura 1.19

Evolución de los caudales del sistema.

![](images/7d65b0182bdd50c27a805eeae40a439af44d0c87454af25949f1eff0695455b4.jpg)  
Figura 1.20

Evolución de las presiones del sistema.

En las Figuras 1.21, 1.22 y 1.23 se muestra otro ejemplo de aggregacion. En la primera se muestran la fotografia y el significo EcosimPro de una turbina tipo Kaplan realizada en este tipo de centrales hidroeléctricas.

En la Figura 1.22 al componente turbina Kaplan, create y validado previamente, se le ha anadido sus elementos de control.

Todo這些 elementos peuvent agruparse en un unique componente con el fin de simplificar el modelado posterior de la planta completa. Este nuevo componente,minoado en la Figura 1.23, mantiene ocultas caracteristicas especillas y mantiene como interfaces de connexion aquellas necessities para la configuracion completa, como eran en este caso la cota del embalse y los caudales de entrada y calidad de los grupos Kaplan.

Turbina Kaplan: fotografia y esquema de liberria.

![](images/36aa2aaac3f26da71691cdb3a46f2b763b8779477a0413646fc166d8ae5497ba.jpg)  
Figura 1.21

![](images/845d9354996f844ef5b6202011d8471324e6b5bf8bc4cc05e92c54117ea54b3a.jpg)  
Figura 1.22

Turbina Kaplan y sus elementos de control en EcosimPro.

![](images/b23c7f92c25b8f7ef84a8c479c9015a9ad5e401f0218ee5b705b9ca8eadd53ea.jpg)  
Figura 1.23

Grupo Kaplan. Nuevo componente de EcosimPro.

![](images/391d096cc31d649b0cce65910b768b41b530d33c75a34445d4cd1335897439b2.jpg)

Unultimate典型案例 that may be considered to be a system of control.

Los procesos que intervienen en la libreria ECLSS son variedes: flujo de fluidos, transfe-rence de calor, reacciones químicas, procesos biologicos, etc. Este es un exemple claro del uso multidisciplinar y flexible de MOO, por ello pueda emplearse fácilmente para simular sistemas de muy diversos temas (Figura 1.24).

Figura 1.25   
![](images/0e0f77889732f9f0cf1f22fc6cfde68ce3bf237a1820fa266d82a8c6bb90d2bc.jpg)  
Modelo en  
EcosimPro del  
sistema de control  
de humedad y  
temperatura del  
módulo espacial  
europeo Columbus  
(APM Cabin Loop).

Los lenguajés de modelado orientados a objetivos deben proportionscar sentencias que permitan modelar los dos mundos: el continuo y el discreto. Con el modelado continuo, el usuario expresa el modelo fisco conunas ecuaciones matemáticas concretas. Estas ecuaciones peuvent ser algebraicas o diferenciales con respecto al tiempo. Estas deben ser procesadas yordenadas, de forma que el modelo final calcule deforma optima las variables desconocidas del sistema. Para hacer this los lenguajés de MOO recurren a numerousos algoirmos de preprocesado de ecuaciones que incluyen la comprobacion de las singularidades del sistemas, la eleccion de las conditiones de contorno y ademas, detectan si el problema es o no de "alto indice". Además de descubrir这些东西 problemas, el preprocesado de las ecuaciones debe intentar resolverlos por si sido. En ocasiones, los enternos de simulacion solicitan al modelador cierta ayudara para resolver algoño de los problemas detectados. Todas estas caracteristicas se describirán en los capitulos seguidentes.

Pero no solo deben permitir una formulación continua. Cualquier modelo fisico que se construya con ecuaciones continuas en alcán instante tendrá un comportimiento discreto. Por exemple, una bola rebootando en el sueño peut simularse con ecuaciones dinámicas, pero lo más importante es tener en cuenta qué ocurre cuando toca el sueño y como trattar este acontecimiento. De esta forma, los lenguajes de MOO deben proportionscar Herramrientas que tratén este hecho. Cada tipo de comportamento continuo está asociado a una série de eventos que se está comprobando continually. Cuando ocurre uno de ellos se ejecta una série de actiones asociadas. Esto significafa que los componentes se modelan utilizing todos métodos de modelado: continuos y discretos. Debe ser tarea del entorno ocuparse de que ambas partes del modelo se executen de forma coordinada.

Los lenguajes orientados a objetivos permiten tres temas de sentencias: las continuas, las discretas y las secuencias, es decide, permiten realizar modelos de todos los temas descritos en el apartado anterior. Se va posteriormente que la sintaxis de EcosimPro permite secciones

para cada una de este tipo de sentencias. Las secuencias son aquellas que se ejectan cada una a continuación de la precedente. Las discretas deben estar en su propiackeón y se ejectan ante determinados eventos. Las continuas son las que se repiten en cada instante de integrazione y sufren la mayor parte del preprocesamento, como laordenacion de las ecuaciones, la detec tion de los lazos alge braicos, etc.

Las ventajas de la metodología de MOO parecen por tanto claras, y pueda resumirse en los siguientes+puntos:

- El modelador encapsula los datos y el comportamiento en componentes individuales.   
- Un componente oculta la Complejidad hacer publicas solo parte de sus caractéristicas.   
- La interfaz Pública comprende parámetros, puertos y datos. Las variables locales, eventos discretos y ecuaciones son privadas.   
- Los componentesuen de reutilizarse.   
- Un componente puede contener ecuaciones que pueda insertarse en tiempo de simulación o no,dependiendo de los parámetros que seasan al componente.   
- El formatting de una ecuación es declarativo: los algorithmos las transforman para resolververlas de la mejor forma possible.

Además, se puedaañadir una consideración más a la revolución que supone el MOO: el modelado es no-causal, o acausal. En otheras palabras, cuando se modela un componente, la causality de las ecuaciones no está dada.Esta causality tendrá que ser resuelta antes de partir a la fase de simulación. EcosimPro seonga de este de forma automatica. Las librarias de componentes reusables yGséricos peuvent utiliser por todo en cualquier situación.

Todas estas caracteristicas se recalcaran en capitulos siguientes. Además, en el Capitulo 6, se describirá como conectar EcosimPro conoras herramientos y programas. De hecho, esta es una de sus principales calidad.

# 1.4

# Cómo descargarse EcosimPro y los ejentes del libro

Existe una version gratuite de EcosimPro cuya una limitación es el número máximo de ecuaciones que se pueda modelar. Paradescendingarela version gratuite hayque visitar la web www.ecosimpro.com y seleccionar la option download, all selectionar la option Descarga de EcosimPro LE (requirete tener instalado un compilador $\mathrm{C + + }$ ✓aldo).

Tambien se pueda descargar los ejemplos de este libro en la mesma web.

# Primeros pasos con EcosimPro

# Capitulo 2

# 2.1

# Sistema de primerorden

En este primer ejemplo se muestra como resolver numéricamente una ecuación diferencial de primer order. Paraarlo se crear un stencil componente. Los componentes son los elementos basics de cualquier simulación EcosimPro. La potencia de este entorno de modelado y simulación radica en su capacidad para el manejo de sistemas complejos, en los que intervendra bien un uno componente que pourrait tener numerousas ecuaciones, bienmultiple componentes pero que se conectarán para formarotiros componentes mayores que incluyan alos anteriores connectandolos de una forma. Pero EcosimPro también peut serutilrado como herramienta de resolution de ecuaciones sin usar las ventajas del MOO. Alosystemas en los que intervienen ecuaciones algebraicas y ecuaciones diferenciales (ODE)se les denomina DAE (acronimo del ingles Differential Algebraical Equations). EcosimPro es muyutilpara la resolucionde DAE.

De s el punto de vista de dinamica de sistemas, y volviendo a este primer ejemplo, esta ecuacion possible verse como un systema que posee una entrada y una calidad, cuya dinamicaiene dada por la ecuacion diferencial de primerorden seguido:

$$
y ^ {\prime} + a y = b u \tag {2.1}
$$

donde $a$ y $b$ son los coeficientes constantes de la ecuacion diferencial,onde $u$ es la entrada ydonde $y$ es la calidad delsystema.

Antes de comenzar con la creación del componente es NEEDario tener abierto un estudio de trabajo, Workspace, que es una forma de agrupar los modelos, librarias, simulaciones,

etc. Hay varias alternativas: la prima deellas consistiria en create un espacio de trabajo nuevo mediante File $>$ New Workspace. Otra posibilidad es using uno existente, por exemple, el denominado DEFAULT.Esta option es la mas coma moda para empezar. Paraarlo se accede a File $>$ Open Workspace o bien se pulsa Ctrl+W, con lo que aparecerá una ventsa como la de la Figura 2.1 en la que se selecciona el Workspace DEFAULT. Se pulsa Ok.

# Figura 2.1

Selección de workspace.

![](images/a89270f759e947a59dc48f13222b547eb3b9df9868360f952b0f3c4238af5bbd.jpg)

En la parte superior izquierda de la pantalla se muestran ahora las librarias que contienenDICHO espcio de trabajo. Que son las librarias? Son conjuntos de componentes agrupados por su temática, por afinidad, o por capricho simplement. EcosimPro incluye una series delibrarias en el paquete basic y ademas existen otheras mas elaboradas que hay que adquirir de mannersindependiente.A como usar los componentes incluidos en estas librarias se le dedicacomplete el Capitulo 3 de este manual.

Todo componente debe estar incluido en una libreria. Por ello, para continuar con el mesmo componente se peut optar, de nuevo, entre dos alternativas: crear una libreria nuova, mediante File $>$ New $>$ Library o utilizinguna existente. En este momento es possible decantarse por esta seguda option. Entre las existentes se va a seleccionar la libreria DEFAULTLIB, en la que viene incluidos algunos ejemplos descriitos en los manuales de EcosimPro y a los que se volvera en las siguientes lines.

# Figura 2.2

Selección de libería.

![](images/9d68de3b93e6b199a4181a56fa512a1fe477d55fac1c46ffa7478351c01a08a0.jpg)

Seguidamente hay que cambiar al modo de vista deseado. En el pop-up de la barra de menos, a la derecha, aparecen las options de lasuma captura.

![](images/efbbd7c067ba82638746a25437225d8841cac9ec5d56aad7006f79ede5c64376.jpg)

![](images/e6a7640d1e08f26d2330ea9c0212c5381e9f03953f676d267332a9c6c4480634.jpg)

Pero, ¿qué son estas vistas? La primera, Code View, permite introducir, leer, modificar, etc., el número de los componentes elaborados. La segunda, Schematic View, permitirá create componentes por aggregación de otros más.baiduicos, pero utilizing un entornoístico. Aesto se le dediarás más tiempo más adelante. LaULTima vista, Simulation View, es la de simulación, y hay que acceder a ella cuando ya se ha Creation el componente mediate una de las OPCIONES que el entorno permite: a partir de componentes textuales, 创建os mediate Code View o a partir de componentes graficos, 创建os mediate Schematic View. De esta forma, EcosimPro distinguueperfectamente dos facetas del arte de la simulación: por un lado se create el Modelo, de la forma que sea, y por另一边 se realizan experimentos con el, eskaar, se simul.

Se elige la vista de número, Code View, que permitirá empezar a teclear el número del componente. Es possible también acceder a ella pulsando Ctrl+F9. Por defecto, laAPPEDion se inicia en el modo de vista esquematico.

A continuaña y se pueda poderar做一个el modelodelsistema de ejempo.En primer lugar, se create el archivo que contendrá el número del componente. De la ventana principal de EcosimPro se selección File $>$ New $>$ Source File o bien se pulsa Ctrl+N o bien se hace click en el icono New de la barra de herramrientas. En Name se introduce el nombre que se deseee que teng a el fichero con el número del componente.

![](images/59d5c92c9ce0c48acb81703048884d4a44247c2d9f77d75709c438b94df070ed.jpg)  
Figura 2.5

Figura 2.4

Ventana de nombre de:fichero.

Una vez selecciónada la libreria DEFAULTLIB y写道 el nombre del archivo (en este caso "order1"), se pulsa Ok con lo que se abrira una planta de texto en la parte izquierda de la pantalla. Es en ella donde hay queootingir el dato del componente en lenguaje EL (EcosimPro Language). Este es el languaje que utilizes el entorno EcosimPro.

En la Figura 2.5 se muestra el componente en lenguaje EL. Como se ve, todo el número está comprenderido entre las palabras reservadas COMPONENT y END COMPONENT.

COMPONENT order1 DATA REAL a=1 REAL b=1 DECLS REAL y, u CONTINUOUS $y^\prime +a^{\star}y = b^{\star}u$ END COMPONENT

Fichero con el componente en lenguaje EL.

Como se pueda observar, existen varias partes diferenciadas entre el COMPONENT y el END COMPONENT.

Existe una sección DATA, donde se incluyen los datos que EcosimPro trabará como conocidos son coeficientes constantes como por exemple el valor de una resistencia o el diametro de una tuberia. Siempre deben tener un valor concreto antes de iniciar la simulación, por lo que en su definición se deben indicar un valor por defecto. Esteouldar ser改动ado por el usuario antes o durante la simulación. Los coeficientes $a$ y $b$ se han declarado como reales e iguales a 1 en esta sección y por tanto no sejan tenidos en cuenta como variables a calcular por EcosimPro.

Las variables de entrada y calidad del modelo, $u \in \gamma$ aparecen en la sección DECLS de variables declarativas, por lo que o bien son variables dinámicas que el revolvdor de ecuaciones de EcosimPro deben calcular o bien son variables de contorno que el usuario deben estarlicar en el experimento.

La ecuación diferencial que describe el comportamento dinámico del sistema de primerorden se declares en la sección CONTINUOUS. En ella se incluyen todas las ecuaciones que implican variables que cambian de forma continua a lo largo del tiempo. En este caso aparece la propia ecuación diferencial.

En este punto es importante hacer un inciso paraenserlar que alcribeir este tipo de ecuaciones, no hay que tener en cuenta elorden en el que se hayan declarado ni la causality que les asigne: el lenguaje EL es ACAUSAL. Posteriormente el nucleo matematico de EcosimPro es el que se encargará dearlo. A como hace este, se le dedica el quinto capítulo de este manual, cuya lectura pueda ser interesante awhile no imprescindible para realizar una simulación. Lo que está claro es que EcosimPro reescribe las ecuaciones de la forma adecuada, y al usuario debe darle igual como. Asíaming, en este caso la ecuación diferencial pourrait haberse escrito, entre otheras, de cualesera de las siguientes manos:

$$
\gamma^ {\prime} = b u - a \gamma \tag {2.2}
$$

$$
b u = \gamma^ {\prime} + a \gamma \tag {2.3}
$$

$$
u = \left(y ^ {\prime} + a y\right) / b \tag {2.4}
$$

$$
b u - \gamma^ {\prime} = a \gamma \tag {2.5}
$$

$$
\gamma = \left(b u - y ^ {\prime}\right) / a \tag {2.6}
$$

Antes de realizar la simulación, hay que indicar a EcosimPro que realice el chequeo de la sintaxis del modelo créé. A este se le denomina compiling el componente. Paraarlo, en la ventsa inferior izquierda,justo bajo de las librarias,se hace click con el botón derecho del ratón sobre su nombre order1.el y se seleccióna Compile (Figura 2.6).

Si el número es correcto y no ha habido errors, en la ventana de salute en la parte inferior de la pantalla, se做不到 el mensaje Compilation OK. Si por el contrario aparece uno

Figura 2.6   
![](images/470c0f1f053818385c1b09a23bd0f979b98f70cb00aa59a694ac4ac61c7c5968.jpg)  
Compilación de componente.

error, este aparecerá en la ventsa de salute indicando在哪該 la causa. Si se haceblick sobre el, automatistically el cursor se moverá a la linea erronea para corregirla y poder volver a compiling.

Figura 2.7   
![](images/8a3061f54c63757bd23157a4b5f0d9806d2aa77f0d4d235f49405c3f7626d1a8.jpg)  
Ventana de Mensajes.

En la pestaña de Items de la ventsa inferior izquierda, pueda comprobarse que el componente ha sido asignado a la libreria DEFAULT_lib.

Figura 2.8   
![](images/545e86faf90a22a52c270f61bb64afdd7b804993fd692e94952b6edd69e4aafa.jpg)  
Ventana de Items.

Una vista general de la pantalla es la que se muestra a continuación, que servira de resumen de lo visto hasta ahora:

![](images/c9bfbf0dd6ed967c169ab5ca329a293ffe38bac5fd32f6d96bc07ca4d2a0b389.jpg)  
Vista general.

Puede observarse que está dividida en quatre partes:

1. Librerías incluidas en el espacio de trabajo, arriba a la izquierda.   
2. Código del componente, arriba a la derecha.   
3. Ficheros incluidos en la liberria, abajo a la izquierda.   
4. Ventana de dialogo de erreros, abajo a la derecha.

La ventana inferior izquierda muestra los ficheros de la libreria abierta. Dispone de cadaestrostanas: Files, Items, Partitions y Experiments, tal y como se muestra a continuacion.

![](images/6e91eeb7030456596321d6f8a470b65f1a3515ab2592d8b99928464a6228088b.jpg)  
Pantalla con las)\
diferentes pestanas\
Files, Items, Partition y\
Experiments.

La prima, como se ha contentado anteriormente, incluye los ficheros que se hayan createo en la libreria. Ahí aparece el fichero order1.el, que incluye al componente anterior. Al compilarlo según el procedimiento anterior, se ha comprobado la integridad del modelo y se ha generado el componente denominado order1 que aparece en la ventsa a la que se

accede pulsando la pestaña Items. Puede observarse que se llama igual que el fichero donde se haya guardado. Este no tiene por qué ser asi: el nombre del fichero y el del componente pueda no coincidir. Además, en muchas occasions, en un único fichero podrán haberse créé variedes componentes. Cuando se compilation este fichero, en la pestaña Items aparecerán todos ellos.

Se va a prestar atencion sobre la tercera pestana, Partitions. En ella también aparece un elemento por cada componente. El que se está realizando, order1, ya aparece. Antes se ha visto que EL es un lenguaje acausal. Esnecessary reordenar las ecuaciones teniendo en cuenta cui es la variable que se quiera despejar. Aesto se le denomina asignacion de causality. Ademas habra queordenar las ecuaciones de forma que se obtenga un modelo executable. Por exemple, es possible tener un modelo con las ecuaciones seguides, que incluyen la conocida Ley de Newton:

$$
F - m * a = 0
$$

$$
\sin (t) - a = 0
$$

$$
m = 1
$$

Está claro, que si se tuviese que executar este modelos en un simulador, habría quecribeirlas de esta forma:

$$
a = \sin (t)
$$

$$
m = 1
$$

$$
F = m * a
$$

de forma que todo lo que aparezca después del signo igual en cada ecuacion este previa-mente calculado.

Un modelo能把 tener decenas de ecuaciones que se hanido escribiendo en unorden arbitrario. Pero para poder hacer una simulacion es necessario que estas ecuaciones estén en unorden no arbitrario. A todos这些 tratamentos matemáticosesionarios para poder executar posteriormente la simulacion se les dediaracel Capitulo 5,y en general se describe como "generar la particion". Pero no habra que preocuparse por this. EcosimPro lo realiza de forma automatica.

Volviendo al modelo, bajo la pestaña Partitions, se haceblick sobre el componente con el botón derecho y se selecciónla option Default Partition. Se le da un nombre a la partación y se pulsa Ok.

Figura 2.11   
![](images/796b519e797b658a854bb85ef567b6a28e1ceee64a5fc4038c21189fbf6dc868.jpg)  
Creación de la Default Partition.

Esto genera un Modelo matematico por defecto para el componente. SeLECTIONando laews particn y escogiendo la option Validate al hacer cliccke, se comprueba que la particn es correcta,y por tanto se peut create un experimento para ella.

![](images/05e589be238c9a6e91b638d72a08e4d00a15cc2ad9ff89d4e4cc69cba3f297f1.jpg)

Con esta operación se ha finalizzato laarea de modelado. Se ha催生 unmodelo.Ahora es possible comenzar con la simulacion, para ello se selecciona la pestana Experiment y pulsando en el boton derecho se selecciona el item y對於 nos aparecera un menuonde se seleccionara la option Play.

Tambien es possible hacer este mesmo cuando la vista de simulación a工程技术 del menú de la figura o pulsando Ctrl+F11.

![](images/d888bb3a4499c3f9a56483704e0955f7879d3eef46c414bdbdb15e06e000ede6.jpg)

Se observa que la ventana inferior izquierda ha Become y ahora solo muestra las differentes partidas de cada componente. Para create un nuevo experimento se hace click derechocho sobre la partidion order1.default y se elige New Experiment.

![](images/2c3920b96cbda4c35563ddcf57c07fe5375c31e5d43ec875af05f0440600de80.jpg)

Tras darle un nombre al experimento, por exemple "exp1" y pulsar Ok, se habra createo un experimento por defecto cuiyo codigo se mostrar de forma automatica en la ventana de edicion.

![](images/378d51a478b0887ffe627a572cec6f6d13e023f05d0c7bc6811357eb6302582f.jpg)  
Figura 2.15

Visión general de la ventana tras la 创建ación del experimento nuevo.

El fichero del experimento comienza con EXPERIMENT exp1 ON order1.default que indica que es el fichero de un experimento llama exp1 sobre la partecion creada anteriormente order1.default.

Además tiene tres partes claras en este caso: INIT, BOUNDS y BODY, que se aclaran a continuación de forma resumida:

INIT: es la parte donde se inicializan aquellas variables que durante el proceso de 创建 de la parteciún EcosimPro ha detectado que son variables de estado algebraicas, y por tanto tienen que ser initializingas. Por defecto le ha puesto el valor $y = 0$ , pero funciona ser el valor que se quisiera.

BOUNDNS: al efectuar la particion, EcosimPro ha detectado que una de las variables no suepe despejarse de ninguna ecuacion, ni está definida de ninguna othera forma, ni es variable de estado. En este caso la caracteriza como variable de contorno, o variable frontera. Al igual que en el caso anterior, por defecto le ha puesto el valor $u = 0$ , pero podria ser el valor que se quisiera, incluo una funcion del tiempo.

BODY: es el cuerpo de la simulación. Por defecto aparece que la variable tiempo, TIME, se inicializa a zero, que el tiempo de finalización de la simulación, TSTOP, es de 15 unidades de tiempo (por exemplesegundos), y que el intervalo de communicator es 0,1 unidades de tiempo. Definidos these valores, comienza la simulación mediante la llama受害 INTEG( ).

Se van a realizar todasamas modificaciones sobre el fichero del experimento. Inicialmente se ha'ara que u sea igual a la unidad,se integrará durante 10 segundos,se cambiará el valor de u a cero y se continua con la integrazione hasta los 15 segundos.

# Figura 2.16

Modificacion del:fichero del experimento.

```sql
EXPERIMENT expl ON order1.default  
DECLS  
INIT  
-- State variables  
y = 0  
BOUNDS  
-- Set expressions for boundary variables: v = f(t;...)  
u = 1  
BODY  
REPORT_TABLE("reportAll", "*")  
TIME = 0  
TSTOP = 10  
CINT = 0.1  
INTEG()  
u = 0  
TSTOP = 15  
INTEG()  
END EXPERIMENT 
```

Básicamente este experimento integra el modelo de 0 a 10 seguidos con un intervalo de communicatoración de 0,1 seguidos. Luego trascaechar el valor de la variable de contorno $u$ sigues integrando hasta elsegundo 15. Además, genera un ARCHivo de texto llamado reportAll que contiene todos los values de las variables durante la simulación.

Tras guardar el experimento, se simulará hacerly ticobre el con el boton derecho y escogiendo la option Simulate in Monitor.

# Figura 2.17

Ir a simulación en monitor.

![](images/0d008080739b11fcb2b5ab5142eb5e70590d9ec48a5300a20d5284e89b67ef20.jpg)

El experimento sobre el modelo es compiling en $\mathrm{C}++$ automatistically y si hay algo mallo aparece un mensaje de error. EcosimPro genera un archivo de simulacion executable directamente. Se observan dos hechos: por unrado en la ventana de mensajes aparecen variedes dellos,indicando los nombres de los ficheros generados en lenguaje $\mathrm{C}++$ .Por other,yesto es lo interesante,se abre una nuevo ventana:la de EcosimPro Monitor.

![](images/bf6d73e77df29bbf57b4d5f1e162e8cc44678d602a039c1ae59730a9018a6957.jpg)  
Figura 2.18

Pantalla del EcosimPro Monitor.

La ventana está inicialmente vacia, como se observa en la captura anterior. Pulsando sobre el botón de la barra de herramrientas New Plot se anade una nuevo ventana de gráñas. El icono es:

![](images/7bce42dbc3de144fdb9b0e335784bbe006971119b5348b6e2428c8aba9f8141f.jpg)

En la ventana como la de la Figura 2.19 se pueda elegirrialquier variable.En el caso presente,se seleccionan las variables $u\in \gamma ,y$ se pulsa bajo Ok.

![](images/b8d7a2dfa9bf6e5483513089503c40ad5e2e43ac0afc2adff69b6dd9b1cdffd9.jpg)  
Figura 2.19

Pantalla de Señeción de variables a plotear.

En la pantalla de EcosimPro Monitor aparece a la derechoscha una ventana de visualizacion de variables Watch variables, que va a permitir observar el comportamento de las differentes variables en tiempo deexecution de la simulacion. Se anaden las variables u e y. Para elso se pulsa con el boton derecho con dicha zona y se escoge la option Edit Watch.

# gura 2.20

Edicion de Watch variables.

![](images/947c2490131f3a7ab75cc5374f7aa273a378f8604f7ef7fa44f8ac1507a6cb1d.jpg)

En la ventana de selección de variables a做不到 ser escogen una vez las variables $u \in y$ , y se pulsa Ok.

# Figura 2.21

Selección de variables aETHER.

![](images/ca393d57a229fc9c1a3e49c138ce5ec827d8dbf84c731019bcc833d4efc8544e.jpg)

Porultimate,queledecujatla simulacion.Paraelso se pulsa el boton Play de la barra de herramrientas.EsposibleverelcambiodelasvariablesenlaventanaedgraficasTab_1,asi como su valor numerico en la ventana derecha.Lacaptura de la ventana es la?sigue:

# Figura 2.22

Vista general tras la simulacion.

![](images/f3f5524744b8a3aaa82e4aa1646b83a79717554a20664b1a6e8c7347d557a389.jpg)

Los resultados de la simulación son guardados en un ARCHivo de texto llama reportAll. Rpt como se hacomedado anteriorsmente. Para ver los resultados de este experimento se pueda volver a la ventana principal de EcosimPro, y en la ventana inferior izquierda hacerlicncke derecho sobre exp1 escogiendo la option View Reports. En la ventana que aparece se selecciona el archivo anterior.

![](images/a3629d7a7693a876b66bde86048d8e3e1a475a8f59de9b20a2d4df5a5f064bd4.jpg)  
Figura 2.24

Figura 2.23

Ir a los View Reports.

Enicho archivo se muestra el valor de todas las variables del modelo en cada intervalo de communicator. Este archivo también puede ser leido desde Microsoft Excel.

```txt
Experiment: expl Library: DEFAULT_LIB Component: order1 Partition: default
User: Juan Date: 12/04/09 Time: 14:23:40
Library dependency list: DEFAULT_LIB V1.0
Programme & Version: EcosimPro V4.4.0
LABEL STATUS TIME a b u y y'
transient-1 INTEG_BEGIN 0 1 1 1 0 1
transient-1 IS_CINT 0.1 1 1 1 0.0951631579 0.904836842
transient-1 IS_CINT 0.2 1 1 1 0.18126926 0.81873074
transient-1 IS_CINT 0.3 1 1 1 0.259180809 0.740819191
transient-1 IS_CINT 0.4 1 1 1 0.329678861 0.670321139
transient-1 IS_CINT 0.5 1 1 1 0.393468478 0.606531522
transient-1 IS_CINT 0.6 1 1 1 0.451187372 0.548812628
transient-1 IS_CINT 0.7 1 1 1 0.503413513 0.496586487
transient-1 IS_CINT 0.8 1 1 1 0.550669827 0.449330173
transient-1 IS_CINT 0.9 1 1 1 0.593429014 0.406570986
transient-1 IS_CINT 1 1 1 0.632118954 0.367881046
transient-1 IS_CINT 1.1 1 1 1 0.667127142 0.332872858
transient-1 IS_CINT 1.2 1 1 1 0.698804042 0.301195958
transient-1 IS_CINT 1.3 1 1 1 0.72746584 0.27253416
transient-1 IS_CINT 1.4 1 1 1 0.753400507 0.246599493
transient-1 IS_CINT 1.5 1 1 1 0.776867322 0.223132678 
```

Reports.

Tambien se pueda ver el archivo que contiene todos los eventos de la simulación con laopia View Log,justo bajo de laopia View Reports.

En el experimento anterior, el valor de $u$ es modificado tras parar la integración. En varias occasions es interesante darle a una variable de contorno un valor cambiente dependiente del tiempo, como pueda ser una función seno, coseno, pulso escalón, diente de sierra, etc. Este se pueda realizar con varias functions que EcosimPro fácila a la hora de configurar los experimentos. En el ejemplo anterior, la variable de contorno $u$ seoulda expresar como si $u$ fiese igual a launidad más un pulso unitario negativo a los 10segundos. Por tanto,la sección BOUNDSoulda modificarse como en la?singular figura,obteniendo los mismos resultados que antes.

Figura 2.25

Modificacion de Bounds.

```sql
EXPERIMENT exp2 ON order1.default
DECLS
INIT
-- State variables
y = 0
BOUNDS
-- Set expressions for boundary variables: v = f(t;...) 
u = 1 - step(TIME,10)
BODY
REPORT_TABLE("reportAll", "*")
TIME = 0
TSTOP = 15
CINT = 0.1
INTEG()
END EXPERIMENT 
```

Pero también se obtendra el mesmo resultado modificando el componente original, como se ve en la captura",[25] Se observa que cuando se genera el experimento, la sec-. ción BOUNDS queda vacía, ya que la variable $u,$ si está definida en este Modelo.

Figura 2.26

Otra option de modificacion de Bounds.

COMPONENT order1b DATA REAL a=1 REAL b=1 DECLS REAL y,u CONTINUOUS $y^\prime +a^* y = b^* u$ $\mathsf{u} = 1$ -step(TIME,10) END COMPONENT

```sql
EXPERIMENT exp1 ON order1b.default
DECLS
INIT
-- State variables
y = 0
BOUNDNS
BODY
REPORT_TABLE("reportAll", "*")
TIME = 0
TSTOP = 15
CINT = 0.1
INTEG()
END EXPERIMENT 
```

# 2.2

# Tiro parabólico

Elsignificanteexampleilustracendoestablecerdiferentescondicionesiniciallesina simulacion enEcosimPro.Paraellesevautilizarelmodeloqueincluyealarminamicadelosprojectilesde uncanondelaGuerra de laIndependenciaamericana quetenla sinallesignificantecaracteristicas:

- Su rozmimiento, tanto en la componente horizontal como vertical del movimiento, era una fuerza proporcional al producto del modulo de la velocidad del proyectil por la componente de esta en cada uno de los ejes del movimiento. La constante de proporcionalidad en este rozmimiento era $r = 2,3E - 5$ .   
- La masa del proyectil es $m = 1$ kg.   
- La velocidad de salute era de $600~\mathrm{m / s}$ .

Se van a plantar differedes angulos de disparo.

Antes deunarizar con la creacion del componente es necessario tener abierto un espe- cio de trabajo. En el ejemplo anterior se eligio abrir uno existente. En este caso se va aunarizar desde cero. Para elso se selecciona en el menu superior File $>$ New Workspace. Al espacio de trabajo能把 denominarsele ejemplos.

Ahora se create una libreria dentro del nuevo espacio de trabajo: File > New > Library. A laresha se le denomina por exemple libreria.

Vamos a introducir el ejempo. Paraarlo se seleccióna File $>$ New $>$ Source File. Al nuevo fisicho con el modelo se le denomina por ejempo shot. Aparece un fisicho llama shot.el bajo la pestana de Files, en la ventsa inferior izquierda. La pantalla deberá tener el aspecto de la Figura 2.27.

Figura 2.27   
![](images/c6e7de11916da9e24c637400894d56504a4199a0a8c66fdbc7ef6174c55deca9.jpg)  
Vista general de la pantalla principal de EcosimPro.

Además, hay un archivo llama version.el, que es generado directamente por EcosimPro al empezar a definir componentes en una libreria. Este es el mecanismo utilisé por EcosimPro para el versionado de sus libreras. Consiste en un:fichero con una estructura especial llama #LIBRARY_INFO, que incluye informacion sobre la libreria (version, fecha, autor y commentarios). Dicha informacion aparecerá cuando se generate documentacion sobre la libreria, reports, etc. En la Figura 2.28 se muestra el:fichero de versionado de la actual libreria.

![](images/ae7b518a5411d9298424f55b8503e4b167f1eb1aebe4cccf681eaf2fb0a29a7f.jpg)  
Figura 2.28 Version de la liberia.

Ahora se introduce el nuevo componente. Antes dearlo hay que pensar en las espécificaciones del problema. Este se descompone en dos, uno para cada eje de coordinadas: la x y la y. En el eje x, las ecuaciones de movimiento viene descritas por la?sugiante ecuacion diferencial:

$$
m \cdot a _ {x} + r \cdot v _ {x} \sqrt {v _ {x} ^ {2} + v _ {\gamma} ^ {2}} = 0 \tag {2.7}
$$

y en el eje y es:

$$
m \cdot a _ {\gamma} + r \cdot v _ {\gamma} \sqrt {v _ {x} ^ {2} + v _ {\gamma} ^ {2}} + m g = 0 \tag {2.8}
$$

en las que $m$ es la masa, $a_{x}$ es la acceleracion en el eje $x$ , $a_{\gamma}$ la acceleracion en el eje $\gamma$ , $v_{x}$ la velocidad en el eje $x$ y $v_{\gamma}$ la velocidad en el eje $y$ .

En el fichero es possible asignirlas con esta sintaxis:

$\begin{array}{l}\mathsf{m}^{\star}\mathsf{x}^{\prime \prime} + \mathsf{r}^{\star}\mathsf{x}^{\prime \star}\mathsf{sqrt}(\mathsf{x}^{\prime \star 2} + \mathsf{y}^{\star \star 2}) = 0\\ \mathsf{m}^{\star}\mathsf{y}^{\prime \prime} + \mathsf{r}^{\star}\mathsf{y}^{\prime \star}\mathsf{sqrt}(\mathsf{x}^{\prime \star 2} + \mathsf{y}^{\star \star 2}) + \mathsf{m}^{\star}\mathsf{g} = 0 \end{array}$ //Movimento en el eje x // Movimento en el eje y

Pero también de esta forma:

```javascript
ax=x' // aceleracion eje x  
ay=y' // aceleracion eje y  
vx=x' // velocidad eje x  
vy=y' // velocidad eje y  
m*ax + r*vx*sqrt(vx**2+vy**2) = 0 // Movimiento en el eje x  
m*ay + r*vy*sqrt(vx**2+vy**2) + m*g=0 // Movimiento en el eje y 
```

Con dato de ilustrar que un fichero pueda CONTENER más de un componente, se opta por las dos formas anteriores, creando un componente para cada una y describiéndolas en el fichero. Al primer componente se le pueda llamar shot1. Hay queañadir las tres variables tipo DATA existentes, $r, g$ y $m$ , asi como las dos variables DECLS $x$ e $y$ . AlSEGundo componente se le pueda llamar shot2. Tiene las mismas variables tipo DATA yphis variables DECLS $ax$ , $ay$ , $vx$ , $vy$ , $xe$ y. Todas las variables de los dos componentes son de tipo REAL. De esta forma se tendrá:

COMPONENT shot1  
DATA  
REAL $r = 2.3e - 5$ REAL m=1  
REAL g=9.81  
DECLS  
REAL x, y  
CONTINUOUS $\mathrm{m}^{*}\mathrm{x}^{\prime \prime} + \mathrm{r}^{*}\mathrm{x}^{\prime \prime}\mathrm{sqrt}(\mathrm{x}^{\prime \prime}2 + \mathrm{y}^{\prime \prime}2) = 0$ //Movement on X  
axis $\mathrm{m}^{*}\mathrm{y}^{\prime \prime} + \mathrm{r}^{*}\mathrm{y}^{\prime \prime}\mathrm{sqrt}(\mathrm{x}^{\prime \prime}2 + \mathrm{y}^{\prime \prime}2) + \mathrm{m}^{*}\mathrm{g} = 0$ //Movement on Y  
axis  
END COMPONENT  
COMPONENT shot2  
DATA  
REAL $r = 2.3e - 5$ REAL m=1  
REAL g=9.81  
DECLS  
REAL ax,ay,vx,vy,x,y  
CONTINUOUS $\begin{array}{rlrlrl}{ax = x^{\prime}} & {} & {/ / X~component~of~acceleration}\\ {ay = y^{\prime}} & {} & {/ / Y~component~of~acceleration}\\ {vx = x^{\prime}} & {} & {/ / X~component~of~velocity}\\ {vy = y^{\prime}} & {} & {/ / Y~component~of~velocity}\\ {m^{*}ax + r^{*}vx^{*}sqrt(vx^{*}2 + vy^{*}2)} & {} & {0} & {/ / Movement~on~X~axis}\\ {m^{*}ay + r^{*}vy^{*}sqrt(vx^{*}2 + vy^{*}2)} & {} & {+m^{*}g = 0} & {/ / Movement~on~Y~axis} \end{array}$ END COMPONENT

Figura 2.29

Dos componentes en el mesmo:fichero.

Se va a procer a comprar su integridad compiling, como antes, seleccionando el nombre del fichero en la pestana File de la ventana inferior izquierda, bajo que se pueda hacer también pulsando F7 o pulsando el icono de compiling de la barra de manos.

![](images/6d5b539a6878bb7b1bc7a9ccdf7238302b9fc279e69c4545722cb26a8fa7d178.jpg)  
Figura 2.30

Botón de compiling en la barra menu.

En la ventana de mensajes aparecerá Compilation OK.

A continuación, como en el ejemplo anterior, hay que ir a la pestaña Partition, observando que se Tiene los nombresAFPs:shot1 y shot2. Se genera la parteci por defecto pero solo del componente shot1.

Yendo a la vista de simulación, Simulation View, se observa que en la ventsa inferior izquierda aparece la nuevo parteción shot1.default. Se la selección, pulsando el botón derecho del ratón, y se elige New Experiment. Se le llama exp1. Sobre el, se writes elsignificanto:,

# Figura 2.31

Códio del experimento.

```txt
EXPERIMENT expl ON shot1.default  
DECLS  
REAL velocity=600  
REAL pi=3.1415  
REAL angle=10  
INIT  
-- State variables  
x = 0  
x' = velocity*cos(angle*pi/180)  
y = 0  
y' = velocity*sin(angle*pi/180)  
BOUNDS  
BODY  
REPORT_TABLE("reportAll", "*")  
TIME = 0  
TSTOP = 20  
CINT = 0.1  
INTEG()  
END EXPERIMENT 
```

Se han introducido新品 variables, correspondientes a la velocidad inicial de salute del proyectil, como el ángulo del canón. Esto se realiza en la sección DECLS.

Así mismo se incluyen新品as conditiones iniciales a las variables de estado. Posición inicial como el origin de coordinadas $(x = 0, y = 0)$ y velocidades iniciales en cada eje como funciona del ángulo del canón y de la velocidad de salute del proyectil. Esto se realiza en la sección INIT.

Porultimate, en la seccion $BODY$ , a lo que aparece por defecto lo unico que se le anade es el tiempo de fin de simulacion TSTOP $= 20$

Se pulsa sobre el icono de simular en monitor o se pulsa F6. Ahora se anade una nuevo grafica (New Plot). Hay que hacer不符ar que en este exemple, mas que estar interestedes en la grafica de las variables con respecto al tiempo, lo queinteresteda es una grafica espacial, es decir, de la posicón y frunte a la x. Para elso se elige a la variable x como eje abcisa de la grafica. Para elso se pulsa con el raton sobre la variable x hasta que toda su fila se vuelva de color azul (con cuidado de no marcar el cuadro de la izquierda) y se pulsa el botón Select de abajo a la derecha. Ahora se seleccióna la variable a dibujar, en este caso la variable y,switho cuadro izquierdo se marca. Para finalizar se pulsa el botón OK.

# Figura 2.32

Seleccionar variables.

![](images/be507bca0624de27e65b1374732a6481940fa7e63acacc42f3dffaabd61e1cdc.jpg)

Ahora se pulsa el botón de Play obteniéndose:

![](images/c49a2611067ded832f285eb31876ae527d337d9bfe65a520d9625e9636ddcbb7.jpg)  
Figura 2.34

Figura 2.33

Curva del tiro parabólico.

Ahora se pretende superponer diferentes ángulos de tiro sobre la mesma grafica. Para ellos se modifica de lasuma forma la sección BODY del experimento. Por seguridad,可以更好 grabarse como un nuevo experimento, $exp2$ .

```txt
BODY  
REPORT_TABLE("reportAll", "*")  
TIME = 0  
TSTOP = 20  
CINT = 0.1  
INTEG()  
angle = 30  
RESET()  
TIME = 0  
TSTOP = 60  
INTEG()  
angle = 50  
RESET()  
TIME = 0  
TSTOP = 80  
INTEG()  
END EXPERIMENT 
```

Modificacion del numero del experimento.

¿Qué se haañado? Se han incluido dos conjuntos新模式, uno para cada ángulo deseado, que en este caso han sido el original de $10^{\circ}$ , el de $30^{\circ}$ y el de $50^{\circ}$ . Cada vez que se cambía de ángulo, hay que executar el commando RESET() que reinicializa las variables de estado. Este esnecessary para que se vuelván a executar todas las lineas de la sección INIT:

$\mathbf{x} = 0$ $\mathrm{x^{\prime}} =$ velocity $\text{念}$ cos(angle \*pi/180)  
y $= 0$ $\mathrm{y}^{\prime} =$ velocity $\text{念}$ sin(angle \*pi/180)

que dependen de la variable angle modificada en la seccion BODY.

Hay, además, que poner el tiempo a cero, usinga la sentencia $TIME = 0$ . Además se pueda modifier los tiempos de fin de simulación. En este caso se han elegido a 60 y 80 seguidos.

Al executar la simulación aparece lasuma gráfica, donde se muestran superpuestos las differentes trayectorias de tiro.

Figura 2.35

Graficas del tiro parabolico superpuestos.

![](images/641a1ac2b95d4304634c40152dbda97396b5791c5ea818c4b26825382afa8e5d.jpg)  
Figura 2.36

Hay una forma más Elegant de hacerarlo: using un bucle FOR en la sección BODY. Puede modificarse como se muestra a continuación:

Modificacion del experimento para superponerograficas.

BOUNDS   
BODY   
REPORT_TABLE("reportAll","*") FOR(angle $= 10$ ;angle $<  70$ angle $\equiv$ angle $+10$ RESET() TIME $= 0$ TSTOP $= 60$ CINT $= 0.1$ INTEG() END FOR   
END EXPERIMENT

Como puede observarse, el bucle FOR se repite para values de la variable angle desde 10 hasta 60. Se ha Modifications elorden de las sentencias para que cada vez que se entre en el bucle FOR lo primero que se haga sea Restaurantas variables de estado y tomar sus values iniciales, que como se vio anteriorsmente dependen del valor de la variable angle (Figura 2.37).

Como puede comprobarse en la的回答a temporal de la grafica anterior, hay algo que pueda melhorarse: el proyectil no se detiene cuandoriba al suejo. Para melhorar this, una de las options es volver al modelo y modifierarlo de lasuma forma, anadiendo lo que se denomina evento de estado (Figura 2.38).

¿Qué se ha anadido? Como pueda verse hay una nuevo sección, denominada DISCRETE. En esta sección se incluyen aquellas partes del modelo que se executan sólo en

![](images/77e5fb6e2d44c653c506715b4d595366b76528e5234910df6db5d2a88d793541.jpg)  
Figura 2.38

Figura 2.37

Resultado del experimento conograficas superpuestos.

```txt
COMPONENT shot3  
DATA  
REAL r=2.3e-5  
REAL m=1  
REAL g=9.81  
DECLS  
REAL x, y  
DISCRETE  
WHEN (y<0) THEN  
STOP "The projectile reached the floor"  
END WHEN  
CONTINUOUS  
m*x' + r*x'*sqrt(x**2+y'*2) = 0 // Movement on X axis  
m*y' + r*y'*sqrt(x**2+y'*2) + m*g = 0 // Movement on Y axis  
END COMPONENT 
```

Evento de estado en componente.

determinados momentos de la simulación. ¿Cuando se ejectca? Puede hacerse cuando una variable de estadoalla por cero (eventode estado),cuandouna variablecumpleuna condidion determinada,when el tiempo vale un determinado valor (eventos temporales)que a su vez pueda ser periodicos o no,... Perothiseirana interpolando conforme los modelos descritos lo vayan demandando.En este caso se ha anadidouna sentenciaWHEN.Esta evaluauna condidon y si se cumple se ejectcuta secuencialmentela parte delcsgido incluida entreWHENyENDWHEN.Eneste caso se ejectuta la sentenciaSTOP que detieneel experimento.

Si se compila, se genera la partación, y se create el experimento (puede valer el做不到 en la Figura 2.39) obtiendo la grafica de la Figura 2.40 alsimilar.

En ella se observa que la execución se detiene justo cuando el proyektil alcanza el sueño,indrando en la ventsa de mensajes la frase introducida anteriorsmente en el componente jusqu'à la sentencia STOP, eskaar, "el proyektil alcanzó el sueño".

Si ahora se quisieran enlazar variedis disparos, como en los casos anteriores, la idea inicial serautilizar el本身就是 experimento anterior, es decir, el de la Figura 2.36.

Sin embargo no funciona. Este esdeferido a que la simulacion se detiene cuando selega al primer impacto, eskaar, a la primaejecuccion de la sentencia STOP. Ccomo possible

# Figura 2.39

Evento de estado en componente.

```txt
EXPERIMENT expl ON shot3.default
DECLS
REAL velocity=600
REAL pi=3.1416
REAL angle=10
INIT
-- State variables
x = 0
x' = velocity*cos(angle*pi/180)
y = 0
y' = velocity*sin(angle*pi/180)
BOUNDNS
BODY
REPORT_TABLE("reportAll", "*")
TIME = 0
TSTOP = 120
CINT = 0.1
INTEG()
END EXPERIMENT 
```

Grática de tiro  
parabólico con evento de estado.

![](images/89481fda5c2af2fa4be6360557c664b175f7812298b07766493ffcd49cbdedf0.jpg)  
Figura 2.40

solucionesseisto?Puedehaceresde lasiguiente forma:comoelobjectivoesque cuando se produzca un impacto,se pase a integrar elsiguiente disparo,sehace que cuando esta ocurre el tiempo de parada de ESA integrazioneTSTOPsea igualal al valor de la variable TIME en ese instante.Se modifica el componente de la siguiente forma:

```txt
COMPONENT shot1  
DATA  
REAL r=2.3e-5  
REAL m=1  
REAL g=9.81  
DECLS  
REAL x, y  
DISCRETE  
WHEN (y<0) THEN  
TSTOP=TIME  
END WHEN  
CONTINUOUS  
m*x'' + r*x'*sqrt(x'*2+y'*2) = 0 // Movement on X axis  
m*y'' + r*y'*sqrt(x'*2+y'*2) + m*g=0 // Movement on Y axis  
END COMPONENT 
```

Figura 2.41

Códio del componente de tiro parabólico con evento de estado.

Conéste, se obtiene lasuma gráfica al executar el experimento anterior que inclúa el bucle FOR.

![](images/703c2fe514511015fc6d0b3524703313e93c40e96917d1a79fd82251b0934f5c.jpg)  
Figura 2.42

Grañicas superpuestos de tiro parabólico con evento de estado.

Se podrán realizar más simulaciones para calcular paraquéángulo se produce el mayor alcance, un problema clásico en problemas lineales, pero no tan simple en los no lineales como este. En la figura se observa que este máximo alcance se produce para $40^{\circ}$ pero se podra afinar algo más.

# 2.3

# Oscilador de Van der Pol

En este ejemplo se implementará un sistema no lineal como es el oscilador de Van der Pol. La ecuación de Van der Pol describe el comportamento de circuitos electrónicos no lineales como los que fueron usados en los primeros aparatos de radio. Este tipo de circuito se usa

en los días de los tubos de vacio. Los tubos actuan como una resistencia normal cuando la corriente es elevada, y como una resistencia "negativa" cuando la corriente es baja. Por tanto un circuito de este tipo favorece las oscilaciones pequeñas y amortigua las grandes oscilaciones. Este tipo de comportamento se conoce como oscilaciones de relaxacion. La ecuacion que describe este problema es:

$$
x ^ {\prime \prime} - \mu (1 - x ^ {2}) x ^ {\prime} + x = 0 \tag {2.9}
$$

La constante $\mu$ mide la no linealidad del sistema. Cuando es igual a 0, el Sistema es un oscilador lineal armónico, y a medida que $\mu$ crece, la no linealidad del sistemaurrenta.

Para create el citado modelo, se va a trabajo en el espacio de trabajo 创建 in the个工作日. Para lo se selección en el menu superior File > Open Workspace,ibiliendo la optacion EJEMPLOS. En dicho空間 se selección LIBERIA en la ventana superior izquierda,la cuales también fue creada en el ejercicio del canón.

Para introducir el nuevo ejemplo en esta libreria hay que dirigirse a File > New Source File, dandole al nuevo fichero el nombre de vanderpol. Ya se pueda createl componente, cuya sintaxis sera la de la?sigaute figura:

Figura 2.43

Códio del componente del oscilador de Van der Pol.

COMPONENT vanderpol DATA REAL mu=1 DECLS REAL x CONTINUOUS $\mathbf{x}^{\prime \prime}$ -mu\*（1-x\*\*2）\*x' +x=0 END COMPONENT

Al igual que en los ejemplos anteriores, se comprueba que dicha sintaxis es correcta al compiling selectionando el nombre del fichero en la pestana File de la ventana inferior izquierda, pulsando F7 o pulsando el icono de compiling de la barra de manos. En la ventana de mensajes aparecerá Compilation OK.

Seguidamente, sugiuendo los pasos necessarios antes de la simulación, hay que dirigirse a la pestaña Partition y tener la parteción por defecto del nuevo componente que debe aparecer, llama vanderpol.

Se cambia a la vista de simulación, Simulation View. En la ventsa inferior izquierda seswana y se elige New Experiment. Se le da el nombre de $exp1$ y se modifica en la sección INIT el valor de las conditiones iniciales de las dos variables de estado $x$ y $x'$ para que sean distinctas de cero, por exemple 0,5 y 0,2 como en la Figura 2.44.

Se pulsa sobre el icono de similar en monitor o la tecla F6. Ahora se anade una nuevo grafica (New Plot) en la que se mueste la evolución temporal de los dos estados del sistema, que son $x$ y su derivada $x'$ (Figura 2.45).

Tras pulsar el botón Play se obtiene la GRAPHICA de la Figura 2.46.

Esta grafica muestra la evolución temporal de $x$ y su derivada para un valor de $\mu$ igual a 1. Unaformaalternativa derepresentarla dinamica delsystemaesmedianteelconcepto

```sql
EXPERIMENT expl ON vanderpol.default  
DECLS  
INIT  
-- State variables  
x = 0.5  
x' = 0.2  
BOUNDS  
BODY  
REPORT_TABLE("reportAll", "*")  
TIME = 0  
TSTOP = 15  
CINT = 0.1  
INTEG()  
END EXPERIMENT 
```

![](images/214f2439a2f7b5ccf05dd8ea162be9b5597635fec6a47ac8b2aec9396c3d0a37.jpg)  
Fichero con el componente en lenguaje EL.   
Figura 2.45

Selección de variables del oscilador de Van der Pol.

![](images/a6f83dd26be84af5f88eadc8623d72bbe428751cde5dbea67968a2cb858f3278.jpg)  
Figura 2.46

Grática temporal de las variables del oscilador de Van der Pol.

de espacio de fases. En este caso, el espacio de fases es el espacio bidimensional formado por la posicion $x$ y su derivada temporal. A medida que el sistema evoluciona en el tiempo, el sistema describe una orbita en dicho espacio. Si el comportamiento del sistema Tiende a un valor estacionario bajo, la trayectoria en el espacio de fases acaba en un punto. Si el sistemas Tiende a un estado periodico, la trayectoria acaba siendo una orbita cerrada llamada ciclo limite.

Se puede representar el estado del sistema en cada instante como un punto en el espacio de fases. Paraarlo, se anade othera grfica New Plot, en la que se establiece como variable del eje horizontal la variable $x$ , y $x'$ como variable en el eje vertical.

# Figura 2.47

Nueva selección de variables del oscillator de Van der Pol.

![](images/faac7c71991576cc4316222448ab6596ef98ed9ddbe2f9eeb7cf05e8266b0292.jpg)

Tras volver a simular el modelo, la trayectoria en el espacio de fases que queda es laARRYUEnte,onde se apprecia que el sistemas Tiende a un ciclo limite:

# Figura 2.48

Grática de estados del oscilador de Van der Pol.

![](images/f5a0807f3c7a6d74512a9aa088b1d05f633ed784c86c658dc274cf5c9637d6b5.jpg)

Ahora se quieren superponerdietentes trayectorias en el espacio de Estados sobre la mismas Grafica. Para elo se uses un bucle FOR en la section BODY del experimento, de forma similar al ejercicio del canon. El numero del experimento sera el numero:

# Figura 2.49

Modificacion del experimentodel oscilador de Van der Pol.

```txt
EXPERIMENT expl ON vanderpol.default
DECLS
REAL mu(aux
INIT
-- State variables
x = 0.5
x' = 0.2
BOUNDNS
BODY
REPORT_TABLE("reportAll","*")
FOR(mu(aux=0; mu(aux<8 ; mu(aux=mu(aux+2)
    mu=mu(aux
TIME = 0
TSTOP = 100
CINT = 0.1
NEW/Branch("mu = $mu")
INTEG()
RESET()
END FOR
END EXPERIMENT 
```

Se haeightado el tiempo de simulación a 100seguidos $(TSTOP = 100)$ yseha创造出a variable real mu(aux.Estavariableesla que seutiliza comovariabledeiteracion enel bucleFOR,asignando su valor a la variable delmodelo mu Dentro del buce.Cmoal final del bucle seusa sentenciaRESET()para iniciazaruna newa integrazione,si seutilizar

directamente la variable mu (que es una variable del modelo) como variable de iteracion en el bucle FOR, su valor se resetearia al valor por defecto del modelo (aquel valor es 1) solo antes de comenzar una nuevo iteration. Por tanto, nunca se compliaria la condidion de calidad del bucle, es decir, se entrada en un bucle sin fin. De ahi la necessities de usar la variable auxiliar mu(aux, declarada en el experimento y@cuyo valor no se ve afectado por RESET.

Además se usa una nuevo funciona llama NEW_BRANCH( ). Cuando seienen varías curvas de una misma variable en una mesma grafica, esta funciona permite identificarlas mediante unacedena de texto que aparecerá en la leyenda de dicha figura. En este experimento se建立起 como leyenda lacedena de texto "mu= $mu". Con la notación $mu se consigue que en cada iteración se mueste el valor numérico de la variable mu a la derecha del signo igual.

Al executar la simulación aparece la GRAPHICA de la Figura 2.50, donde se muestran superficies lasdietes trayectorias en el espacio de Estados.

Puede comprobarse que para $\mu$ igual a 0, la trayectoria en el espacio de las fases es una ellipse, como corresponde a un oscilador armónico simple. Para $\mu$ diferente de 0, la orbita se deformía, pero continua siendo cerrada. Esoquiryere decirqueelsystemaesperiodicoyel ciclo limitesteable.

Las oscilaciones del sistema son muy estables para values grandes de $\mu$ . A medida que $\mu$ disminuye, la calidad del sistema disminuye también. Podría verse que cuando $\mu$ se hace negativo, el ciclo limite se vuelte inestable.

Figura 2.50   
![](images/75c78e8e7b868c10e2b38772389566fbaf44ae382f82620b4a9d1e064d50bb7d.jpg)  
Superposicion de grificas de estado del oscilador de Van der Pol.

# 2.4

# Pelota rebootando

Se va a representar la dinámica de una pelota lanzada con una velocidad inicial dada, y desde una.altura dada. Este exemple va a permitir ilustrar como utiliser eventos en EcosimPro para detectar el momento en que la pelotariba al sueo. Una vez hecho este, se va a utiliser elmodelo para representar la alta en funcion del tiempo, de una pelota que al caer rebotara en el sueo, con un coeficiente de restitución de $r = 0,8$

La ecuación del movimiento de la pelota que cae sin Rozamiento viene dada por la ecuación

$$
m x ^ {\prime \prime} = - m g
$$

o simplemente

$$
x ^ {\prime \prime} = - g
$$

donde $x$ es la alta de la pelota con besoino al suelo,que corresponderia a $x = 0$

Para detectar elCHOque contra el suelo se recurre a la section DISCRETE de ejemplos anteriores, yOLLOWAMOSuno de los denominados eventos de estado. En este caso, cuando se produce este evento, se hace que la velocidad de la pelota cambie de signo, para queije de caer y empiece a avanzar en sentido ascendente. Ademas, para imitar las perdidas de velocidad producidas en el rebote, se hace que las velocidades antes y.afteres del choque no Sean iguales en modulo, sino que se modifica mediante un parametro que es controlado, y que se llamará "coefficiente de restitución". De esta forma el dato del componente podra ser elsiguiente:

# Figura 2.51

Códio del componente para la pelota rebootando.

COMPONENT ball DATA REAL g=9.81 "Gravity $(\mathfrak{m} / \mathfrak{s}^{\wedge}2)$ REAL k=0.8 "Restitution coefficient"   
DECLS REAL x=10 "High (m)"   
DISCRETE   
-- Event for detecting the collision with floor WHEN $\mathrm{(x <   0)}$ THEN $\mathrm{x}^{\prime} = -\mathrm{k}*\mathrm{x}^{\prime}$ END WHEN   
CONTINUOUS $\mathrm{x^{\prime} = -g}$ END COMPONENT

Se observan varias cosas: lo más importante sucede en la sección CONTINUOUS,donde está incluida la ecuación de movimiento,y en la sección DISCRETE,onde se incluye el cambio de signo y modulo de la velocidad de la pelota $(x^{\prime} = -kx^{\prime})$ cuando se produce el evento en la mesma variable $x$ . Además,se han anadido commentarios y unidas en los datos (variables DATA). Se verá posteriormente para que pueda servir esteultimate.

Se compilation el componente ball, se genera la partación y sobre el mesmo fichero ball.partition se pulsa el botón derecho del ratón y se selección Simulate in Monitor. Aparece directamente la pantalla de EcosimPro Monitor, en la que se elige, como en ejemplos anteriores, una nuevo grafica, donde se selecciónla variable $x$ . La pantalla, en su parte superior, tiene la forma de la Figura 2.52.

A laresha aparecen las differentesvariables implicadas:en color rosa los datos (categoria DATUM) y en verde las variables de estado,xy $x^{\prime}$ ,(categoria DYNAMIC).Como pueede observarse, aparecen las unidades que se incluyeron en el modelo anterior (entre parentesis en los commentarios).

![](images/06454a76bed3fc5d2cacf98c97af7b03259cec7d29c1c4f5c34282532c2f8db5.jpg)

Para arrancar la simulación se pulsa el icono de nuevo integración:

![](images/04f9d6fb43016b2df7df62c9b2a7b5e8ec695d89aa9b0e7e60ae559fa2328bca.jpg)  
Figura 2.53

Figura 2.52

Vista de la ventana de EcosimPro Monitor.

Icono de acceso rápido a Nueva Integración.

Aparece una nuevo ventsa, en la que se pueda editar el tiempo final de simulación (STOPTIME) y el tiempo del paso de integración.

![](images/5f564849a01ad905a80ad072b4cae50a3d35b1272b1b08a035ab61ef6cafd502.jpg)  
Figura 2.54

Ventana de Nueva Integración.

Esto本身就是 en ejemplos anteriores modificando un:fichero del experimento. Ahora se hace medianteVentanas.Hecho this,se pulsa Ok,obteniendouna Grafica como la.), whence,onde se observa la trayectoria de la pelota rebotando contra el suejo:

![](images/1c3ee198f04a8b71ebdeb4e67bcff67cdd6473bd53cde4812707cf73329f5b21.jpg)  
Figura 2.55

Gràfica temporal de la pelota rebootando.

Ahora se quiere comparar con la gráfica anterior que hubiese pasado si el coeficiente de restitución fuese de 0,9, por exemple. Paraarlo se realiza loCEEjiente:

1. Se resetea la simulación, pulsando el iconoamente en esta figura:

Icono de accesorápido a Reset de la Integración.

![](images/a3f618a0f14ff207858542eaf9a0d7fb71444fd38ca8f3de57245b58318fba69.jpg)  
Figura 2.56

2. Se modifies el valor del coeficiente en la lista de Watch variables:

Modificacion de Watch Variables.

![](images/4b3edb06977778304965eabb500890cd1238d7b9b7e06f36cf0eddecd766c6c2.jpg)  
Figura 2.57

3.° Se vuelve a pulsar el icono de nueva integración.

El nuevo的结果是 el的结果：

Gráfica temporal de la pelota rebootando.

![](images/18a262c826e2b38384c77f581e75c4d067b16923c64b344622675f8d5a8a7405.jpg)  
Figura 2.58

Se va a repetir la simulación original, con el coeficiente de restitución a 0,8. Se cierra la ventsa de la gráfica anterior, se create una nuevo, se vuelve a selecciónar la variable x y se simulada de nuevo. Una vez que se Tiene la gráfica de la pelota rebootando, se pulsa el botón de nuova integrazione, sin haber pulsado primero el de Reset (Figura 2.59).

El tiempo actual (Current time), es 10, porque no se ha reseteado la simulación, y el valor es el que tuvo al conclusir la simulación anterior. Se modifica ahora la variable de tiempo final, Stop time, y se pone a 15. La pelota continua rebotando desde donde se quedo en la ultima simulación, es decide, la simulación continua desde donde se quedo. Sin embargo se observa unklequeo problema: alasarunos instantes,elrebote de lapelota sehace muy

![](images/5b72c8ea31504f7fd0e9c5ba0203e1ef493da86148f1e22f702cb16f8534d348.jpg)  
Figura 2.59

Cambiando limites de integrazione.

pequeño, más(PC) que la propia tolerancia del método numérico de simulación del cru- ce por cero que utilizes EcosimPro. La pelota cruza por cero pero no es detectado y continua descendiendo hasta que la simulación acababa por tiempo. Puede verse en la siguientes figura.

![](images/5e950e749ad60a03313795bdf9f445d46a5a100bbdbd910b74d5afd5dfff8f50.jpg)  
Figura 2.61 Soluccion al problema en la simulacion.

Figura 2.60

Problema en la simulación.

¿como pueda corregirse este? Se modificará el modelo de lasuma forma:

COMPONENT ball DATA REAL $g = 9.81$ "Gravity $(\mathrm{m / s^{\wedge}2})$ " REAL k=0.8 "Restitution coefficient"   
DECLS REAL x=10 "High (m)"   
DISCRETE -- Event to detect the collision with floor WHEN $\left(\mathbf{x} <   0\right)$ THEN $\mathbf{x}^{\prime} = -\mathbf{k}\ast \mathbf{x}^{\prime}$ END WHEN   
-- Event to end the simulation WHEN $(x <   - 1e - 6)$ THEN PRINT("End of Simulation") TSTOP=TIME END WHEN   
CONTINUOUS $\mathbf{x}^{\prime \prime} = -\mathbf{g}$ END COMPONENT

Se ha anadido, simplemente, una condidion de terminacion, de forma que cuando la variable $x$ pase por debajo de un umbral, se detenga la simulacion. Esto fue utilizado en ejemplos precedentes. De esta forma la simulacion no avanza y evita que salga el error anterior.

# 2.5

# Sistema mecánico

El sugiente ejemplo aborda un sistema mecánico Basicsico, como el mostrado en la figura y que podra tratarse del modelos simplificado de una suspENSION. Consta de una masa m,una friccion viscosa y un resorte con una dinamica no lineal.

Sistema mecánico a modelar.

![](images/3ed8ebe3fd959c21ae41c11bd96640e8915f7e7d2d234745dd7a2c417583063d.jpg)  
Figura 2.62

Teniendo en cuenta las leyes de Newton, la dinámica del sistema estaria descriña por lasuma ecuación:

$$
m y ^ {\prime \prime} = F - m g - B y ^ {\prime} - F _ {k} \tag {2.10}
$$

La fuerza total sobre la masa $m$ es igual a lasuma de las fuerzas externas: la fuerza $(F)$ , el peso $(mg)$ , la fuerza debida a la friccion viscosa $(By')$ y la fuerza debida al resorte $(F_k)$ . Se ha considerado una friccion viscosa lineal que se opone al movimiento con un coeficiente de friccion $B$ constante. Sin embargo, la fuerza del resorte presenta una dinámica no lineal con respecto a la elongación $y$ .

Si la elongación y se incluye entre 0 y 5 m, el valor de la fuerza elastica $F_{k}$ es igual a la constante deelasticidad $k$ por el valor interpolado en lasuma tabletenaturalmente del desplazimiento $y$ :

Tabla 2.1 Tabla de coeficientes de elastidad   

<table><tr><td>\( \gamma \left( m\right) \)</td><td>0</td><td>0.5</td><td>1</td><td>1.5</td><td>2</td><td>2.5</td><td>3</td><td>3.5</td><td>4</td><td>4.5</td><td>5</td></tr><tr><td>\( k\operatorname{coef}\left( \gamma \right) \left( m\right) \)</td><td>0</td><td>0.13</td><td>0.36</td><td>0.74</td><td>1.01</td><td>1.4</td><td>2.02</td><td>2.76</td><td>3.12</td><td>4.01</td><td>5</td></tr></table>

Por otherwise, si la elongación y es mayor que 5 m, el resorte se comporta de manos lineal y la fuerza que ejercse se determina según la ley de Hooke $(F_{k} = k \cdot y)$ . En el exemple, donde la constante elastica $k$ es de 200 N/m, la representationtica de la fuerza del resorte en función del desplazimiento $y$ sera la de lasuma figura:

Figura 2.64   
![](images/701f918e52061e3c202d1dbcbffbd26dd0ec7ee660f0d075b660f8624344483b.jpg)  
Relación Fuerza  
elástica (N)-elongacion $(m)$ .

Figura 2.63

Para representar la tabla anterior se usa un tipo de dato TABLE_1D, que se usa para tablas de una dimisión. EcosimPro también permite introducir datos para trabajo con tablas de dos (TABLE_2D) y tres dimensiones (TABLE_3D). Además, incorpora varias functions para el tratimiento de tablas que pueda consultarse en el manual de lenguaje de modelado EL. Entre ellas peuvent estar colocables las functiones de interpolación lineal y con splines, e incluo hay functions para leer tablas de:ficheros externos. Para el actual modelos se utilizesa una interpolación lineal con la función linearInterp1D.

Para determinar el valor de la fuerza elastica del resorte se usa la sentencia ZONE, que permite implementar ecuaciones conditionales con detectacion de eventos bajo del bloque CONTINUOUS. Asi se consigue incorporar a la dinamica del componente la?sigaune ecuacion discontinua:

$$
F _ {k} = \left\{ \begin{array}{l l} k \cdot \operatorname {t a b l a} (y) & \text {s i} \quad 0 <   \gamma \leqslant 5 \\ k \cdot \gamma & \text {s i} \quad \gamma \geqslant 5 \end{array} \right. \tag {2.11}
$$

De esta forma el número del componente, llama mecha nism, sera el seguiente:

```batch
COMPONENT mechanism
DATA
REAL m=10 UNITS "kg" "Mass"
REAL B=20 UNITS "N·s/m" "Viscous friction coefficient"
REAL k=200 UNITS "N/m" "Elastic constant"
REAL g=9.81 UNITS "m/s**2" "Gravity"
TABLE_1D Fk_y={0, 0.5, 1, 1.5, 2, 2.5, 3, 3.5, 4, 4.5, 5}, -- y
{0, 0.13, 0.36, 0.74, 1.01, 1.4, 2.02, 2.76, 3.12, 4.01, 5} --kcoef
DECLS
REAL F UNITS "N" "External force"
REAL y UNITS "m" "Elongation"
REAL Fk UNITS "N" "Spring force"
CONTINUOUS
m*y'' = F - m*g -B*y' - Fk
Fk = ZONE (y>0 AND y<=5) linearInterplD(Fk_y,y)*k
OTHERS k*y
END COMPONENT 
```

Códio del componente del sistema mecánico.

En el componente anterior se observa como se introducen los datos de una tabla de una dimenion. Cada fila se encierra entre llaves y los elementos son seperados por comas. La prima fila es la de los indices de la tabla. Internacional se usa la function de interpolacion lineal, a la cuihay que indicarele la tabla con la que trabajo y a qué valor de la prima fila interpolar.

Porultimate,seutiliza la sentencia ZONE para determinar enfuncion deuna condidon que depende de y,conque expresion (interpolacion en la tabla o ley de Hooke)debe calcularse el valor de la fuerza del resorte Fk.Aunque haya varias conditiones, todo estamento ZONEdebeterminar con la sentencia OTHERS,la cui seusa si no se activa ninguna de lasotrasposibilidades.

Además, aparece la nuevo sentencia UNITS para indicar las unidades en las que se expresan cada una de las variables del modelo. Ello permitirá que dicha información está posteriormente en los informes y graficas generados en la simulación. Àunque this also can be done in the case of stringy comunes, it is not always possible to do so. In fact, it is not always possible to do so in the case of stringy comunes.

A continuación, se compilation el componente mechanism, se genera la parteción y sobre ella, se create un nuevo experimento. Puede observarse que la fuerza externa $F$ aparece como variable de contorno. Con la función step, tal y como se vio en el primer exemple, se le asigna un salto escalón de valor 500 a los 5 seguidos. Las conditiones iniciales se dean igual a cero.

Figura 2.65

Códio del experimento del sistema mecánico.

```python
EXPERIMENT exp1 ON mechanism.default  
DECLS  
INIT  
    y = 0  
    y' = 0  
BOUNDSS  
    F = 500 * step (TIME, 5)  
BODY  
    REPORT_TABLE("reportAll", "*")  
    TIME = 0  
    TSTOP = 15  
    CINT = 0.1  
    INTEG()  
END EXPERIMENT 
```

Ahora se va a simular el modelo en EcosimPro Monitor, para lo cual se pulsa el icono correspondiente o en F6. Se elige un nuevo grafico, donde se seleccióna la variable y. Si se realiza la simulación,la grafica obtenida es la Figura 2.66.

Como puede verse, en el eje vertical se indican las unidades del desplazimiento y. Esto es bajo a que se specifiesaron en el modelo del componente.

Además de los graficos, EcosimPro Monitor permite observar en una tabla losDistinctos valores numéricos en cada intervalo de communicator de las variables que se deseen. Para elso se pulsa en la barra de herramrientas el boton New Table window, cui ocono es elsiguiente:

![](images/63ab1b97b3aed8c2d3d4178ecaebedb1c2c8b9d97f9073b6bac1e3bd82b37159.jpg)  
Figura 2.66 Respuesta temporal delsystema mecanico.

En la ventana que aparece, se seleccionan las variables que se deseque que esten en la tabla. En el exemple se escogen $F,F_{k},\gamma ,\gamma^{\prime}\in \gamma^{\prime \prime}$ . Si se quiere que se muestre el tiempo, se Tiene que marcar la casilla Show TIME. Se pulsa Ok.

![](images/7bd9e4ec9a3cc47583106063ee563d1242982296d8a179119b9fc68e86c36e75.jpg)  
Figura 2.68 Tabla despues de la simulacion.

Figura 2.67 SeLECTION DE Variables.

Si se vuelve aimilar othera vez,tras haber reseteado el experimento,el aspecto de la tabla es elsiguiente:

<table><tr><td></td><td>Name</td><td>Status</td><td>Error</td><td>TIME</td><td>F (N)</td><td>Fk (N)</td><td>y (m)</td><td>\( {y}^{\prime } \)</td><td>\( {y}^{ * } \)</td></tr><tr><td>1</td><td>transient #1</td><td>INTEG_BEGIN</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>0</td><td>-9.81</td></tr><tr><td>2</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.1</td><td>0</td><td>-9.03726</td><td>-0.0451863</td><td>-0.8598</td><td>-7.18667</td></tr><tr><td>3</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.2</td><td>0</td><td>-32.3138</td><td>-0.161569</td><td>-1.41047</td><td>-3.75768</td></tr><tr><td>4</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.3</td><td>0</td><td>-63.0986</td><td>-0.315493</td><td>-1.60987</td><td>-0.280389</td></tr><tr><td>5</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.4</td><td>0</td><td>-94.5427</td><td>-0.472714</td><td>-1.48614</td><td>2.61656</td></tr><tr><td>6</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.5</td><td>0</td><td>-120.921</td><td>-0.604606</td><td>-1.1199</td><td>4.52192</td></tr><tr><td>7</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.6</td><td>0</td><td>-138.45</td><td>-0.692248</td><td>-0.620407</td><td>5.27577</td></tr><tr><td>8</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.7</td><td>0</td><td>-145.607</td><td>-0.728037</td><td>-0.100857</td><td>4.95246</td></tr><tr><td>9</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.8</td><td>0</td><td>-142.999</td><td>-0.714994</td><td>0.342495</td><td>3.60489</td></tr><tr><td>10</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.9</td><td>0</td><td>-132.959</td><td>-0.664295</td><td>0.644424</td><td>2.18704</td></tr><tr><td>11</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>1</td><td>0</td><td>-118.361</td><td>-0.591803</td><td>0.776744</td><td>0.47257</td></tr><tr><td>12</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>1.1</td><td>0</td><td>-102.878</td><td>-0.514392</td><td>0.746605</td><td>-1.01536</td></tr><tr><td>13</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>1.2</td><td>0</td><td>-89.3509</td><td>-0.446754</td><td>0.59883</td><td>-2.05257</td></tr><tr><td>14</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>1.3</td><td>0</td><td>-79.8353</td><td>-0.399176</td><td>0.354682</td><td>-2.53594</td></tr><tr><td>15</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>1.4</td><td>0</td><td>-75.3006</td><td>-0.376503</td><td>0.0997518</td><td>-2.47944</td></tr><tr><td>16</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>1.5</td><td>0</td><td>-75.6525</td><td>-0.378262</td><td>-0.126749</td><td>-1.99125</td></tr><tr><td>17</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>1.6</td><td>0</td><td>-79.9422</td><td>-0.399711</td><td>-0.289597</td><td>-1.23658</td></tr><tr><td>18</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>1.7</td><td>0</td><td>-86.6914</td><td>-0.433457</td><td>-0.371299</td><td>-0.398265</td></tr></table>

Puede seleccionarse filas, columnas o toda la tabla para antes copiarlas en un documento Excel o en un editor de dato.

Anteriormente se ha commentado que EcosimPro incorpora unidades para leer tablas de ARCHivos externos. A continuación se muestra el número modificado del experimento en

el que tras la primera integrazione se realiza另外一个uso dos datos de una tabla que se lee de un archivo llamado $f_{-}$ table.txt. En este caso se usa la function readTable1D, que es para leer tablas de una dimenacion. El primer parametro de entrada es la ruta del archivo y el segundo la variable de tipo TABLE_1D en la que se guardara la tabla.

# Figura 2.69

Códio modificado del experimento del sistema mecánico.

```fortran
BODY  
TIME = 0  
TSTOP = 15  
CINT = 0.1  
INTEG()  
RESET()  
TIME=0  
readTable1D("C:\EcosimPro\USER_LIBS\LIBRERIA\sources\t_muelle.txt", Fk_y,1)  
INTEG()  
END EXPERIMENT 
```

El formatting para书写ir la tabla en el archivo de texto aparece a continuación. En primer lugar se indica el número de elementos (en este caso 11) y seguidamente secribe los valores en dos columnas. también se possible dar la tabla en formatting XML (ver manual de $EL$ ).

# Figura 2.70

Formato de tabla 1D en un archivo de texto.

```txt
x11   
V   
0 0   
0.5 0.0001   
1 0.0025   
1.5 0.01   
2 0.05   
2.5 0.1   
3 0.5   
3.5 1   
4 1.5   
4.5 2   
5 5 
```

Los resultados de este experimento son los siguientes:

# Figura 2.71

Respuestos temporales del sistemas mecanico.

![](images/68a8e4473a276122a0e7fe378ffabbacb0b7550d001b49264290854af03b57a7.jpg)

![](images/f49b6782e05722d70619db5c5b4598cfded1eef869673e8e6d29fba851ab8595.jpg)  
Figura 2.72

# Calefactor

En este nuevo ejemplo se va a modelar el comportimiento de un calefactor en una sala. Se va a codificar mediante varias alternativas differsentes con objeto de introduciramongas;nuevas sentencias de EcosimPro.

Se supone que el calefactor tiene una energia constante y que se controla unicamente mediante su encendido y apagado. La temperature de la sala crece gratias al aporte del calefactor, indicado mediante la variable Energy, ponderada mediante una constante de transmisión, $k_{1}$ . Las perdidas de temperature en la sala son proportionales a la diferencia entre la temperature inferior y exterior a la sala. Este factor de proportionalidad lo da laconstante $k_{2}$ . De esta forma podra modelarse mediante la ecuación suiviente:

$$
\frac {d T}{d t} = k _ {1} \cdot E n e r g y - k _ {2} \cdot \left(T - T _ {\mathrm {e x t}}\right) \tag {2.12}
$$

Conello, el modelo del calefactor podría codificarse de lasuma forma:

```txt
COMPONENT heater
DATA
REAL Tmin=21 UNITS "°C"
REAL Tmax=23 UNITS "°C"
REAL Text=0 UNITS "°C"
REAL k1=0.01
REAL k2=0.05
DECLS
BOOLEAN Heater_ON
REAL Energy
REAL T=12 UNITS "°C"
DISCRETE
-- when T is below Tmin, activate the heater after delay
WHEN (T < Tmin) THEN
Heater_ON = TRUE
Energy=500. AFTER 4.
END WHEN
-- when T is greater than Tmax, disconnect the heater
WHEN (T > Tmax) THEN
Heater_ON = FALSE
Energy=0.
END WHEN
CONTINUOUS
T' = k1*Energy -k2*(T-Text)
END COMPONENT 
```

Códio del componente calefactor.

Como pueda observarse, la ecuación continua se ha incluido en la sección CONTINUOUSañadiéndose una zona DISCRETE en la que se controlla la variable Energy. En esta sección se han incluido dos conditiones WHEN. La prima controlla cuando se conecta el calefactor, transmitiendo una energia de 500 u. Este se realiza mediante un evento de estado, cuando la temperaturea cae por debajo de un umbral dato por la variable Tmin. Pero ademas

se ha incluido un retraso en el tiempo, codificado mediante la sentencia AFTER que hace que la sentencia de su izquierda (que la energia valga 500 u) no se active hasta pasados 4segundos. La segunda sentencia WHEN desconecta el calefactor cuando la temperatura de la sala sobrepasa la temperatura maxima.

Con ello la respecta temporal del sistema es la mostrada en la Figura 2.73, donde se muestra la evolución de la temperature en la habitación, y la variable:booleanana que indica cuando está connectado el calefactor y cuando no.

Respuesta temporal de la temperatura de la sala.

![](images/e520be30457aeb501ce5202bad414c69f63903215c27e1d900eafe4d1cdd041e.jpg)  
Figura 2.73

En la Figura 2.74 se muestra un detalle del funciona de la sentencia AFTER. En el instante $TIME = 30,9$ la temperatura cae por debajo de Tmin, por lo que la variable heater se pone a ON. Sin embargo, la temperatura no comienza a partir hasta que el calefactor se connecta, 4segundos despues $(TIME = 34,9)$ .El calefactor se desconecta cuando la temperatura sobrepasa la temperatura maxima, esta vez sin retardos, sobre el instante $TIME = 36,2$

Detalle de la responsa temporal de la temperatura de la sala.

![](images/1752b2b4ed2c7f9e2153b7ee3085c2339677d2f17880e209eac5636a8004055b.jpg)  
Figura 2.74

En lasuma figura se muestra el número clásico del calefactor. Su energia se conecta cuando la temperatura de la sala cae por debajo de la temperatura de consigna y se desconecta cuando la sobrepasa,añadiendo a ambas unaLEEa banda de historésis.

```txt
COMPONENT heater2  
DATA  
REAL TSP=21 UNITS °C" "Temperature set point"  
REAL hist=2 UNITS °C" "Temperature hysteresis"  
REAL Text=0 UNITS °C" "External Temperature"  
REAL k1=0.01  
REAL k2=0.05  
DECLS  
BOOLEAN Heater_ON "Heater switch on-off"  
REAL Energy "Heater energy"  
REAL T=12 UNITS °C" "Temperature"  
REAL Tmax, Tmin  
DISCRETE  
-- when T is below Tmin, activate the heater  
WHEN (T < Tmin) THEN  
Heater_ON=TRUE  
Energy=500.  
END WHEN  
-- when T is greater than Tmax, disconnect the heater  
WHEN (T > Tmax) THEN  
Heater_ON=FALSE  
Energy=0.  
END WHEN  
CONTINUOUS  
T' = k1*Energy -k2*(T-Text)  
Tmax = TSP + hist  
Tmin = TSP - hist  
END COMPONENT 
```

Figura 2.75

Códio clásico del calefactor.

Su respuesta temporal se muestra en lasuma figure:

![](images/2a340f2959a6ad8f1f454e6e56e1204474e7780b57020fa9d592009847c0e56b.jpg)  
Figura 2.76

Respuesta temporal de la temperatura de la sala con el calefactor clásico.

![](images/afa7864b90be127e8110ce1f77da5d136425efada582eab97e7b5d05aad72793.jpg)

# Ciclistas

En este ejemplo se va a resolver el problema de los ciclistas: quatre ciclistas partir des de las coordenadas (1,5,0) el primero, (0,1,0,3) el segundo, (0,1,3) el tercero y (1,4,1,8) el cuarto, unidades en km. Sus velocidades son constantes $\nu_{1} = 17\mathrm{km / h}$ , $\nu_{2} = 14\mathrm{km / h}$ , $\mathrm{v}_{3} = 12\mathrm{km / h}$ y $\nu_{4} = 15\mathrm{km / h}$ . Cada uno viaja todo el tiempo en linea directa hacía su vecino (el 1 hacía el 2, el 2 hacía el 3, este hacía el 4 y esteultimate hacía el 1). Se tratate de similar sus posiciones respecto al tiempo, deteniendo el programa cuando la distancia entre dos cualesquiera sea menor de $5\mathrm{m}$ .

Para resolver el problemaISTA con calcular las componentes del vector velocidad de cada uno de los ciclistas. El modulo de este vector es constante y su direccioniene dada por el vector que va desde el ciclsta de partir al ciclsta objetivo. Por exemple,las componentes de la velocidad del primer ciclsta (que se mueve hacer el segundo) seran las siguientes, en donde se divide por la distancia entre todos ciclstas para trabajo con un vector unitario:

$$
x _ {1} ^ {\prime} = v _ {1} \frac {x _ {2} - x _ {1}}{\text {d i s t a n c e} \left(c _ {2} , c _ {1}\right)} \tag {2.13}
$$

$$
\gamma_ {1} ^ {\prime} = \nu_ {1} \frac {\gamma_ {2} - \gamma_ {1}}{\text {d i s t a n c e} (c _ {2} , c _ {1})}
$$

Operando de forma similar para el resto de los ciclistas, el problema podra modelarse como se muestra en el número de la Figura 2.77.

En el componente se usa una función llama distance para calcular la distancia entre dos ciclistas. El número de esta funciona, que se muestra en la Figura 2.78, se写道 en el mismo fichero, pero fuera del componente. De esta forma dicha funciona podra ser usada en otros componentes.

En la Figura 2.78 se observa la sintaxis usada en EcosimPro para declarar unidades. Paraarlo se utilizes la sentencia FUNCTION seguida del tipo de dato que devuelte la direccion, el nombre de dicha funciona y los parámedos de entrada. Los parámedros de entrada, por defecto se pasan por valor, por lo que no se ven alterados; si se deseas, se pueda pagar por referencia, mediante la sentencia OUT. En este caso, su valor podra ser modificado en el interior de la direccion.

Las variables auxiliares se declaran en una sección $DECLS$ y el cuerpo de la funciona en el bloque BODY. Para indicar el valor que devuelve la funciona se usa la sentencia RETURN. En la funciona usada en este exemple, se devuelve la distancia entre dos+puntos de coordinadas $(x_{1},y_{1})$ y $(x_{2},y_{2})$ ..

$$
\text {d i s t a n c e} (P _ {1}, P _ {2}) = \sqrt {(x _ {2} - x _ {1}) ^ {2} + (\gamma_ {2} - \gamma_ {1}) ^ {2}} \tag {2.14}
$$

Otro aspecto nuevo uso en este ejemplo es el uso de arrays. Se han usedo quatre vectores de quatre éléments: uno para las velocidades,除外 para las distancias,除外 para las componentes x y除外 para las componentes y. En el número de la Figura 2.77 se observa

```txt
COMPONENT cyclists
DATA
REAL v[4]={17, 14, 12, 15} UNITS "Km/h" "cyclist velocities"
REAL near=0.005 UNITS "Km" "Tolerance"
DECLS
REAL x[4] UNITS "Km" "X component of positions"
REAL y[4] UNITS "Km" "Y component of positions"
REAL d[4] UNITS "Km" "Distances between cyclists"
INIT
x[1] = 1.5
x[2] = 0.1
x[3] = 0.0
x[4] = 1.4
y[1] = 0.0
y[2] = 0.3
y[3] = 1.3
y[4] = 1.8
DISCRETE
WHEN (d[1]<near>OR (d[2]<near>OR (d[3]<near>OR (d[4]<near) THEN
TSTOP=TIME
END WHEN
CONTINUOUS
d[1]=distance(x[1],y[1],x[2],y[2])
d[2]=distance(x[2],y[2],x[3],y[3])
d[3]=distance(x[3],y[3],x[4],y[4])
d[4]=distance(x[4],y[4],x[1],y[1])
x[1]'=(v[1]/3600)*(x[2]-x[1])/d[1]
x[2]'=(v[2]/3600)*(x[3]-x[2])/d[2]
x[3]'=(v[3]/3600)*(x[4]-x[3])/d[3]
x[4]'=(v[4]/3600)*(x[1]-x[4])/d[4]
y[1]'=(v[1]/3600)*(y[2]-y[1])/d[1]
y[2]'=(v[2]/3600)*(y[3]-y[2])/d[2]
y[3]'=(v[3]/3600)*(y[4]-y[3])/d[3]
y[4]'=(v[4]/3600)*(y[1]-y[4])/d[4]
END COMPONENT 
```

Figura 2.77

Códio del componente ciclistas.

```txt
FUNCTION REAL distance(REAL x1, REAL y1, REAL x2, REAL y2)  
BODY  
RETURN sqrt((x2 - x1) ** 2 + (y2 - y1) ** 2)  
END FUNCTION 
```

Figura 2.78

Códio de la direccion distance.

que al declarar un array se indica su dimisión encerrada entre corchetes tras el nombre del vector. El direccionamiento de los elementos también se realiza mediante el uso corchetes. Aúnque en este ejemplo se utilizes arrays de una dimisión, EcosimPro permite trabajo con arrays multidimensionales.

Volviendo al exemple, en la sección CONTINUOUS se calculan las componentes de la velocidad de cada ciclista, asi como la distancia entre vecinos. Para detener la simulación cuando的概率 de把这些 distancias sea inferior a $5\mathrm{m}$ ,se usa una sentencia WHEN en una seccion DISCRETE, detectando dicho evento.

Porultimate, en las Figura 2.79, Figura 2.80 y Figura 2.81 se muestran la evolucion temporal de las coordenadas $x$ , las coordenadas $y$ y las distacias de los distinctos ciclistas, respectively.

Figura 2.79

Respuesta temporal de las coordenadas $x$

Figura 2.80   
![](images/6c8cdb345cbd3bd34aa9e4f7a4a9cde5fe85dd16c23d35a883200437da42bfe4.jpg)  
Respuesta temporal de las coordenadas $y$

Figura 2.81   
![](images/f1ff3b409ffe44b48670d216bf1334d777609409c2c291f20ff44e65a5947cde.jpg)  
Evolución temporal de las distancias.

![](images/4907020a914f5b851405a01cf1ae0b2fa3b1fb1f61f4044d99bc334c29bd950f.jpg)

Aúnque en las graficas anteriores no se apprecia muy bien, si vemos el final de la Figura 2.81 en mayor detaille (Figura 2.82) se observa que es el ciclista 2 el que alcanza al ciclista 3, haciendo que se detenga la simulación a los 344,532 seguidos.

![](images/63d9ed812ecfd1b9302470245510e485765cc192e4e750e6e3d87bd7f2f967cb.jpg)  
Figura 2.82

Detaille de la evolucion temporal de las distancias.

Es possible representar las posiciones de los ciclistas si se elige dibujar cada $y$ rente a cada $x$ , en quatre graficas-distintas.

![](images/220b603c64c5879376266914f726889e076ca039cfd7d7d6ddefe6d4116dc5a9.jpg)

![](images/b8aea7580cffc848126dad0954d403b2ecae998a0ab33ebc4d581260de9881d5.jpg)

![](images/bdaf757d4d351bc35a0a5d016a8d15af06ec5f031d35c621e47f114ce6f792d7.jpg)

![](images/492875c7529bcf70a10af35eff7ef8ea20211790f604fcdf576987661ba3d455.jpg)  
Figura 2.83

Cuando se trabaja con arrays pueda ser besoino insertar muchas ecuaciones similares que differen unicolemente en los indices de los vectores o matrices. Para facilitar la labor al programador, EcosimPro incorpora una sentencia que permite introducir varias ecuaciones de golpe, de forma similar a como se haria con un bucle FOR. Cuando se pretende insertar varias vezes una mesma ecuacion se usa el commando EXPAND, pero si seoca de un conjunto de ecuaciones se debe usar el commando EXPAND_BLOCK.

Evolución espacial de los ciclistas.

A continuación, en la Figura 2.84, se muestra como quedaría el ejemplo de los ciclistas con esta nuevo sentencia. Aúnque ahora hay menos número que antes, en este ejemplo sucantad no se ve significativamente reducida, ya que elullan de los vectores es tan solo de quatre éléments. Sin embargo, las ventajas de este commando quedarian totalmente justificadas si en el problema el número de ciclistas, por exemple, fuera 100. En ese caso, en lugar deSCRIBIR 300 ecuaciones en la sección CONTINUOUS,bastaria conCambiar en el número de la Figura 2.84, el valor superior de la variable local i en la sentencia EXPAND_BLOCK por 99.

Figura 2.84

Códio del componente cyclists2 con el uso de EXPAND_BLOCK.

```txt
COMPONENT cyclists2 DATA REAL v[4]={17, 14, 12, 15} UNITS "Km/h" "cyclist velocities" REAL near=0.005 UNITS "Km" "Tolerance"   
DECLS REAL x[4] UNITS "Km" "X component of   
positions" REAL y[4] UNITS "Km" "Y component of   
positions" REAL d[4] UNITS "Km" "Distances between   
cyclists"   
INIT x[1] = 1.5 x[2] = 0.1 x[3] = 0.0 x[4] = 1.4 y[1] = 0.0 y[2] = 0.3 y[3] = 1.3 y[4] = 1.8   
DISCRETE WHEN (d[1]<near) OR (d[2]<near) OR (d[3]<near) OR (d[4]<near) THEN TSTOP=TIME END WHEN   
CONTINUOUS EXPAND_BLOCK (i IN 1,3) d[i]=distance(x[i],y[i],x[i+1],y[i+1]) x[i]'=(v[i]/3600)*(x[i+1]-x[i])/d[i] y[i]'=(v[i]/3600)*(y[i+1]-y[i])/d[i] END EXPAND_BLOCK   
d[4]=distance(x[4],y[4],x[1],y[1]) x[4]'=(v[4]/3600)*(x[1]-x[4])/d[4] y[4]'=(v[4]/3600)*(y[1]-y[4])/d[4]   
END COMPONENT 
```

# 2.8

# Dinámica de/DDplaciones

En este exemple se va a resolver el conocido problema estudiado por Volterra en el que se analizaras las povlaciones de dos espécies distinctas en un mismo ecosistema,onde una deellas es presa de la other,que actua como espécie depredadora.

El modelo matematico de sus dinamicas de povlacionesiene dato por el asigniente,.   
sistema de ecuaciones differenciales:

$$
x ^ {\prime} = a x - b
$$

$$
y ^ {\prime} = - c y + d x y \tag {2.15}
$$

donde $x$ representa el時間 deiosis de la espicie presa e y el时间为 deposacion de la espicie depredadora. Por otherwise a representa la razon de nacimiento de las presas y el parametro c,lareason de mortalidad dels depredadores;mienes que b mide la susceptibilidad de la espicie presa a la depredacion y d mide la habilidad de depredacion de esta espicie.

Este Modelo se pueda aplicar por exemple, al estudio de una povlacion de insectos daninos para una cosecha y que esarkanida bajo control por una espécie de insectos depredadores, de modo que ambas povlaciones estan en equilibrio.

El problema podra modelarse en EcosimPro tal y como se mueira en la Figura 2.85. Las ecuaciones del modelo de Volterra se codifican en la sección CONTINUOUS. Además, enicho número se han asignado las sentencias necessarias para comprobar la realización o no de un insecticida con el que se fumiga en un instante dato, matando la misma fracción de todas espécies. Esto se realiza mediante la detectación de eventos temporales con el commando WHEN dentro de la sección DISCRETE. Cuando el tiempo (variable TIME) alcance el valor de la variable fumigation (instante que en el que se usa el insecticida) las povlaciones x y se reducen en una mesma fracción, en este caso a la mitad.

```txt
COMPONENT species  
DATA  
REAL a=5e-2  
REAL b=5e-6  
REAL c=5e-2  
REAL d=4e-6  
REAL fraction=2  
INTEGER fumigation=200  
DECLS  
REAL x,y  
INIT  
x=20000  
y=10000  
DISCRETE  
WHEN fumigation<=TIME THEN  
x=x/fraction  
y=y/fraction  
END WHEN  
CONTINUOUS  
x'=a*x-b*x*y  
y'=-c*y+d*x*y  
END COMPONENT 
```

Tras compiling el modelo y generar la partición por defecto, se simula el sistema obtiendo lasuma evolución temporal de las GSLaciones:

Figura 2.85

Códio del componente species.

Evolución temporal de lasipelaciones.

![](images/28826d7fcb07d633e0c7f6d5f862b39ddd7fc3111659105a590e257a04db6a1a.jpg)  
Figura 2.86

Aúnque的结果 Contradictorio, como se observa en la Figura 2.86, la realización del insecticida produce que la plaga aumente en promedio, por lo que su uso no es conveniente.

# 2.9

# Depóstito

En este exemple, se simulará la dinámica de un deposito dada por la ecuación:

$$
A h ^ {\prime} = - K \sqrt {2 g h} + q _ {e} \tag {2.16}
$$

Se va a comparar la的回答a del problema ante un escalón unitario cuando seoca el problema. Se va a tener un esalación diferencial no lineal anterior y cuando lo está por una ecuación diferencial lineal, obtaining al linealizar en torno a un punto de equilibrio. El salto se va a producir en el instante $t = 150$ segundos y desde un caudal de entrada $q_{e}$ de $10\mathrm{m}^3 /\mathrm{s}$ hasta除外 $11\mathrm{m}^{3} / \mathrm{s}$ . Por tanto, el punto de trabajo sera $q_{e} = 10\mathrm{m}^{3} / \mathrm{s}$ , en torno al cui se linealiza el problema.

$$
A h ^ {\prime} = \frac {- K ^ {2} g}{\overline {{q}} _ {e}} (h - \bar {h}) + (\bar {q} _ {e} - \bar {q} _ {c}) \tag {2.17}
$$

en donde $\overline{h}$ es el valor estacionario de la alta para un $\overline{q}_{\epsilon}$ igual a $10~\mathrm{m}^3 /\mathrm{s}$

Para realizar este ejemplo, se create un componente llama tank, cuando的文章 se muestra en al Figura 2.84. En el se usa la ecuacion lineal o no lineal en function del valor de la

variable llama model. Dicha variable es de una clase de dato tipo ENUMERATE, eskaar, temas de datos definidos por el usuario y@cuyos valeurs deben ser specifications por el disenador. En este caso se ha creamado un tipo de dato llama dynamic, con el commando ENUM, en el que las variables peuventayar los values linear o nonlinear.

ENUM dynamic $=$ {nonlinear, linear}   
COMPONENT tank DATA REAL A=10 UNITS "m^2" REAL g=9.8 UNITS "m/s^2" REAL K=1 REAL qe_est=0 UNITS "m^3/s" REAL h_est=0 UNITS "m" ENUM dynamic model $\equiv$ nonlinear   
DECLS REAL h UNITS "m" REAL qe UNITS "m^3/s" CONTINUOUS A'h'=IF (model $\equiv$ nonlinear)-K\*sqrt(2\*g\*h)+qe ELSE -K\*K\*g\* (h-h_est)/qe_est + qe-que_est   
END COMPONENT

# Figura 2.87

Códio del componente deposito.

Como ya se ha hecho, en función del valor de la variable model, se usa una ecuación u另一边. Paraarlo se utilizes ecuaciones conditionales sin detectión de eventos. Esto se hace realizando la sentencia IF con una sintaxis similar a la del commando ZONE en la sección CONTINUOUS. A diferencia de la sentencia ZONE, esta forma de modelar ecuaciones conditionales es solo adecuada cuando no hay Cambios durante la simulación o solo los hay al principio de esta. Esto es asi debido a que no se resuelve el nuevo sistemas de ecuaciones activo y no implementa el control de discontinuidades bajo a cabo por el commando ZONE. Se pueda usar tantos ELSEIF como se quiera, pero siempre debe terminate con un sentencia ELSE que es la que se usa por defecto.

Una vez comprobada la correcta sintaxis del modelo, y genera una partición por defecto, se realiza la simulación en la que se comparan ambas clases de modelos (lineal y no lineal).

El número del experimento es el de la Figura 2.88. Inicialmente se usa el modelo no lineal, elrial se integra durante unos 250 segundos partirando de una alta inicial igual a zero.A continuacion,se simula el modelos lineal, pero antes se debe calcular el estado estanacionario para $q e$ igual $10\mathrm{m}^3 /\mathrm{s}$ .Para ello EcosimPro dispone del commando STEADY(),el.   
cualLTEva elystema al estado en el que las derivadas de las variables dinamicas se hacen cero.   
Si no se alcanza ningun estado estacionario,la funcion devuelve STEADY_NOK.

A continuación se muestra la evolución de la alta del deposito, tanto para el modelo no lineal como el lineal, tras executar el experimento anterior (Figura 2.89).

# Figura 2.88

Códio del experimento del deposito.

```txt
EXPERIMENT exp1 ON tank.default  
INIT  
h = 0  
BOUNDNS  
qe = 10+1\*step(TIME,150)  
BODY  
-- Simulation with nonlinear model  
TIME = 0  
TSTOP = 250  
CINT = 0.1  
NEW/Branch("nonlinear model")  
INTEG()  
-- Stationary around qe=10  
qe=10  
STEADY()  
qe_est=qe  
h_est=h  
-- Simulating linear model around operation point  
model=linear  
NEW/Branch("linear model")  
TIME=0  
TSTOP = 250  
INTEG()  
END EXPERIMENT 
```

Evolución de la alta del deposito conodos modelos (salto de $1\mathrm{m}^3 /\mathrm{s}$

![](images/4e519cca073dba10a1a4ede1f642e802175d71a44e7d214a3f4d7c3e6955dae5.jpg)  
Figura 2.89

Como se apprecia en la Figura 2.89 las respuestos del modelo no lineal y lineal son muy parecidas, ya que se trabaja cerca del punto de operation en torno al which se ha realizado la linealizacion del systema. Sin embargo, si nos alejamos de el, la aproximacion linealdea de ser tan valida. Esto se muestra en la Figura 2.90,onde aparecen las respuestos de ambos modelos para un salto de $3\mathrm{m}^3 /\mathrm{s}$ .En este caso,se observa una mayor differencia entre ambas simulaciones.

Figura 2.90   
![](images/7a477107326aa79f87ab181a106066a898d2529bfc04e14454e4f4c0ffe9fe76.jpg)  
Evolución de laaltitude del deposito con ambos modelos (salto de $3\mathrm{m}^3 /\mathrm{s})$

Hasta ahora todos los experimentos se han escrito enIELD, como el de la Figura 2.88, ya que es la forma mas versatil de configurar un experimento. Sin embargo, EcosimPro dispone de una asistente grafico para realizar sencillos experimentos (calculo de transistorios, calculo de estacionarios y calculos parametricos), de forma que un usuario novel pueda simular modelos deforma rapiida,sin tenerquecribir ningun archivo de experimento Para ello, sobreuna particion valida se define lo que EcosimPro llama "calculo", pulsando sobreella con el boton derecho y seleccionando New Calculation.Aunque se lame calculo para diferenciarlode los experimentos enIELD,lo que enrealidadsecreas un experimento.A continuacion se va a configurar el calculo de un transistorio para el deposito del ejemplo con una dinamica no lineal.

Figura 2.91   
![](images/8c8aa73f8790785737c0cc87351e2cfa05a5af67abd04bb626efdb143d572bdf.jpg)  
Creación de un nuevo calculo.

La primera planta que aparece muestra el nombre del experimento que se va a create, $exp2$ en este exemple. Si se pulsa sobre el boton derecho se pueda anadir些os,que son conjuntos de differentes calculos. Internacional se pueda modifier el nombre del experimento o borrar casos ya existentes.

Creación de un nuevo caso.

![](images/7b3a0fa879ff1aff1a16887324193495a5463b82f9c735838b3bbe4480093e9c.jpg)  
Figura 2.92

Con然是, it is enough to say that the two formulas are equivalent.

Anadir calculo transistor.

![](images/e7b2e31ac3bd85b7ed841f8b3c007890040f643da08977ba48e47800bba60f7d.jpg)  
Figura 2.93

Este calculo esdependiente del caso en el qual se ha催生. Pulsando sobre el dos veces aparece la ventana de la Figura 2.94,onde se introduce la informacion general para integrar el modelo (metodo de integrazione, tiempo inicial y final, intervalo de communicatedatorios, tolerancias,etc.).

Asistente para calculos transitorios (informacion general).

![](images/402ca6435d939f8f47b83bf24826a3e6877d3981974fdb64774682ca0577b17d.jpg)  
Figura 2.94

Seguidamente aparece otra planta para inicializar las variables de contorno,variables algebraicas y variables de estado (Figura 2.95) y para finalizar se muestra un resumen del experimento configurado (Figura 2.96).

![](images/926b559b3335166bd0c70ca75b5b1d190ca737287c3b76e53bc2ba3bfbde1e1c.jpg)  
Figura 2.95

Asistente para calculos transitorios (inicializacion).

![](images/13aa73d0c8e0c68c51c620532ea78b1d67d7ffb23c8da91c8be643518c1d3101.jpg)  
Figura 2.96

Asistente para calculos transitorios (resumen).

Una vez definido el experimento es你需要 guardarlo pulsando el botón Save.

![](images/a1c5d881c67c1f7ec98f2bce2e3a024a3102a7d28107904c54d3639e0e016578.jpg)  
Figura 2.97

Guardar calculos.

Con然是, the experimento $exp2$ , but it is not clear why.

Respuesta temporal para el calcolo transistorio.

![](images/15207485f751aec62261401754ffd1c91497a39f02450d437476beb8a6b6699a.jpg)  
Figura 2.98

Ahora se anade un calculo estacionario al caso del experimento $exp2$ . Al igual que antes en primer lugar aparece una ventilana para introducir la informacion general de este calculo (metodo numeroico, tolerancias, numero maximum de iteraciones, residuos, etc.).

Asistente para calculos de estacionarios (informacion general).

![](images/952b74cd3b04100ffd71dc8c4835c2c07064dda979881da08af0feb0519199d2.jpg)  
Figura 2.99

A continuación aparece另外一个ventana para configurar lasvariablesdecontorno,variables de estado yvariablesalgebraicas,ytrasellesmuesaunresumen.Comoesteestacionario seha definido enelmesimo casoqueeltransitorio,siesuedevvelaejecutarelexperimento,en primer lugarseejecutaeltransitorioytrasél,secalculalesteacionarioparaelNuevo valor de $q_{e} = 5\mathrm{~m}^{3} / \mathrm{s}$ ,comopuedeverse enlaFigura2.100.

![](images/7b6c1d56d4eeb75de195d479116df5d1bc803c1972515426dcda4fc82bbe6376.jpg)  
Figura 2.100

Respuesta temporal para el calculo transistorio seguido del calculo del estacionario.

Elultimate tipo de estudio que se puedaellar a cabo con este asistente es el calculo paramétrico, tanto de transistorios como de estacionarios. Se va a做不到 un exemple en el que se calculan various transistoros para distinctas caudales de entrada al deposito. Se create un nuevo experimento usinga opicon New Calculation y se escoge la opicon de calculo paramétrico. En primer lugar aparece una ventanaonde escogerla variable que se va a usar como parametro y建立起er su valor inicial,valor final y el numero de pasos entre ellos (similar a un bucle tipo FOR).En este caso se usesel caudal de entrada desde un valor de 1 hasta 10 con 5 pasos.El tipo de estudio seleccionado es el de transistorios.

![](images/ac045453fd53ef36dabcabc6d3aef33144cf0b3bee99cef76d119735bb52629a.jpg)  
Figura 2.101

Configuración del estudio paramétrico.

A continua aparece un cuadro de configuración general para resolver los transitorios (metodo de integración, tiempos, tolerancias, etc.) similar al de los calculos transitorios. Se escoge un tiempo de integración de 150segundos.Al igual que en los otheros calculos, en la?sigaune ventilana se iniciazan las variables de contorno,variables de estado,etc.En la ultima ventilana se muestra un resumen del calculo parametrico configurado.Si se simulale experimento los transitorios que se obtienen son los de la?sigaune figura:

Respuesta temporal para el calculo paramétrico en función de $q_{e}$

![](images/1e2c016dd08b2a68a860a98654012848c2db3c4b80ca1cb68a01cb1eb6a0f2ee.jpg)  
Figura 2.102

# 2.10

# Diodo

En elARRYe ejemplo se modela un circuito series formed por una fuente de tension sinusoidal de 5V,una resistencia de 1000 y un diodo. Este ultimo se modela de dos formas distinctas: con la ecuacion del modelo de Shockley y con las ecuaciones de un diodo ideal por tramos.

En el Modelo ideal por tramos si la tensión sobre el diodo es mayor que la tensión umbral, este entra en conducccion y la tensión entre extremos del diodo $V_{D}$ es igual a la tension umbral $V_{0}$ . La corriente depende de la energia del resto del circuito. Por el contrario si la tensión es menor que la tensión umbral, el diodo se oculta en corte y la corriente en el circuito es cerrado. La tensión en extremos del diodo es igual a la tensión de alimentacion.

Por otro lado el modelo de Shockley relaciona la tension en extremos del diodo y la corriente que lo atraviesa mediante lasuma ecuacion:

$$
I = I _ {s} \left(e ^ {\frac {V _ {D}}{V _ {T}}} - I\right) \tag {2.18}
$$

dont $I_{s}$ es la corriente de saturacion y $V_{T}$ la tension debida a la temperatura (del order de $26\mathrm{mV}$ a $25^{\circ}\mathrm{C}$ ).

A continua se muestra el número con el que se modela este componente, llama diode, en el que se incluyen los dos modelos anteriores. Se usesan una ecuaciones u另一边 en función de un parámetro de construction.

```txt
COMPONENT diode (INTEGER type=1)  
DATA  
REAL Is=10e-12 UNITS "A" "saturation current"  
REAL Vt=0.026 UNITS "V" "Thermal voltage"  
REAL Vo=0.7 UNITS "V" "On-voltage"  
REAL R=1000 UNITS "Ohm" "Resistance"  
DECLS  
REAL Vs UNITS "V" "Voltage source"  
REAL Vr UNITS "V" "Resistance voltage"  
REAL Vd UNITS "V" "Diode voltage"  
REAL I UNITS "A" "Circuit current"  
CONTINUOUS  
Vr=I*R  
Vs=5*sin(TIME)  
IF (type==1) INSERT  
-- Ideal diode  
SEQUENTIAL  
IF (Vs > Vo) THEN  
Vd=Vo  
I=(Vs-Vd)/R  
ELSE  
I=0  
Vd=Vs  
END IF  
END SEQUENTIAL  
ELSE  
-- Shockley diode equation  
I=Is*(exp(Vd/Vt)-1)  
I=(Vs-Vd)/R  
END IF  
END COMPONENT 
```

Figura 2.103

Códio del componente diode.

En el número anterior aparecen新品 sentences y caracteristicas de EcosimPro. En primer lugar tras la sentencia COMPONENT se ha definido un dato entero llama tipo para determinar las ecuaciones a usar para el diodo. Este es un parámetro de construction del componente diode. Su valor se pueda("");actualizar una instancia del componente antes de create una partecion, pero durante la simulación permanecerá siempre constante. Esto es lo que differencia a los parámetros de construction de los datos definidos en la�� DATA.

Dentro de la sección CONTINUOUS aparece la sentencia IF-INSERT que se usa para insertarunas ecuaciones u others en function de una condidion.En este caso si el parametro de construc tion es 1 se incluyen las ecuaciones del modelo ideal por tramos y en caso contrario las del modelo de Shockley. Cuando se usa esta sentencia las condidiones para insertarunas ecuaciones u others,tiene que estar en function de parameiros de construc tion, ya que antes de tener el modelo se debe saber que ecuaciones se usaran. Por tanto, durante la simulacion las ecuaciones no cambiaran.

Para definir el comportimiento del diodo ideal por tramos se utilizes un bloque secuencial de ecuaciones donde se usa un bloque IF Paraarlo se usesan las palabras reservadasSEQUENTIAL y ENDSEQUENTIAL.Aunque el bloqueSEQUENTIAL se declara bajo la sección CONTINUOUS, el número de su interior se ejecta deforma totalmente secuencial. Dentre de el se pueda usar instrucciones conditionales, bucles, etc. A la hora deordenar las ecuaciones del modelo, el bloque es tratado como una unidad.

A continuación se create un componente llama diode_comp sobre el comportimiento de los dos modelos del diodo. Dentre de este componente se declaran dos componentes tipo diode, uno que usa el diodo ideal y otro que usa el Modelo de Shockley.

# Figura 2.104

Códio del componente diode.

```asm
COMPONENT diode_comp
TOPOLOGY
    diode (1) diode_ideal
    diode (2) diode_shockley
END COMPONENT 
```

La instancia de componentes ya 创建os en otro nuevo se realiza bajo de la sección TOPOLOGY. Como se ve en la Figura 2.104 se debeponer el tipo de componente seguido de un nombre unique para cada uno (en este caso diode_ideal y diode_shockley). Además, los parámetros de construcción se configuran justo detrás del tipo de componente. En el diodo diode_shockley el parámetro de construcción type se pone a 2 para que alargar el modelo inserte las ecuaciones del modelo Shockley.

Si se simula el Modelo, las tensiones en extremos de la resistencia y en extremos del diode parareds componente sonlas de la seguiente figura.

Respuesta temporal del componente diode_comp.

![](images/d924cae25cbee19bfad81c12a82aa91b8b0a4e6308605ce3972b8a04ee80c064.jpg)  
Figura 2.105

Para terminar se muestran las curvas caracteristicas de cada diodo al graficar la corriente $I$ frete a la tension en extremos del diodo.

![](images/3933985bfa1e3c15b2f185b0a2924476bc638424cdc340535f80f7dd45224b58.jpg)

![](images/f994578bca01243f72f8c726b91af6381cfb8873796585f161868fc5bba03397.jpg)  
Figura 2.106

Curvas caractéristicas de todos diodos.

![](images/a355253b60b76eded135ae039984c4bf31575f78e845228e59f379dc124184b3.jpg)

# Construcción de librarias

Capitulo

3

# 3.1 Introduccion

Una de las ventajas del modelado orientado a objetos (MOO) es la posabilidad de reutilización de los componentes. De esta manière, sólo esnecessary编写ir una vez el número y usar todas las vezes que haga falta. El mecanismo de herencia permite编写ir componentes genericos e ir descendiendo en su especialización a medida que se construyen otros temas. En este capítulo se va como充分利用 estas dos poderosas herramrientas que proportionscía el MOO para construir librarias de componentes,poniendo dos ejemplos de ambitos differentes: una libreria de componentes electricos y other de componentes mecánicos.

Una parte importante en la 创建ación de librarias es su dibeno. Se debe ser consciente hasta que qu'en se quiere descender a la hora de hacer una libreria y qu'en pretende con ella. El qu'en de detalle de un componente para un ingeniero en electrónica no es el mesmo que el que necesita un fisico que diseña dispositivos semiconductores.

# 3.2 Creación de una libría electrica

Ahora que se han visto las ventajas de este tipo de modelado, se contrastarán las-distinas etapas que deben estar a cabo el modelador para Obtener buenos diseños en sus modelos. Hay queemarks que la experiencia es el factor principal que haqque el modelador pueda tratar los problemas de modelado de unaforma natural e intuitiva.

Cuando el modelador decide crear una libreria de componentes, es fácil saber como empezar. Los+puntos seguidesuenpaplar,dealguna forma,la metodologiaa seguir para Obtener una buena libreria. Utilizing un ejempo concreto se construira una libreria de componentes electricos pao a pao,basandose en la metodologia de programacion orientada a objetos:analisis del problema,diseño del systeme e implementacion. Se analizaran un por unocordando que la sintaxisutilizadacorresponda a la de EcosimPro.

En esteApartado severelprocesodecreaciondeuna libreriaelectricaenEcosimPro en susfases deanalisis,diseno,codificacion,creaciondegraficosy simulacion.

# 3.2.1 Análisis

Se comenzará analizarando los requisimientos que deben cumplir la libertía final. Deben identificarse los componentes y los puertos a modelar, formulándolos de la forma más precisa possible. Por exemple, en el caso de una libertía electrica simple, se van a modelar los siguides componentes:

- Fuente de tension senoidal: se caracteriza porque tiene una tension que varía de forma senoidal, concretamente:

$$
v = A \cdot \sin (2 \cdot \pi \cdot f r e q \cdot T I M E) \tag {3.1}
$$

donde:

- $\nu$ es la tension entre los bornes, y se mide en voltios (V).   
- $A$ es la amplitud que es constante.   
- freq es la Frequencia de la postal, que se mide en hercios (Hz).   
TIME es la variable independiente tiempo.

- Fuente de tension constante: su caracteristica es que emite una tension constante. Su ecuacion es:

$$
v = v _ {0} \tag {3.2}
$$

donde:

- $\nu$ es la tension entre los Bornes. Medida en voltios   
- $\nu_{0}$ es el valor constante del voltaje.

- Fuente de corriente constante: entrega una intensidad constante en el tiempo. Suección es:

$$
i = I _ {0} \tag {3.3}
$$

donde:

- $i$ es la intensidad queentarega la fuente medida en amperios (A).   
- $I_{0}$ es el valor constante de la intensidad.

- Resistencia: la tension entre sus dos extremos es proportional a la intensidad que circula por ella (Ley de Ohm).

$$
v = R \cdot i \tag {3.4}
$$

donde:

- $\nu$ es la tension entre los extremos de la resistencia.   
- $i$ es la intensidad que circula por la resistencia.   
- $R$ es el valor de la constante, llama resistencia y medida en ohmios.

- Condensador: es un dispositivo que se caracteriza porque acumula energia en su interior paraundyesentarraglaal circuito.Suecuacion es:

$$
v ^ {\prime} = \frac {i}{C} \tag {3.5}
$$

donde:

- $\nu^{\prime}$ es la derivada de la tension entre los extremos del condensador (mediada en V/s).   
- $i$ es la intensidad que circula por el condensador.   
- $C$ es la capacité del condensador, medida en faradios (F).

- Inductor: es un dispositivo electrico que almacena energia en forma de campo magnetico en su interior, para afterwards devolverla al circuito en el proceso de descarga. Su ecuacion es:

$$
v = L \cdot i ^ {\prime} \tag {3.6}
$$

donde:

- $V$ es la tension entre los extremos de la inductor.   
- $i^{\prime}$ es la derivada de la intensidad respecto del tiempo.   
- $L$ es una constante llama inductancia que se mide en henrios (H).

- Tierra: se usa como referencia de tension en un circuito. Por convenio es cero. Su explicación es:

$$
\nu = 0 \tag {3.7}
$$

donde:

- $\nu$ es la tension de tierra.

¿Qué aspectos tienen en común these dispositivos? Primeramente, todos son dispositivos de dos terminales, que se utilizes para conectar los dispositivos entre si, salvo tierra que tiene uno solo. ¿Cuáles son las variables fisicas que se van a modelar? La tensión y la corriente que circula en cadaPOSITIVO. Por tanto esnecessary definir un puerto de comunaciones que permita enlazar los differentes componentes usinga una interfaz común. Este se describe en el singularmente apartado.

# 3.2.2 Creación de terminales: clase Port

Los componentes de EcosimPro se conectan uno conOthers mediate una interfacesllamadas puertos. En ellos se define qué variables se van a partir entre los dispositivos. Su sintaxis es:

```txt
PORT nombre_puerto
declaración_de_variables
END_PORT 
```

Se create un elemento de esta clase, llama elec_port, donde se incluirá como variables la tension y la corriente. Mediente elec_port se construiñan los terminales de los dispositivos. Por lo tanto, en principio seoulda definir elec_port de lasuma forma:

```txt
PORT elec_port REAL v UNITS "V" "Tension" REAL I UNITS "A" "Intensidad" END PORT 
```

EcosimPro permite afinar mas. Se sabe que la tension es igual entre todos los componentes connectados entre si. Este se peut indicar mediante el modificador EQUAL. Asimismo, lasuma de las corrientes que entran y salen de un dato es laquia (leyes de Kirchoff), indicandose este por medio de la cláusula SUM, quodando la definccion de elec_port:

```txt
PORT elec_port EQUAL REAL v UNITS "V" "Tension" SUM REAL I UNITS "A" "Intensidad" END_PORT 
```

Supóngase que los componentes C1, C2 y C3 se conectan entre si por medio de la interfaz elec_port $p$ , como se muestra en el esquemaCEE:

Esquema de conexiones.

![](images/0576f1a93db9cfa9047025d23bec8f7686349c2196c622b19fe3ce86632784b7.jpg)  
Figura 3.1

Cuando se analiza este esquema y se tratate de tener las ecuaciones implicadas en la unión de这些东西 componentes, ¿qué haya EcosimPro internamente?

- Para la variable $\nu$ de elec_port que está modificada por EQUAL, se generan las ecuaciones:

$$
\mathrm {C} 1. p. v = \mathrm {C} 2. p. v
$$

$$
\mathrm {C} 1. p. v = \mathrm {C} 3. p. v
$$

- Para la variable $i$ de elec_port, modificada por SUM, la ecuacion es:

$$
C 1. p. i + C 2. p. i + C 3. p. i = 0
$$

Este過程o se va con mas detalle en el Capitulo 5 cuando se habe de la generacion de ecuaciones.

# 3.2.3 Creando la libreria MY_ELECTRICLIB

Para create la libreria electrica, que llamares MSY_ELECTRIC_LIB, se selecciona en el menu File la option New y a continuacion Library...tras lo qual aparece una ventana solicitando el nombre para la libreria tal como se ve en la Figura 3.2.

![](images/765fa1e0e2ca7dd8f53152832a03b4d3ad7a6e00a4501267c646e4ad565c441a.jpg)  
Figura 3.2

Creación de una nuova libertía.

Se incluira en MY_ELECTRIC_LIB el fichero port,onde se codificará elec_port, selecciónando en el menu File la.option New y la subopccion Source File..., como se muestra en la Figura 3.3.

![](images/81257d0104815ca3ffd24aa79f7c60730dbecd058755538dea8206ecbbd2b06e.jpg)  
Figura 3.4 Codificacion de elec_port.

Figura 3.3

Anadir el fichero port a MY_ELECTRIC_ LIB.

La codificacion para elec_port se muestra en la Figura 3.4.

```txt
/\*This port is used for all components of this library\*/   
PORT elec_port /\*variables declaration \*/ /\*The voltage is equal for all terminals \* connected to the same node \*/ EQUAL REAL v UNITS "V" "Voltage" /\* The sum all of currents in is equal to \* the sum all currents out \*/ SUM REAL i UNITS"A" "Current"   
END PORT 
```

A continuación se detalla este número:

- En primer lugar, se define el nombre del componente y su clase por medio de: PORT elec_port   
- Se create la variable $\nu$ , correspondiente a la tension, que es de tipo REAL y se le antepone el modificador EQUAL para indicar que todos los terminals conectados entre si tienen la mesma tension.   
- A continuación, se create la variable i, que corresponde a la corriente, de tipo REAL. Como se signaled antes, lasuma de las corrientes que entran en un ntho es igual a lasuma de las que salen,esto se indica con el modificador SUM.   
- Porultimate, se cierra la definccion de elec_port con END_PORT

# 3.2.4 Creación de los componentes

Una vez declarado el puerto, que servira como interfaz para conectar diversos componentes entre si, se abordará la codificacion de los componentes de la libreria. Paraarlo, se creará un fichero que contenga todas las definiciones de los componentes que se han decidido en la fase de diseño.

Se create un nuevo:fichero que se llamará componentstal como se muestra en la Figura 3.5. Para elo se ha seleccionado en el menu File la option New y afterwards Source File.... Yuponedescribeirel nombre se pulsa el boton de OK.

Creación del fichero components.

Figura 3.5   
![](images/b6ffdfb837ab066a4a8117a82e12875f82eae4504678e1562be9b31a9d9233c2.jpg)  
Sentido positivo para IN,y positivo para OUT.

Para definir un componente es besoino declarar los siguientes elementos:

- Los terminals:esticos se declaran por medio de elementos de la clase PORT. En el caso de la libreria MY_ELECTRIC_LIB solo se ha definido un elemento de esta clase:elec_port.Hay que declarar tantas variables tipo elec_port como terminales tenga el dispositivo.Ademásdebe definirse el sentido de la corriente para un terminal:si el sentido de entrada espositivo,seutiliza la cláusula IN;por el contrario,si el sentido espositivo para la salute se useso OUT (ver Figura 3.6).

![](images/62526a0f48d75b7295fca011ca48c67410c4839d1ad246febaec2c213fa365a7.jpg)  
Figura 3.6

![](images/43d05a3ac83f0babda80d1df45d4442bb753efe5eea1021b8a92d86fd2aadf78.jpg)

Para los componentes con un uncommono terminal se usa la交代acion:

Para los componentes con dos terminales se usa:

```txt
IN elec_port p  
IN elec_port n 
```

Donde $p$ indica el terminal positivo y $n$ el negativo. Dado que los dos terminals tienen la cláusula $IN$ , el sentido positivo de la intensidad es hacer bajo del componente paraodos.

- Los datos: son las variables que no cambian bajo de unaquia simulación. Por example: para el componente resistencia el dato está el valor de su resistencia $(R)$ , para un condensador su capacidad $(C)$ y para un inductor el valor de su inductancia $(L)$ .   
- Las variables: se definirán las indicadas en la fase de Diseño: $\nu$ para la tension e i para la intensidad.   
- Las ecuaciones: secribesirán las que rigen cada componente+junto con las que sirven para enlazar con los terminales.

La sintaxis de definccion de un componente es:

```txt
COMPONENT nombre_componente  
PORTS  
declaración_puertos  
DATA  
declaración_parámetros  
DECLS  
declaración_variables  
CONTINUOUS  
declaración_ecuaciones  
END COMPONENT 
```

Se peut omitir una sección si dentro de ella no se declares nada.

# 3.2.5 Componente resistencia

Una resistencia es un dispositivo fisico de dos terminales que se rige por la ley de Ohm: la diferencia de potencial entre sus extremos es proportorial a la intensidad que circula por ella. La constante de proportorialidad se llama resistencia, se representa por $R$ , es referencia de cada material y se mide en ohmios. A continuación, se desarrollo su modelado:

- Los TERMINALS: Tiene dos. Se declaran como ya se ha做到了 en la sección 3.2.4:

```txt
IN elec_port p  
IN elec_port n 
```

- Los datos: sólo tiene uno, $R$ (valor nominal de la resistencia). Por defecto sera de 1000 ohmios.   
- Las variables: como se hacomedado en 3.2.3,seran $\nu$ para la tensione $i$ para la intensidad.

# Las ecuaciones:

Ecuacion constitutiva: Ley de Ohm

$$
v = R \cdot i \tag {3.8}
$$

Ecuaciones de enlace con los terminales:

$$
v = p. v - n. v
$$

$$
i = p. i \tag {3.9}
$$

$$
p. i + n. i = 0
$$

La prima ecuación de (3.9) expresses que la tensión de la resistencia es la diferencia de tensión entre los terminals. Lasegunda que la intensidad que circula por la resistencia es la que entra por el terminal $p$ . La tercera ecuación establiece que la intensidad que entra por el terminal $p$ sale por el terminal $n$ . Observese que como el sentido positivo del terminal $n$ se ha definido hacía bajo, y la corriente sale por este, el signo de la intensidad sera negativo para este terminal.

En la Figura 3.7 se ve la codificacion para el componente resistencia, que se ha llamado Resistor, bajo del fichero components. Se describe a continuacion el numero:

- El componente se declares mediante la palabra clave COMPONENT.   
- Los TERMINALS SE INDICAN DENTRO DE LA SECCION PORTS.   
- Los parámetros dentro de la sección DATA. Para el caso de la resistencia sólo se define $R$ con un valor de 1000.   
- Las variables Dentro de la seccion DECLS. Solo son necessities $\nu$ para la tension e i para la intensidad.   
Las ecuaciones dentro de la seccion CONTINUOUS.   
- La declaración finaliza con END COMPONENT.

# Figura 3.7

Códio para el componente resistencia (Resistor).

```txt
COMPONENT Resistor   
PORTS /\* terminals declaration \*/ IN elec_port p IN elec_port n DATA /\* parameters declaration \*/ REAL R=1000 UNITS "Ohms" "Resistance" DECLS /\* component variables declaration \*/ REAL v UNITS "V" "Voltage" REAL i UNITS "A" "Current" CONTINUOUS /\* This equation links the component ports \*/ p.i+n.i=0 /\* These equations link the component with its ports \*/ v=p.v-n.v i=p.i /\* Components equations \*/ v=R\*i   
END COMPONENT 
```

# 3.2.6 Componentes condensador e inductor

Las declaraciones de los componentes condensador e inductor tienen various+puntos de similitud con resistencia como se ve a continuacion:

- Los TERMINALS: tienen dos. Se declaran de igual forma que para la resistencia.

```txt
IN elec_port p  
IN elec_port n 
```

- Los datos: sólo tiene un dato cada uno de ellos.

- $C$ para el condensador (valor nominal del condensador) que por defecto sera de $10^{-6}$ Faradios.   
- $L$ para la bobina (valor nominal de la bobina). Por defecto $10^{-3}$ Henrios.

- Las variables: como se hacomedado para la resistencia seran $\nu$ e $i$ .   
Las ecuaciones:

Ecuacion constitutiva para el condensador:

$$
v ^ {\prime} = \frac {i}{C} \tag {3.10}
$$

Ecuacion constitutiva del inductor:

$$
\nu = L \cdot i ^ {\prime} \tag {3.11}
$$

Ecuaciones de enlace con los terminales (son las mismas que para la resistencia):

$$
v = p. v - n. v
$$

$$
i = p. i \tag {3.12}
$$

$$
p. i + n. i = 0
$$

En las Figura 3.8 y Figura 3.9 se pueda ver el número para el condensador y el inductor, Respectivamente.

COMPONENT Capacitor  
PORTS  
/* terminals declaration */  
IN elec_port p  
IN elec_port n  
DATA  
/* parameters declaration */  
REAL C=1e-6 UNITS "F" "Capacitance"  
DECLS  
/* component variables declaration */  
REAL v UNITS "V" "Voltage"  
REAL i UNITS "A" "Current"  
CONTINUOUS  
/* This equation links the component ports */  
p.i+n.i=0  
/* These equations link the component with its ports */  
v=p.v-n.v  
i=p.i  
/* Component equations */ $v^{\prime} = i / C$ END COMPONENT

Figura 3.8

Códio para el componente condensador (Capacitor).

Figura 3.9   
```txt
Códio para el componente bobina (Inductor). 
```

```txt
COMPONENT Inductor   
PORTS /\* terminals declaration \*/ IN elec_port p IN elec_port n   
DATA /\* parameters declaration \*/ REAL L=1e-3 UNITS "H" "Inductance"   
DECLS /\* component variables declaration \*/ REAL v UNITS "V" "Voltage" REAL i UNITS "A" "Current"   
CONTINUOUS /\* This equation links the component ports \*/ p.i+n.i=0   
\*/ These equations link the component with its ports \*/ v=p.v-n.v i=p.i   
\*/ Component equations \*/ V=L\*i'   
END COMPONENT 
```

# 3.2.7 Componente fuente de tension

Se peut de voir que la déclaration de las fuentes de tension constante y senoidal compare various+puntos de similitud con los componentes anteriores.

- Los TERMINALS: Tiene dos. Se declaran tal como se indica en la sección 3.2.3.

IN elec_port p

IN elec_port n

- Los datos: se indicatern los datos para cada fuente.

— Fuente constante: solo tiene un parámetro, la tension $V_{0}$ .   
— Fuente senoidal: tiene dos parámetros, la amplitud $A$ y la Frequencia freq.

Las variables: como en lo casos anteriores, seran $\nu$ e i.   
Las ecuaciones:

Ecuacion constitutiva para la fuente constante:

$$
v = V _ {0} \tag {3.13}
$$

Ecuacion constitutiva de la fuente senoidal:

$$
v = A \cdot \sin (2 \cdot \pi \cdot f r e q \cdot T I M E) \tag {3.14}
$$

donde:

freq es la Frequencia de la senal.

$A$ es la amplitud.

— Ecuaciones de enlace con los terminales (son las mismas que para los componentes anteriores):

$$
\nu = p. \nu - n. \nu
$$

$$
i = p. i \tag {3.15}
$$

$$
p. i + n. i = 0
$$

En la Figura 3.10 se muestra el número para la fuente de tension constante y en la Figura 3.11 el número para la fuente de tension senoidal.

```txt
COMPONENT VC   
PORTS /\* terminals declaration \*/ IN elec_port p IN elec_port n   
DATA /\* parameters declaration \*/ REAL V0=5 UNITS "V" "Voltage"   
DECLS /\* component variables declaration \*/ REAL v UNITS "V" "Voltage" REAL i UNITS "A" "Current" CONTINUOUS /\* This equation links the component ports \*/ p.i+n.i=0 /\* These equations link the component with its ports \*/ v=p.v-n.v i=p.i /\* Component equations \*/ v=V0   
END COMPONENT 
```

```txt
COMPONENT VS   
PORTS /\* ports declaration \*/ IN elec_port p IN elec_port n   
DATA /\* parameters declaration \*/ REAL A=220 UNITS "V" "Amplitude" REAL FREQ=50 UNITS "Hz" "Frequency" REAL PI=3.1415926   
DECLS /\* component variables declaration \*/ REAL v UNITS "V" "Voltage" REAL i UNITS "A" "Current"   
CONTINUOUS /\* This equation links the component ports \*/ p.i+n.i=0 /\* These equations link the component with its ports \*/ v=p.v-n.v i=p.i   
/\* Component equations \*/ v=A\*sin(2\*PI\*FREQ\*TIME)   
END COMPONENT 
```

# Figura 3.10

Códio para la fuente de tension constante (VC).

# Figura 3.11

Códio para la fuente senoidal (VS).

# 3.2.8 Componente fuente de corrente constante

Esta fuente de corriente constante se caracteriza porentargar siempre una corriente constante. Sus caracteristicas son similares a las de los componentes anteriores.

- Los TERMINales: Tiene dos. Se declaran como seIFO en la seccion 3.2.3 de la siguiente forma:

IN elec_port p

IN elec_port n

- Los datos: sólo tiene un dato que es $I_0$ (valor de la corriente), cuando valor por defecto es 1 A.   
Las variables: como se hacomedado en 3.2.3 seran $\nu$ e i.   
Las ecuaciones:

Ecuacion constitutiva:

$$
i = I _ {0} \tag {3.16}
$$

Ecuaciones de enlace con los terminales:

$$
v = p. v - n. v
$$

$$
i = p. i \tag {3.17}
$$

$$
p. i + n. i = 0
$$

El número se muestra en la figura",[25]

Figura 3.12

Códio para Fuente de corriente constante (IC).

```c
COMPONENT IC
PORTS
	/* terminals declaration */
	IN elec_port p
	IN elec_port n
DATA
	/* parameters declaration */
	REAL I0=1 UNITS "A" "Current"
	DECLS
	/* component variables declaration */
	REAL v UNITS "V" "Voltage"
	REAL i UNITS "A" "Current"
	CONTINUOUS
	/* This equation links the component ports */
	p.i+n.i=0
	/* These equations link the component with its ports */
v=p.v-n.v
	i=p.i
	/* Component equations */
i=-10
END COMPONENT 
```

# 3.2.9 Componente tierra

El componente Tierra tiene solo un terminal y se caracteriza porque su tension es siempre cero. Su descripción es laARRY:

- Los TERMINALS: Tiene uno. Se declara como se indica en la sección 3.2.3 de la siguiente forma:

IN elec_port p

- Los datos: noiene parámetros.   
- Las variables: como se hacomedado en 3.2.3 seran $\nu$ e $i$ .   
Las ecuaciones:

Ecuacion constitutiva:

$$
\nu = 0 \tag {3.18}
$$

Ecuaciones de enlace con el terminal:

$$
v = p. v \tag {3.19}
$$

$$
i = p. i
$$

En la Figura 3.13 se puede ver el número para implementar este componente.

COMPONENT Gnd   
PORTS /\* ports declaration \*/ IN elec_port p   
DECLS /\* component variables declaration \*/ REAL v UNITS "V" "Voltage" REAL i UNITS "A" "Current" CONTINUOUS /\* This equation links the component ports \*/ $v = p.v$ i=p.i   
/\* Component equations \*/ $v = 0$ END COMPONENT

Figura 3.13

Códio para Tierra (Gnd).

# 3.2.10 Refinamento de los componentes

Se pueda observar que en loscottigosde los componentes anteriores se han repetido muchas lineas iguales. $\text{已}$ Existe una forma de evacraresto?Afortunamente,la metodologia de MOO proportionscna el mecanismo de herencia,mediante el qual es possible definir elementos genricos que contengan todas lascharacteristicacomunes de un Conjunto de dispositivos y despues declarar classes especializadas.

Utilizando el mecanismo de abstracción, se va a definir un componente générico de dos TERMINales, que posteriormente se usa para construir todos losdemás.

Para no repetircede, se create la clase abstracta TwoPins que incluira todas las caracteristicas comunes de los componentes de dos terminales, que son:

- Tienen dos terminales, que se declaran como:

```txt
IN elec_port p  
IN elec_port n 
```

Las variables son $\nu$ para la tension e $i$ para la corrente.   
- Sólo se writes en las ecuaciones que relacionan los puertos entre y las variables $\nu$ e $i$ con los puertos $p$ y $n$ .   
- Se declares como un componente abstracto por tanto no se pueda instanciar por medio de la palabra reservada ABSTRACT que se antepone a COMPONENT.

La diferencia entre TwoPins yrialquier otro componente es que aquel no incluye ni paramerospecificos de cada componente ni la ecuacion constitutiva.En la Figura 3.14 esta codificado TwoPins (dontro del fichero components).

Figura 3.14

Córgido para TwoPins

```txt
ABSTRACT COMPONENT TwoPins   
PORTS /\* ports declaration \*/ IN elec_port p IN elec_port n   
DECLS /\* component variables declaration \*/ REAL v UNITS "V" "Voltage" REAL i UNITS "A" "Current"   
CONTINUOUS /\* This equation links the component ports \*/ p.i+n.i=0   
/\* These equations link the component with its ports \*/ v=p.v-n.v i=p.i   
END COMPONENT 
```

Ahora, la definacion de los componentes de dos terminales se simplifica. Todos derivan de TwoPins (y por tanto heredan puertos, variables y ecuaciones) por medio de la clausula IS_A. Solo hay que incluar las caracteristicas especillas de cada componente. Por exemple para una resistencia son $R$ y la Ley de Ohm. En la Figura 3.15 se pueda ver la nuevo codificacion para Resistor.

En las Figura 3.16 a Figura 3.20 se ve la codificacion de los nuevo componentes Capacitor, Inductor, de la fuente constante de tension (VC), de la fuente de tension senoidal (VS) y de la fuente de corriente constante (IC). Observese que como el componente Gnd es de un uncommon terminal no pueda derivar de TwoPins y por tanto no se modifica.

```txt
COMPONENT Resistor IS_A TwoPins  
/* We need to declare only the new variables and equations:  
* R  
* v=R*i  
*/ DATA  
/* parameters declaration */  
REAL R=1000 UNITS "Ohms" "Resistance"  
CONTINUOUS  
/* component equations */  
v=R*i  
END COMPONENT 
```

Figura 3.15

Códio para Resistor  
que deriva de TivoPins

COMPONENT Capacitor IS_A TwoPins   
/\* We only need to declare the new variables and equations: C $\star$ $v^{\prime} = i / C$ \*/ DATA /\* parameter declaration \*/ REAL C=1e-6 UNITS "F" "Capacitance" CONTINUOUS /\* component equations \*/ $v^{\prime} = i / C$ END COMPONENT

Figura 3.16

Cólico para Capacitor.

COMPONENT Inductor IS_A TwoPins   
/\* We need to declare only the new variables and equations: $\star$ L $\star$ $v = L*i^{\prime}$ \*/ DATA /\* parameter declaration \*/ REAL L=1e-3 UNITS "F" "Inductance" CONTINUOUS /\* component equations \*/ $v = L\star i^{\prime}$ END COMPONENT

Figura 3.17

Implementación del componente Inductor.

COMPONENT VC IS_A TwoPins   
/\* We need to declare only the new variables and equations: $\star$ V0 $\star$ $v = v0$ \*/ DATA /\* parameter declaration \*/ REAL V0=5 UNITS "V" "Voltage" CONTINUOUS /\* component equations \*/ $v = v0$ END COMPONENT

Figura 3.18

Códio para la fuente de tension constante.

# Figura 3.19

Implementación para la fuente de tension senoidal.

```txt
COMPONENT VS IS_A TwoPins   
/\*We need to declare only the new variables and equations: \* A Freq \* PI \* v=V0 \*/ DATA /\* parameter declaration \*/ REAL A=220 UNITS "V" "Amplitude" REAL Freq=50 UNITS "Hz" "Frequency" REAL PI=3.1415926 CONTINUOUS /* component equations \*/ v=A\*sin(2\*PI\*Freq\*TIME)   
END COMPONENT 
```

# Figura 3.20

Implementacion para una fuente de intensidad constante.

COMPONENT IC IS_A TwoPins   
/\*We need to declare only the new variables and equations: $\star$ I0 $\star$ i=-IO $\star$ /\* DATA /\* parameter declaration \*/ REAL I0=1 "Corriente (A)" CONTINUOUS /\* component equations \*/ i=-IO   
END COMPONENT

# 3.2.11 Construccion de un circuito a partir de los componentes

Hasta ahora se han definido los componentes y se ha explicado como se implementan. El asignante bajo se está conectar dichos componentes entre si para formar circuitos tan complejos como quiera. EcosimPro proporcióna sentencias para poder conectarlos.Esta idea se desarrollara a continuación con un exemple a partir de la libreria MY_ELECTRIC_LIB.

En la Figura 3.21 se可以选择 ver un circuito que se va a construir mediante los componentes disparrollados en los apartados anteriores. Los elementos que se muestran son:

Las resistencias: $r1,r2$ y $r3$ (todas con un valor de $R = 500$ ).   
- El condensador: $c1$ (con $C = 1e - 3$ ).   
- La fuente de tension constante: $\nu c$ (con $V_{0} = 10$ ).   
- El componente tierra: $g$ .

Para poderimilaresteejemplo,primero se va acriaruna newa libreriaque se llamar My_ELECTRIC_TESTLIB, tal como seizo en la section 3.2.3.Se anadiréel fichero sample1 quecontendrarelcgo para la simulación.

Figura 3.22   
![](images/8a93373cf5a98d6c9d9240583ac7faf23edeb818bb32e9803d97c82b9a1c094a.jpg)  
Circuito de prueba de libreria MY ELECTRIC_LIB.

Figura 3.21

Para indicar que se usa la libreria MY_ELECTRIC_LIB se utilizes la cláusula USE con la sintaxis:

USE nombre-librería

Esta sentencia debe造血birse antes de la definacion del componente. Este se declarar con el nombre sample1. Para declarar los componentes y como esan connectados se utilizes a seccion TOPOLOGY, con sintaxis:

```python
COMPONENT nombre_componente
TOPOLOGY
    Declaración de elementos
    Declaración del enlace entre los elementos
END COMPONENT 
```

A continuación, dentro de la sección TOPOLOGY se declaran las tres resistencias, el condensador, la fuente de tension constante y tierra $(T)$ (ver Figura 3.22). Observese que para create una variable de tipo resistencia se写道: "Resistor nombre ( lista de parámetros aATTER)". Para lasDEMásvariables el proceso es anagogo.

```c
/\*The clause "USE" declares the libraries to import\*/ USE MY_ELECTRIC_LIB   
COMPONENT sample1 TOPOLOGY /\*CIRCUIT ELEMENTS DECLARATION \*/ Resistor r1 (R=500) Resistor r2 (R=500) Resistor r3 (R=500) Capacitor c1 (C=1e-3) VCvc(V0=10) Gnd g 
```

Utilización de la librería MY_ELECTRICLIB.

Una vez declarados los elementos, esnecessary describir como se enlazan entre si, para elo se utilizes CONNECT queiene la sintaxis:

CONNECT elemento1terminal1 TO elemento2-terminal2

De estaforma paraconectarelterminal-，que correspondedon $n$ ,del elementor $r1$ con el terminal $^+$ ，que correspondede $p$ ,de $r2$ (tal como se muestra en Figura 3.21),es necessarioCBSRCTr1.nTO r2.p

Se repetirá el proceso hasta enlazar todos los elementos. El númerocomedado se muestra en la Figura 3.23.

Figura 3.23

Cólico para sample1.

```txt
/\* The USE clause declares the libraries to import\*/   
USE MY_ELECTRIC_LIB   
COMPONENT sample1   
TOPOLOGY   
/\*CIRCUIT ELEMENTS DECLARATION \*/   
Resistor r1 (R=500)   
Resistor r2 (R=500)   
Resistor r3 (R=500)   
Capacitor c1 (C=1e-3)   
VC vc (V0=10)   
Gnd g   
/\* ELEMENTS CONNECTIONs \*/   
\*/ Connect source to:   
\*r1   
\*g   
\*/   
CONNECT vc.p TO r1.p   
CONNECT vc.n TO g.p   
\*/ Connect r1 to:   
\*r2   
\*r3   
\*/   
CONNECT r1.n TO r2.p   
CONNECT r1.n TO r3.p   
\*/ Connect r3 to:   
\*c1   
\*/   
CONNECT r3.n TO c1.p   
\*/ Connect Ground to:   
\*r2   
\*c1   
\*/   
CONNECT r2.n TO g.p   
CONNECT c1.n TO g.p 
```

END COMPONENT

Para similar el componente sample1 se proce de la asigniente forma: primero se compila; posteriormente se create la particion por defecto; porultimate se anade un experimento. Es decide, el本身就是 procedimiento seguido para cualquier componente realizado en el Capitulo 2.

Una vez realizada la simulaciónSEOuenOCRarsealgunosresultados.EnlaFigura3.24 se muestrauna grfica para la corriente que sale del terminal $p$ de la fuente de tension (observeseque comoINdefiniele sentidopositivode la corrientehaciaadentroyesta sale,entaraportanto signo negativo)comparada conla corrientequeenta porelterminal $p$ de $r1$

Figura 3.24   
![](images/1cd563bb3d67a53fca77a56f1f925cb11fab8c20823abac288b3eefa58221bf5.jpg)  
Gratica para comparar $r1.i\gamma v.c.i$

En la Figura 3.25 se pueda observar el valor de la tension para $r1.n$ , $r2.p$ y $r3.p$ , que deben ser iguales, gracias a la cláusula EQUAL de los puertos de conexiones.

![](images/d299a03327ce431776a9b06aac34d747aff38791ee1fe7a8ababd38bd6207af3.jpg)

![](images/266e31122bdc94fa350d7ffc5b1bfd2c909b2f9bb2befad3803039871bba9817.jpg)

Figura 3.25   
![](images/da774e36ac754227985f014103999df540e9ea28848626eb485210db672de9c7.jpg)  
Tensión en r1.n, r2.p y r3.p.

# 3.2.12 Cmo asociar iconos a los componentes

Se ha visto la posibiliad de create librarias de forma textual y a partir de ellas elaborar componentes mas complejos. Además, EcosimPro proportora una herramienta para poder asignar iconos a los componentes de la libreria. Así pueda definirse componentes mas complejos, using solo los iconos de las librarias y las conexiones entre ellos, obtiénéndose

una mayor velocidad de descrollo. El compiling de EcosimPro seonga de traducir los symbolos graficos y sus conexiones en el número adecuado, evitando todo este processo al usuario. En esteApartado se va a的方式来 ser un icono a cadaelemento de la libreriaMY_ELECTRICLIB.

Para create los iconos de los componentes de la librería MY_ELECTRIC_LIB, se proce de lasuma forma:

1. SeLECTIONAR la librería, como se muestra en la Figura 3.26

![](images/d6d231dda8080046ea45b4f5b538d2ff7ab0dae98a7b5f06f9666e1096213ec7.jpg)

![](images/03f42058fdd837446b3082a702404b47cd59c87126d2414dca24ca23be925ca0.jpg)

2. En la barra de herramientos se haceblick sobre el icono que está rodeado de circulorojo, como se ve en la Figura 3.27:

![](images/68e9afb966a3543cf46b7944ab8896d8c268249441db322e08570f9e9db2f222.jpg)

![](images/7b64635706bd0c74ee8f3a66256603703e85e97c8bbfae36afae97fd97109526.jpg)

3. Aparecerá un cuadro de dialogo, donde se selección el componente al que se le quiere asociar el icono (Figura 3.28). Se empezará con elec_port, haciendoblick sobre su nombre. Pulsando OK, se muestra un cuadro de dialogo donde se seleccionara el color para el puerto. En este ejemplo se ha escogido el rojo.

![](images/127800ad963336709d8eda4c6125472ccf14bbbf7cbd84e2af030527ed96c57c.jpg)

![](images/3bd5f24420ae8eea7815efea91cf7b699ad3d60ab12627d28d4baa79fbe7523f.jpg)

4. Se pulsa OK en cuadro de dialogo, Figura 3.29. Aparecerá el icono para elec_port en el panel inferior de EcosimPro, como se muestra en la Figura 3.30 a la izquierda.   
5. Se creará el icono correspondiente a Resistor. Procediendo como en el paso 2, se seleccióna Resistor en el cuadro de dialogo de la Figura 3.28 y aparecerá el lienzo de dibujo que se muestra en la Figura 3.30 derecha.

![](images/58605c6e8674d23cc83b2fa2af4a5798e65e16c5a8d48da0328cc79e8a7e656a.jpg)  
Figura 3.29

Selección del color para elec_port.

![](images/4a5dd603d5c8f0185878030cd8c4dfc6899a2b3414552b819fced8dc90791a31.jpg)  
Figura 3.30

Icono createo para elec_port y lienzo de dibujo.

La barra de herramrientas situada a lacke del lienzo de dibujo se usa para construir los iconos asociados a los componentes. Antes de continuar, se van a explicar sus elementos:

![](images/602be9eecf1cdbd8a747e55fc1c4c8434fecb1f7fd7f1dbc0ebda4b2e4e19574.jpg)

Su finalidad es poder seleccionar componentes.

![](images/2d9668602a388d2a6a5788346db02ec5c52bdab12b21692cb7e2a8395cac901c.jpg)

Se utilizes para create enlaces entre componentes, que corresponde a la sentencia CONNECT.

![](images/05373fdb1b3bc3a23f1ff5fc0e2e46a76d32b2170cb78c691f178bbff6f54861.jpg)

Pinta lineas rectas.

![](images/ca579ab78b397ae38f7353883850b33340fcfcb126abfb1e7ce5979ba18f99c1.jpg)

Dibuja lineas horizontally o verticals.

![](images/7a0f3a16b7cf1c61a20b64a9f47acb1e570bbe13fbfe9fd5e83c7d4526d627ce.jpg)

Dibuja lineas poligonales abiertas o cerradas.

![](images/94905b02a10ae9512a6b79a1152e0b83d0577cf75eebfad8da47fd128a6e68b3.jpg)

Crea curvas de Bezier.

![](images/bf40300040ffa32986656c0b1900f3379654b10c71b2dc342ae08009780d7197.jpg)

Dibuja un poligono cerrado con color de relleno.

![](images/82d1e4bb304f140f7dfddf55bbe1e58c438ccd1faec6353a51ba9c080ef220b0.jpg)

Crea un cuadrado con color de relleno.

![](images/1680ab02e671440c1b8ee1c254e82c645f0ecc111cf7e6a36a271859d7dfbac4.jpg)

Dibuja un rectangulo con color de relleno.

![](images/7b0b4a7fb36fd78bb8c4c398e7adcfa50175864a2448f092de8e78d13441352e.jpg)

Dibuja un circulo con color de relleno.

![](images/2fae33ee6b03f223e1c210f856b66282fbc4c5c7ec57df399181b77190ce09ab.jpg)

Dibuja una ellipse con color de fondo.

![](images/833a33b39ce22dafc46b401ac9526a10480ca84a370132dc536ebbc7c245a34a.jpg)

Dibuja curvas de Bezier con relleno.

![](images/e0a9780af1173262abe0b4cb2cde2919a8cf1980941fb684fdf0a17a1bf22754.jpg)

Escribexto.

![](images/453df9077deebb7245296d20abf0410081dc5767bfe799f07616a0d89b1e1d48.jpg)

Inserta unaImagen contentida en un fichero.

6. Para create el icono de Resistor los pasos son:

- Se borra el rectángulo de borde negro que aparece en la Figura 3.30 (se hace click con el botón de la derecha sobre el, apareciendo el menu contextual y se seleccióna delete).   
- Se create un rectangle horizontal de dimensiones $5 \times 3$ . Su color de relleno se selección por medio del menu contextual con laopycn Fill Properties...   
— En el cuadro de dialogo anterior, se pincha sobre el botón de color negro y aparece un cuadro de selección del color. Se escoge el verde y después se pulsa OK, Figura 3.29.   
— El puerto $p$ se mueve a la izquierda de Resistor, el n a la derecha.   
- Se pinta sobre Resistor una R de fuente Arial,uhnio 12 y estilo negrita, como en la Figura 3.31.   
— Arrastrando la R hasta situarla sobre el rectangulo, centrandola (si hace falta se pueda desactivar el ajuste a la rejilla mediante el botón de la barra de herramientos superior. Para volver a activar el ajuste se pulsa de nuevo sobre este botón).

![](images/6dff058fea684d925f3e274283b022757fa8fbb1d89314afdc846e0bad1b6904.jpg)

- Se trazan dos rectas horizontales para unir los terminales $p$ y $n$ con el rectangle.   
- Porultimate, secribe losvinculos $+\mathrm{y}-$ sobre los puertos $p\mathrm{y}n,$ ,respectivamente.Con fuente Arial,tamano 12 y negrita.

Escritura de una R para situarla sobre Resistor.

![](images/279bc31fa1cd31872c0483fe35d2ab52b9d4e04483a930b4773b805553c8a6a2.jpg)  
Figura 3.31

El dibujo queda como se muestra en la Figura 3.32:

![](images/774e3d755fc1610f7952662bff651fc94fefa04898de682118d37f7d5c5aeb39.jpg)  
Figura 3.32 Icono para Resistor.

7. Para Inductor se realiza el mesmo proceso, sustituyendo la R por una L, quedando como se muestra en la Figura 3.33:

![](images/dc5edcb991683a010ae8c420727907edf8f5bf688d29a8e615be485b9a10309e.jpg)  
Figura 3.33 Icono para Inductor.

8. Para Capacitor se van a utiliser dos linés verticals con un grosor de 2 (que se selecciónará hacerlick sobre cada una de ellas y escogiendo la optación del menú contextual Line Properties... en la Figura 3.34, izquierda. Ahora aparece el cuadro de dialogo de la Figura 3.34 derecha y en el se seleccióna el grosor. El icono de Capacitor, ya terminado, se muestra en la Figura 3.35.

![](images/2913e0953dede761cc9246301482c517ff2ad010e095b8e4b885072ded07a192.jpg)  
Figura 3.34   
Seleccion del menu contextual para   
combiar el grosor de la linea.

9. En las figuras siguientes se muestran los iconos para fuente de tension constante, fuente de tension senoidal, fuente de corriente constante y Gnd. Observese que en la Figura 3.41 se ha utilisé una curva de Bezier para pintar la funcionaartobral del círculo verde.

![](images/fe1658f731c2d8009934cd9dcd12f4ceab103b771edb48719bc30b6126763e20.jpg)  
Figura 3.35 Iconos de Capacitor, VC, VS, IC y Gnd.

# 3.2.13 Construccion de un circuito de forma grifica

En esteApartado se explicaré el procedimiento que debe seguirse para construir y simular un circuito a partir de los iconos de la librería MY_ELECTRIC_LIB. En concreto, se va a similar un circuito compuesto por:

- Una fuente de corriente constante, ic.   
- Dos resistencias (Resistor), $r1$ y $r2$ .   
- Un condensador (Capacitor), c.   
- Tierra $(Gnd),g$

El circuito tendrá dos mallas: en la prima estaran $ic, r1$ y $r2$ ; en la segunda $r2$ y $c$ . Los pasos a seguir son:

1. Se selección MY_ELECTRIC_LIB en el panel superior izquierda.   
2. En la barra de herramientos superior en vista, se elige Schematic View.   
3. En el menu File se escoge la option New y se selecciona Schematic en el submenu, Figura 3.36. En Library, se elige MY_ELECTRIC_LIB_SAMPLES y como Name se writesample2. Se pulsa OK y se create el lienzo donde se han delearvar los iconos de los componentes.

Creación del fichero sample2 en MY_ELECTRIC_LIB_SAMPLES.

Figura 3.36   
![](images/cbb02db1e756201045ddd637155b36f46dafb10826e4a3f8f649d795bb2e7ec5.jpg)  
Disposition de los componentes en el panel de dibujo.

4. Para create el circuito se pincha en el panel donde se encuentran los componentes y se arrastran hasta depositarlos en el panel de dibujo. Los componentes se han dispuesto como se ven en la Figura 3.37.

![](images/5480af76929bbd19c1a98123c9f0f2da51391a6cdbccbebde342c1390b88120a.jpg)  
Figura 3.37

Se explicaran ahora los elementos de la barra de herramientos, situada en la parte inferior de la ventsa:

<table><tr><td>G</td><td>Ajusta los correctores para que Sean horizontales y verticales.</td></tr><tr><td>G</td><td>Ajusta los puertos a la revilla (Grid).</td></tr><tr><td>G</td><td>Gira un ángulo libre el icono.</td></tr><tr><td>G</td><td>Gira 90° hacía la izquierda el icono.</td></tr><tr><td>G</td><td>Gira 90° hacía la derecha el icono.</td></tr><tr><td>G</td><td>Obtiene el simétrico del componente.</td></tr><tr><td>B</td><td>Agrupa componentes.</td></tr><tr><td>B</td><td>Desagrupa componentes.</td></tr><tr><td>B</td><td>Alinea iconos a la izquierda.</td></tr><tr><td>B</td><td>Alinea iconos al centro.</td></tr><tr><td>B</td><td>Alinea iconos a la derecha.</td></tr><tr><td>B</td><td>Alinea iconos arriba.</td></tr><tr><td>B</td><td>Alinea iconos en el medio.</td></tr><tr><td>B</td><td>Alinea iconos bajo.</td></tr><tr><td>B</td><td>Distribuye horizontalmente.</td></tr><tr><td>I</td><td>Distribuye verticalmente.</td></tr><tr><td>I</td><td>Hace que todos los componentes tengan el myself ancho.</td></tr><tr><td>I</td><td>Hace que todos los componentes tengan el myself alto.</td></tr><tr><td>I</td><td>Hace que todos los componentes tengan el myself ancho y alto.</td></tr><tr><td>I</td><td>Trae un icono delante de otro.</td></tr><tr><td>I</td><td>Lleva a un icono detrás de otro.</td></tr><tr><td>I</td><td>Lleva a un icono delante de todos.</td></tr><tr><td>I</td><td>Lleva a un icono detrás de todos.</td></tr></table>

5. Deben girarse $90^{\circ}$ hacía laresha ciecha los iconos IC1,Resistor2 y Capacitor1 para que el puerto positivo quede mirando hacía arriba.Ver Figura 3.38.

El panel de dibujos 下午 de girar los componentes.

![](images/8c3e2c6e90cdaec95dcc3510608d8e96b0f2d960e9f223c6c67b8d4c7c63e336.jpg)  
Figura 3.38

6. Se cambian los nombres y los valores para los iconos:

- Resistor1 se llamará $r1$ ( $R = 500$ ohmios).   
- Resistor2 se llamará $r2$ ( $R = 500$ ohmios).   
Capacitor1 se llama $c$ ( $C = 1\mathrm{e} - 3$ Faradios).   
- $IC1$ se llama ic ( $I_0 = 1$ Amperios).   
Gnd1 se llamará g.

Para hacer este cambio se pincha dos veces en Resistor1, apareciendo el cuadro de dialogo que se muestra en la Figura 3.39. En Name se writes $r1$ y en $R$ 500,después se pulsa OK para acceptar los valeurs. A continuación se repite el proceso para losdemás,queando el circuito como se muestra en Figura 3.40.

Cuadro de dialogo parachangiar las propiedades de Resistor1.

![](images/0d63ea26f826d1dbe618b93f1abaecadd3a5f40959ca6167648f43af03aa1ac9.jpg)  
Figura 3.39

7. Para enlazar el puerto $p$ de $ic$ con el puerto $p$ de $r1$ , se procede de lasuma materia: se pulsa en

![](images/0c77ab0873615616b07803fbb20f06eb54600d156de880367c55555ded027f14.jpg)

El ratón se sitúa sobre el puerto $p$ de $ic$ hasta que aparezca un ancla, en este momento se haceblick.A continuación,se desplaza el ratón hacía arriba hasta situarse a la mesma

![](images/86cf8a3ce9b41c9764f1f7f0dd2db18897d7276f80ab4279d43728278f31418f.jpg)  
Figura 3.40 Circuito con los nombres y parámetrosambiados.

altura de puerto $p$ de $r1$ , se haceblick de nuevo. Porultimate,se desplaza el raton hasta situarse sobre el puerto $p$ de $r1$ .Cuando aparezca una nuova ancla se pulsa el raton y se establiece el camino.Ver Figura 3.41.

![](images/a688a7896b5eb40613c42a1c99fde37dca09e5b982b33ef18a1fb352fea3d0c6.jpg)  
Figura 3.41 Enlace entre el puerto p de ic y el puerto p de r1.

8. Se repite el proceso enlazando los siguientes puertos:

<table><tr><td>Componente 1</td><td>Puerto 1</td><td>Componente 2</td><td>Puerto 2</td></tr><tr><td>r1</td><td>n</td><td>r2</td><td>p</td></tr><tr><td>r1</td><td>n</td><td>c</td><td>p</td></tr><tr><td>g</td><td>p</td><td>ic</td><td>n</td></tr><tr><td>g</td><td>p</td><td>r2</td><td>n</td></tr><tr><td>g</td><td>p</td><td>c</td><td>n</td></tr></table>

Elresultado sepuedervenlaFigura3.42

Circuito ya conectado.

Figura 3.42   
![](images/32b2673e076b1283b919b3830b672deae87721ad28722775c2ddfcf5ca8e2256.jpg)  
En la Figura 3.43 se pueda ver las corrientes que circularan por $ic, rc1, rc2$ y $c$ , afterwards de la simulación:

Corrientes para ic, r1, $r2\mathrm{y}c$

![](images/f477f98467f18f5f7e11bf26b51b1bcc02834390459e6178fc66d785e4266ab6.jpg)  
Figura 3.43

# 3.2.14 Control de versiones de la libreria

EcosimPro dispone de un mecanismo de control de versiones, con el qual es posible asignar a cada libreia una version para despues utilizesas con la clausula USE de forma condidional.

Cuando se create una libreria, EcosimProañade el fichero version.el donde se almacena la informacion de la version. La estructura de este fichero es la asignante:

- Version: toda libreria constará de uno número de version con el formattingístico: "Número什么意思". Ambos número son enteros positivos.   
- Fecha: contiene la Fecha de creación con formatting libre.   
- Autor: almacena el nombre del autor en formato libre.   
- Comentarios: ¿qué se writescribe cualquier commentario que se considere Opronto. Se utilizes el significo al final de cada linea para indicar que el commentario continua en lasiguiente.

En la Figura 3.44 se puede ver el contenido de version.el para la libreria MY_ELEC-TRIC_LIB.

```txt
-- Define the version, date, author and comments associated to this library
#LIBRARY_INFO
#VERSION = "1.0"
#DATE = "2008/01/10"
#AUTHOR= "ABP"
#COMMENTS= "This library is version 1.0 \
It contains some samples of components \
to show how to build a library"
END #LIBRARY_INFO 
```

Figura 3.44

Contenido del fichero version.el.

Por medio de USE se puedaEARqueversionde la librera cargar:

```txt
USE nombre_librería VERSION "Número_mayor.número_menor" 
```

Asi por, ejemplo para cargar la version 2.3 de la librería MY_LIB, se utilizes:

USE MY_lib VERSION "2.3"

# 3.3

# Creación de una libreria mecánica

En esteApartado se creara una librería mecnica sobre una coordenada,la $x$ .Lasvariables fisicas deinteresseranla posicion $(x)$ ,la velocidad $(\nu)$ ,la acceleration $(a)$ ,la masa $(m)$ y la fuerza $(f)$

A diferencia del exemple anterior, se supone que existe un sistema de referencia. Las fuerzas se consideran positivas en el sentidocreamente de la coordenada $x$

# 3.3.1

# Análisis de los componentes

- Muelle: es un disposativo de dos terminales en los que la fuerza que ejercce en sus extremos es proporcional a la distancia entre ellos (Ley de Hooke). Si $x0$ y $x1$ son las

coordenadas de los extremos y $k$ es la constante del muelle (de unidades $\mathrm{N / m}$ ), las fuerzas en sus extremos son:

$$
F _ {0} = - k \cdot \left(x _ {0} - x _ {1}\right) \tag {3.20}
$$

$$
F _ {1} = - k \cdot \left(x _ {1} - x _ {0}\right)
$$

Se observa que:

$$
F _ {0} + F _ {1} = 0 \tag {3.21}
$$

- Rozamiento viscioso: es un dispositivo de dos terminales. Se caracteriza porque la fuerza que ejercce en sus extremos es proportional a la diferencia de velocidades entre sus extremos. Sus ecuaciones son:

$$
F _ {0} = - b \cdot \left(x _ {0} ^ {\prime} - x _ {1} ^ {\prime}\right) \tag {3.22}
$$

$$
F _ {0} = - b \cdot \left(x _ {1} ^ {\prime} - x _ {0} ^ {\prime}\right)
$$

donde:

- $x_0$ y $x_{1}$ son las coordenadas del extremo del rozano viscoso.   
$F_{0}\mathrm{y}F_{1}$ la fuerza ejercida en los extremos $x_0\mathrm{y}x_1$   
$b$ es una constante de proportionalidad cuyas unidades son $\mathrm{kg / s}$

Igual que antes se Tiene que:

$$
F _ {0} + F _ {1} = 0 \tag {3.23}
$$

- Pared: Tiene un solo extremo. Se caracteriza porque su posicion es tiempo constante:

$$
x = x _ {0} \tag {3.24}
$$

donde $x_0$ es el valor constante donte está situada la pared.

- Fuerza constante: es un elemento asimismo con un solo extremo (el punto de aplicación). Su ecuación es:

$$
F = F _ {0} \tag {3.25}
$$

donde $F_{0}$ es el valor constante de la fuerza medida en Newtons.

- Masa: es un elemento también con un solo extremo. Al modelarlo debeFULRla 2. Ley de Newton: lasuma de todas las fuerzas aplicadas es igual al producto de la masa por la acceleracion.

$$
\Sigma F = m \cdot x ^ {\prime \prime} \tag {3.26}
$$

donde $\Sigma F$ representa lasuma de todas las fuerzas que actuan sobre la masa $m$ y $x^{\prime \prime}$ es la acceleration.

# 3.3.2 Implementación en EcosimPro

Para realizar la implementacion de la libreria mecaica se realizan los seguides pasos:

1. Se createa una libreria que se llama MY_MECHANICALLIB.

2. Se creará el fichero puerto que contendrá el número para los terminals de los componentes (mech_port).   
3. Se realizará el:fichero componente sobre se escribirá el:córgido de los componentes (muelle,rozamiento viscoso,masa y fuerza).

Dentro del fichero puerto se codificará el componente mech_port con las siguientes variables:

- $x$ para indicar la posicion respecto el sistema de coordinadas.   
$f$ para la fuerza.

Se tiene que estudio qué modificador se antepone a cada variable: se sabe que al conectar various componentes entre si las coordinadas deben de ser iguales, por tanto el tipo de $x$ es EQUAL. Por另一边 parte,lasuma de fuerzas en un nudo es cero,lo que quiere decir que $f$ es de tipo SUM. La codificacion para mech_port se muestra en la Figura 3.45.

/\* Declares the interface between the library elements   
\*/   
PORT mech_port $\star$ All components connected have same position \*/ EQUAL REAL x UNITS "m" "Position" $\star$ The sum of all forces are equal to zero \*/ SUM REAL f UNITS "N" "Force"   
END PORT

Figura 3.45

Codificacion para mech_port.

Para los componentes de dos TERMINales, muelle y Rozamiento viscioso, se va a definir una clase abstracta de la cuales se van a derivar.Esta se va a llamar TwoPorts y va a CONTENER los siguientes elementos:

- Dos puertos mecánicos: $p$ y $q$ .   
- Un variable: $f$ para la expresión de la fuerza en $p$ .   
- Las ecuaciones que relacionan los puertos entre s y conf.

$$
p. f + q. f = 0 \tag {3.27}
$$

$$
f = p. f
$$

La codificacion para TwoPorts se incluye en el fichero componentes y se muestra en la Figura 3.46:

```c
ABSTRACT COMPONENT TwoPorts  
PORTS  
IN mech_port p  
IN mech_port q  
DECLS  
REAL f UNITS "N" "Force"  
CONTINUOUS  
/* links component ports */  
p.f+q.f=0  
/* links force and port*/  
f=p.f  
END COMPONENT 
```

Figura 3.46

Cólico para TwoPorts.

El componente Relative derives de TwoPorts y se usa para declarar componentes que tengan dos puertos y haya una distancia entre sus extremos. Su codificacion se muestra en la Figura 3.47:

Figura 3.47

Cólico para TwoPorts.

```txt
ABSTRACT COMPONENT Relative IS_A TwoPorts  
DECLS  
REAL dist UNITS "m" "distance between bornes"  
CONTINUOUS  
dist=p.x-q.x  
END COMPONENT 
```

El componente Spring (muelle) derives de Relative. Só lo hay queañadir su ecuación constitutiva:

$$
f = - k \cdot d i s t \tag {3.28}
$$

Su codificacion se muestra en la Figura 3.48:

Figura 3.48

Cólico para Spring.

```txt
COMPONENT Spring IS_A Relative  
DATA  
/* parameters */  
REAL k=0.5 UNITS "N/m" "Spring Constant"  
CONTINUOUS  
/* equations*/  
f=-k*dist  
END COMPONENT 
```

Analogamente para el Rozimiento viscoso (que se llama Damper), solo se especifica su ecuacion. Su numero可以选择 en la Figura 3.49:

$$
f = - b \cdot d i s t ^ {\prime} \tag {3.29}
$$

Figura 3.49

Códio para el componente Damper.

```txt
COMPONENT Damper IS_A Relative DATA /\* parameter \*/ REAL b=0.5 UNITS "N.s/m" "Damper Constant" CONTINUOUS /\* equation \*/ f=-b\*dist'   
END COMPONENT 
```

Para pared y masa se va a implementar una clase abstracta de un solo puerto que se llama: OnePort, y sus caracteristicas son:

- Un puerto tipo mech_port, p.   
- Una variable, $f$ para indicar la fuerza.   
- Una sola ecuación, $f = p \cdot f$ .

Su codificacion se muestra en la Figura 3.50:

Pared se referencia con las siguientes caractéristicas:

Deriva de OnePort.

```c
ABSTRACT COMPONENT OnePort  
PORTS  
IN mech_port p  
DECLS  
REAL f UNITS "N" "Force"  
CONTINUOUS  
/* links force and port */  
f=p.f  
END COMPONENT 
```

Figura 3.50

Cólico para OnePort.

- Tiene un parámetro, $x_0$ que es la posición fija de la pared en el sistema de referencia.   
- La ecuación constitutiva es: $p.x = x_0$ .

Fuerza constante, que se llama $FC$ , tiene las siguientes caractéristicas:

Deriva de OnePort.   
- Tiene un parámetro, $f_{0}$ la fuerza constante.   
- La ecuación constitutiva es $f = f_{0}$

Para Masa, sus caracteristicas son:

Deriva de OnePort.   
- Tiene los siguientes parámetros: $m$ para la masa, $x_0$ para la posición inicial, $\nu_0$ para la velocidad inicial.   
- Se anaden las siguientes variables: $x, v$ y $a$ (para la posicion, velocidad y acceleration respectivamente).   
- Secribeñas conditiones iniciales:

$$
x = x _ {0} \tag {3.30}
$$

$$
x ^ {\prime} = v _ {0}
$$

Las ecuaciones son:

$$
x = p. x
$$

$$
\nu = p. x ^ {\prime} \tag {3.31}
$$

$$
a = p. x ^ {\prime \prime}
$$

$$
f = - m \cdot a
$$

Se va acularar el porque del signo menos en la ultima ecuacion. Por la $2.^{a}$ ley de Newton seiene que $\Sigma F = m\cdot a$ .Esta ecuacion debe ser modificada ya que todos los puertos estan declarados como IN. Por tanto, cuando varios componentes se enlazan entre si, la ecuacion resultante para la fuerza es:

$$
C _ {1} \cdot f + C _ {2} \cdot f + \dots + C _ {n} \cdot f = 0 \tag {3.32}
$$

Si $C_1.f$ es un componente masa se sabe por (3.31) que su fuerza es igual a $-m.a$ , sustituyendo en (3.32) y despejando se tendría:

$$
m \cdot a = C _ {2} \cdot f + \dots + C _ {n} \cdot f \tag {3.33}
$$

que es la 2. Ley de Newton.

De la Figura 3.51 a la Figura 3.54 se muestran el número para OnePort, Wall (pared), FC y Mass (masa).

Figura 3.51

Cólico para OnePort.

```c
ABSTRACT COMPONENT OnePort  
PORTS  
IN mech_port p  
DECLS  
REAL f UNITS "N" "Force"  
CONTINUOUS  
/* links force and port */  
f=p.f  
END COMPONENT 
```

Figura 3.52

Cólico para Wall.

COMPONENT Wall IS_A OnePort DATA /\* parameter \*/ REAL $\mathrm{x0 = 0}$ UNITS "m" "Wall position" CONTINUOUS /\* equation \*/ p.x=x0   
END COMPONENT

Figura 3.53

Codificacion para FC.

```txt
COMPONENT FC IS_A OnePort  
DATA  
/* parameter */  
REAL f0 = 0 UNITS "N" "Constant force"  
CONTINUOUS  
/* equation */  
f = f0  
END COMPONENT 
```

Figura 3.54

Cólico para Mass.

```txt
COMPONENT Mass IS_A OnePort  
DATA  
/* parameter */  
REAL m=1 UNITS "kg" "mass"  
REAL x0=0 UNITS "m" "initial position"  
REAL v0=0 UNITS "m/s" "initial speed"  
DECLS  
/* variables */  
REAL x UNITS "m" "position"  
REAL v UNITS "m/s" "speed"  
REAL a UNITS "m/s2" "acceleration"  
INIT  
/* initial conditions */  
p.x=x0  
p.x'=v0  
CONTINUOUS  
/* equations */  
x=p.x  
v=p.x'  
a=p.x'  
/* 2nd Newton's Law */  
f=-m*p.x' 
```

# 3.3.3 Diseño de los iconos para la libería mecánica

Se van aaxyar unos iconos para la libreria de igual manera que se hizo en la seccion 3.2.11. En las figuras seguides se muestran los iconos escogidos para cada componente.El texto se ha escogido con las siguientes caracterticas: fuente Arial,时间为 $12y$ estilo negrita.En la Figura 3.55 y Figura 3.56 se muestran algunos de los iconos diseñados.

Figura 3.55   
![](images/645b84fbbd4320ed143126321bc01241c62724c9a5ae5e3b16b288e777517154.jpg)  
Icono para Spring, Dampery Wall.

Figura 3.56   
![](images/886884843581fac282cd9aea5429ba9ea6943fadc81fa2e67b504485ae8ac489.jpg)  
Icono para $FC$ y Mass.

# 3.3.4 Simulación de un movimiento armónico simple

Se va a similar un movimiento armónico simple (m.a.s.), que tiene por ecuación:

$$
x = A \cdot \sin (w \cdot T I M E + f a s e) \tag {3.34}
$$

donde:

- $A$ es la amplitud del movimiento.   
$w = \frac{2\cdot\pi}{T}$ siendo $T$ el periodo del movimiento.   
- Fase es el ángulo inicial.

Este tipo de movimiento se pueda conseguir fjando un extremo de un muelle a una pared (situada en $x = 0$ ), y el(other a una masa $m$ que este desplazada respecto del origen de coordinadas. Si el muelle tiene de constante $k$ , entonces $w = \sqrt{\frac{k}{m}}$ .

En la simulación se van a.tomar $k = 1,m = 1,x_0 = 1,\nu_0 = 0$ , con lorial se obtiene que $T = 2\cdot \pi$ .El fichero se llama "mas".En la Figura 3.57 se possible ver la grafica para la coordinada $x$ de la masa.

Figura 3.57   
![](images/03da6184ab1aac1a6d7f12317ebaa8dae3e6f1bb35e29ff0520adddd24f8bfc9.jpg)  
Gráfico para m.a.s.

La coordinada $x$ de la masa presenta un m.a.s.y su representation graphicala se muestra en la Figura 3.58.

Coordenada x de la masa (m.a.s).

Figura 3.58   
![](images/e24911261e3cfe3867b1aa44e94edc4e8e4257adf64de8c853c40ad633b53b25.jpg)  
Sistema fisico del apartado 3.3.5.

# 3.3.5 Simulación con Rozimiento viscoso

En esteApartado simularemosun systema compuesto por:

- Una pared situada en el origen de coordinadas, $x_0 = 0$ .   
- Un muelle, de constante $k = 1$ , fjado por un extremo a la pared y por el除外 a una masa.   
- Un Rozamiento viscoso, con $b = 0.25$ , fjado por un extremo a la pared y por el(othera una masa.   
- Una masa con $m = 1, x_0 = 0, \nu_0 = 0$ .   
- Una fuerza constante aplicada a la masa de valor $2N(f_0 = 2)$ .

En la Figura 3.59 se ve la disposicion de los elementos, y en la Figura 3.60 la graphical para la coordinada $x$ de la masa. Se observa que es un systema de segundoorden que Tiende

$$
\mathrm {a} x = \frac {f _ {0}}{k}.
$$

Figura 3.59

Figura 3.60   
![](images/e23ec992f0f4261f35169e670f87ffe17fbb8b2b75cbd40994d98aec7fccc7a5.jpg)  
Coordenada $x$ para la simulacion.

![](images/0e9f5d933df8a154607bf8087063f8a490af29a6995410b6a6c331d972fccecc.jpg)

# Librerías de EcosimPro

Capitulo

4

4.1

# Introduccion

En este capítulo se va aETHERar el método de trabajo para conseigir modelar y simular sistemas de différente naturaleza, empleando的一些as de las librarias suministradas con EcosimPro. Para ello se presentaran diversos ejemplos de aplicacion,que permittiran clarificar al lector tanto el uso de las mismas, como el manejo global de la herramienta. Concretamente, las librarias que se van a tratar en este capítulo son la de control (CONTROL),la mecnica (MECHANICAL),la electrica (ELECTRICAL) y laTERMICA).

La libreria de control incorpORA en EcosimPro permite modelar sistemas de control lineales, continuos y discretos, tanto en lazo abierto como en lazo cerrado, empleando diversas aproximaciones: funcion de transferencia, espacio de estados, etc. Internacional incluye el tipo de controladores mas frecuentemente empleados a nivel industrial (el controlador PID y sus variantes) e incorpora elementos que aparecen usualmente en el analisis y diseño de sistemas de control (retardos, zonas muertas, historeresis, etc.).

La libreria mecánica de EcosimPro incorpora componentes para el modelado de sistemas con movimiento unidimensional de rotación y de trasmisión, elementos de fricción, resorts, cajas de engranajes, etc. también incluye senseores de发展目标es de ambos temas de movimientos, posibilizando la inclusión de modelos de sistemas mecánicos en lazos de control.

Por otro lado, la libreria electrica proporcióna, además de los elementos típicos que forman parte de un circuito electrico (como resistencias, inductancies, condensadores o diversos temas de fuentes),otiros que también tiene una gran utility y son muy frecuentes: transistores, diodos, tiristores, commutadores, amplificadores operaciones, transformadores, e incluo componentes que modelan lineas electricas. Así mismo, la libreria también incorpora Senseores que permiten interactuar con elementos de la libreria de control.

Finalmente, la liberíaTERMICA incorpora diversos elementos Basics para modelar sistemas termicos, de forma que sirvan de punto de partir da construction de other elements mas complejos mediante herencia y aggregación.

Al igual que el anterior, este capitulo se ha planteado con una estrctura de tutorial, describendo con detaille cada uno de los pasos技术水平 a cabo, de forma que el lector pueda seguir con calidad cada uno de ellos.

# 4.2

# Configuración inicial del entorno

Aúnque no es imprescindible para el empleo de las librarias incorpordas en EcosimPro, es una buenaística organized el entorno de trabajo, de forma que se disponga en el únicamente las librarias (tanto de EcosimPro como propias) que se vayan a utiliser para una determinadaarea.

Por lo tanto, se va a create un espace de trabajo (Workspace) en el que se incluiRANDas las librarias que se van a utiliser en el presente capitulo,más una libreria adicular deejemplos por cada una de las que se van a describir. Este nuevo espace de trabajo se llamaraEXAMPLES y, para createlo, se siguen los pasos descritos en el Capitulo 2.

El proceso continuaeligible que librarias se desea tener en el espace de trabajo創造. En el caso que nos ocupa interesan las ultimas versiones incorporadas en EcosimPro de las librarias de control, electrica, mecnica yTERMICA. Paraañadir estas librarias se elige el menú File $\rightarrow$ Open $\rightarrow$ Library...al que también se accede con CTRL $+\mathrm{L}$ (Figura 4.1),lo que provoça la aparción de un cuadro de dialogo que permitre recorrer el arbol de directorios en busca de un fichero .elb, que contiene la definicción de una libreria.En la Figura 4.2 se muestra la eleccion de la version 2 de la libreria matematica incorporada en EcosimPro, cui fichero de definicción se enquirytra ubicado en Directorio_base_de_EcosimPro\USER_LIBS\ MATH.Esta libreria esutilizada por otheras como, por ejemplo la de control, asi que es imprescindible incorporarla en primer lugar.

Añadir una libría al espacio de trabajo creato.

![](images/52c2a6b0cb82fa27e39c26edd8fbc6174e3365f2bd26ec544767edf00aa0da9e.jpg)  
Figura 4.1

Figura 4.2   
![](images/2e25f219a21ee99307c3854899af26af586c745baaad73be6fa71e01f2402f20.jpg)  
Selección de la libría matematica.

Una vez hecho este, se puedaañadir el resto de librarias你需要as repitiendo el mismoprocedimiento descririto. Las rutas correspondientes de cada una de ellas son lassiguales:

- Librería de control: Dir_EcosimPro\USER_LIBS\CONTROL.   
- Librería mecánica: Dir_EcosimPro\USER_LIBSMECHANICAL.   
- Librería electrica: Dir_EcosimPro\USER_LIBS\ELECTRICAL.   
- Librería térmica: Dir_EcosimPro\USER_LIBS\THERMAL.

A continuación, se crearán las librarias propias que albergarán los componentes originados a partir de los ejemplos que se planteen, para cada una de las librarias de EcosimPro. Por exemple, para los ejemplos de control, se creá la libría CONTROL_EXAMPLES, para la mecnica MECHANICAL_EXAMPLES, y así suscesivamente. El procedimiento para la 创建ion de librarias ya se ha descririto detalladamente en el Capitulo 3.

Tras la 创建ación de todas las librarias, el aspecto de la planta de EcosimPro debe ser el que se muestra en lasuma figura:

Figura 4.3   
![](images/ce427c93051b8a4a5d8e3ae573e47ed5c78e81c121db61e1639eac05835dfd2e.jpg)  
Entorno de EcosimPro configurado definitivamente.

Puede disfríarse en el panel izquierdo de la ventana que las librarias de EcosimPro tienen su nombrecomingsado del icono de un carrojo. Estó indica que estas librarias no pueda ser modificadas, a no ser que se suministre la contraseña adecuada.

Como se ha commentado previamente en el Capitulo 2, existen tres vistas en las que se puedaeworkar bajo el entorno de EcosimPro: vista de dato (Code View),vista de esqueema (Schematic View) y vista de simulacion (Simulation View). Todos los ejemplos presentados en este capitulo se han construido bajo de la vista de esquema,mediante aggregacion graphicala de componentes pertenecientes a librerias que incorpora EcosimPro, a trovés delemployo de sus simbolos. Para trabajo en esta vista de esquema, no hay mas que seleccionarla de la lista desplegable correspondiente, tal y como se muestra en la?sigaute figura:

Selección de la vista de esquema.

![](images/0886ce4a72467200632f478fa3d8cd80825faf6017319b1d79aa76786d98c1b4.jpg)  
Figura 4.4

Una vez en esta vista, selecciónando en el panel superior izquierdo de la ventsa una cualesra de las librarias de EcosimPro, aparecerán en el panel inferior izquierdo los iconos correspondientes a los componentes que suministra dicha libreria. Por exemple, si se seleccióna la libreria CONTROL, se visualizan los iconoszychados en la Figura 4.5.

Componentes de la librería de control.

![](images/cd577bc08fa7385f59b578c710814ec4b713b2fe79044373e2c83cb41ac60935.jpg)  
Figura 4.5

La relacion completa de componentes realizables de cada una de las librarias que se tratan en este capitulo se llama a cabo en los epigrafes correspondientes.

# 4.3

# Librería de control

En los siguientesApartados se describe la libreria de control,comenzando por sus interfaces (puertos y conexiones),describendo algunos de sus componentes principales y finalizando conalgunos ejemplos típicos de este ambito.

# 4.3.1 Puerto y componentes

La libreria de control proportionsa una série de temas enumerativos, empleados en algunos componentes, asi como dos puertos (analog_signal y bool_signal, para señales analógicas y booleanas, Respectivamente) y una série de componentes abstractos que sirven de base para la jerarquía. Para el lector interesado, se pueda encontrar una descripción detallada de todos ellos en el manual de referencia de la libreria (Control Library Reference Manual).

Los componentes directamente realizables por el usuario, que también se detallan en el manual anteriormente citado, se pueda agrupar en las siguientes categorías:

- Senales de entrada: componentes AnalogSource, Clock, RandomSource, SourceChirp, SourceExp, SourceExpSine, SourcebConstant, SourcebPulse, SourcebSample Trigger, SourcebStep, etc.

- Filtrado: componentes ButterLow, CritDamping, etc.

- Manipulación de senales: componentes Addition, Subtraction, DemuxN, MuxN, Selector, Switch, LogicalSwitch, etc.

- Controladores: componentes Cntrl_DigitalPID, Cntrl_P, Cntrl.PI, Cntrl_PID, Relay, etc.

- Sistemas lineales: componentes StateSpace, TF_1stOrder, TF_2ndOrder, TransferFunction, Integrator, Derivative, ZeroPole, dFilter, dIntegrator, dStateSpace, dTransferFunction, dZeroPole, etc.

- Operaciones lógicas: componentes BooleanToReal, Gate_AND, Gate_NOT, Gate_OR, Gate_XOR, RealToBoolean, RelationalOperator, etc.

- Operaciones matematicas: componentes Gain, Inverse, MathFunction, Maximum, Minimum, Product, etc.

- Dinamica de sistemas y discretización: componentes DeadZone, Delay, Saturation, UnitDelay, VarDelay, ZeroOrderHold, FirstOrderHold, etc.

# 4.3.2 Ejemplos

Seguidamente, se va a ilustrar el uso de la libreria con una série de ejentes de aplicaciones desarrollados bajo el uso, emploando la funcionalidad que nos proporciona EcosimPro.

# 4.3.2.1 Ejempl0 1

El ejemplo practico más vincillo lo constituya el modelado y simulación de un sistema enazo abierto,@cuyo esquema se presenta en la Figura 4.6:

![](images/d0d4a691aa1c5a6ca51f70ee76ba297183be998b804726773bdf1ceda24e653b.jpg)

Se tratate de un sistema lineal de $3^{\text{er}}$ orden expresado mediante su func ión de transferencia. Como se observa en la Figura 4.6, se pretendeimilar su respuesta ante una entrada escalón (step)que, en este caso, se considera unitario (de amplitud unidad).

Para la construcción del modelo representado en el diagrama de bloques de la Figura 4.6星座ando EcosimPro, es preciseo create un esquema nuevo,onde se podran ir aggregando los componentes necessarios y connectarlos conveniente. Para ello,se elige el menu File $\rightarrow$ New $\rightarrow$ Schematic...o bien se pulsa el boton New (Nuevo),indicado en la Figura 4.7:

![](images/e0d212e30058f27b297be1dde0fd498fead0b9f712094bc83ef38aef225a54bd.jpg)

La functionalities de este botón varía dependiendo de la vista en la que se encontrar el usuario. Así, en la vista de esquemáticos, produce la creación de un nuevo esquémático o diagrama de objetivos (New schematic),@mñtras que si la vista selectionada es la de número,entonce s create un nuevo ficHERo de texto para la codificacion de un componente mediate lenguaje EL, tal y como se indica en el Capitulo 1. Asimismo,la creación de librerias de componentes desde cero se describido en el Capitulo 3.Enequalquier caso,sea de forma graphicalo a través del numero,el objetivo es la creación de un nuevo componente que ha de tener un nombre y deben estar contenido en una libreria. Por estarzon,seguidamente aparece el cuadro de dialogo de la Figura 4.8.

![](images/52d5d7d2fdd626ea9825d87f9df5fab442b56acd517bd9eae48122b9dc333994.jpg)

Como puede disfr醫arse, el nombreeggido para este componente ha sido Ex1, incluyendose dentro de la libreria CONTROL_EXAMPLES. Una vez introducido el nombre

del componente a crear, se pulsa el botón Ok del cuadro de dialogomino en la Figura 4.8, creandose una nuevo planta de esquema o diagrama de objetos donde se construira grificamente el nuevo componente (Figura 4.9):

![](images/51f94e64679026e063ed2e82cfaf4c773238774e5489b72ddf205125e9e8b04c.jpg)  
Figura 4.9

Creación de un nuevo componente en la vista de esquema.

A continuación, tan sólo hay que ir arrastrando SYMBOLos de componentes de las librarias que se desean a la nuevo planta de esquema, de forma que se vaya conformando el diagrama de bloques presentado en la Figura 4.6. En el presente caso, el modelo del sistemas está representado mediante una función de transferencia de $3^{\text{er}}$ orden. Observando la Tabla 4.1 (pag. 127), el componente más idoneo para ser utilizado es TransferFunction, ya que permite implementar una funciona de transferencia de cualquier order. Se selección el SYMBOLO de este componente en el panel inferior izquierdo y se arrastrà a la planta de esquema:

![](images/4c9481d342b84ba53d635bdf4941f831dd30195ddb71895b85a3c4c6679e90ce.jpg)  
Figura 4.10

Agregacion de una instancia del componente TransferFunction al componente Ex1.

Formalmente, lo que se ha hecho esregarar una instancia del componente TransferFunction al componente Ex1, de ahí que el nombre con el que aparece en la ventana de esquema sea TransferFunction1.

Una vez hecho este, según el diagrama de bloques de la Figura 4.6, es preciso incluir una entrada para la planta. En este caso, se tratate de una entrada escalón unitario. El componente

adequado es AnalogSource, que permite configurar distinctas senales de entrada. Repitiendo el mesmo過程 anterior de arrastrar yURTAR, el diagrama queda en la formaasntra da en la Figura 4.11.

Agregacion de una instancia del componente AnalogSource al componente Ex1.

![](images/fb239d757a584b5beee4e05c820de91ba592225927281abb31039bc3738324f2.jpg)  
Figura 4.11

Seguidamente, es necessario configurar los parámetros de las instanciales de los componentes introducidos, de forma que representen al modelo que se pretendeimilar. Haciendo dobleblick en la instancia AnalogSource1 se abre elsignificantue曹操 de dialogo:

Cuadro de dialogo de configuración de la instancia AnalogSource1.

![](images/b892ee2bea38d03c12f9e5260aa99e72b4cceae290afaff8d54e4c364caa9926.jpg)  
Figura 4.12

En el campo Name puedeambiarse el nombre de la instancia. Esto es más que conveniente cuando el diagrama adquiere cierta envergadura y existenmultipleinstanciasde diferentes componentes.En el exemple que nos occupies,se le daral nombre Input.El resto del cuadro de dialogo se estuctura en parametros de construccion(Parameters) y datos (Data) de la instancia del componente. Estos se han definido mediante numero en lenguaje EL, el cui peut ser examinado desdela vista del本身就是 nombre,abriendo el fichero .el correspondienteonde se encuentre la definiccion del componente.Por ejemplo, en el caso del componente AnalogSource, su definicion se envueira en el fichero CTRL_CompSources.el.En el cuadro de dialogo se muestra el nombre del parametro o dato, su tipo, su valor por defecto, sus unidades (si las tupieera) y una descripacion que es muy util para conocer cui es su significado e influencia.De los parametros y datos existentes en esta instancia de AnalogSource, tan solo nosinterestingecar el dato source,dado que la descripcion indica que configura la forma de onda (Waveform) y sepretende que la entrada sea un escalon. Este parametro es de un tipo enumerativo,definido en la libreria,y,por este motivo,el cuadro de dialogo muestra una lista desplegable con todos los valores posibles.Se selecciona Source Step, como se muestra en la Figura 4.13.

Es interesante destacar que, cuando se modifica el valor de un parámetro o dato, su fila correspondiente en el cuadro de dialogo sesumaea de color amarillo, distinguiendolo del verde que symboliza que no se ha alterado el valor por defecto.

![](images/5063030c8383ca68cd287e29a2117f9f52add0a762694b54ef2b7c30407982cd.jpg)  
Figura 4.13 SeLECTION de una entrada escalón.

Si se examines el cuadro de dialogo, el dato Amp estabilece la amplitud de la forma de onda seleccionada (en este caso, la amplitud del escalón) y ya Tiene por defecto el valor 1, que es lo que se desea. Asimismo, el dato Tstart configura el instante de tiempo de aplicacion de la entrada, cuando valor por defecto es cero, es decide, se aplicca desde el comienzo de la simulacion, el cui tampoco se va a modifier. El resto de parametros del cuadro de dialogo hace referencia a otheras formas de onda o a differentes maneras de establisher la entrada. Una vez finalizada la configuracion, se haceblick en Ok.

A continuación, se hace dobleblick en la instancia TransferFunction1, apareciendo el siguiente cuadro deDSLgo:

![](images/73278c9e78ebf4c90f6a91a176c922dad082d42ae5c51e9916af1396773e1e42.jpg)  
Figura 4.14 Cuadro de dialogo de configuracion de la instancia TransferFunction1.

Al igual que en el caso anterior, se modifica el nombre de la instancia, en este caso establciendo Name a Plant. En cuando a los parametros de construction, $n\_num$ y $n\_den$ , configuran los ordenes de los polinomios en $S$ del numero y del denominador de la direccion de transferencia. Está claro que $n\_num$ debeponerse a zero y $n\_den$ al valor 3. En cuando a los datos, $p$ y $q$ son vectores (arrays en la nomenclatura de EcosimPro) que contienen los coefficientes de los polinomios del numero y del denominador de la direccion de transfe- rencia. Por lo tanto, $p$ debeestablcercse como $\{1\}$ y $q$ como $\{1,3,2,3,56,5\}$ .En cuando al dato output_o, sedea en su valor por defecto.

Ahora es preciso conectar los puertos de las dos instancias introducidas, los cuales se representan mediante circulos (en este caso rellenos de color naranja). Paraellar a cabo la connexion, se utilizes la herramienta Draw connector de la barra de herramientos de dibujo situada a lackecha, que peut apreciarse en la Figura 4.15.

![](images/d0c599c1345ba60721690912dce5e9efa8151bb97a3b579027eacd55f35255d7.jpg)  
Figura 4.15 Herramienta Draw connector.

Haciendoblick en este boton y desplazando el cursor del raton hacia uno de los puertos presentes en el diagrama,este se transforma en un ancla,indicando que,efectivamente,ene punto existe un puerto de connexion.Ademas,se indica también mediante un globo de texto el nombre del puerto y,entre parentesis,su tipo y direccion. Por exemple,si se mueve el cursor alunico puerto de salute de la instancia Input,seuede observar lo que se muestra en la Figura 4.16:

![](images/3a73f55ae9523058fdf3fd7fb9d367c3bca9ba17a7eafaa073df709e22c38f9b.jpg)  
Figura 4.16 Localización de un puerto de conexión.

Puede observarse que el puerto se llama s_out, su tipo es CONTROL.analog_signal (el tipo es analog_signal que está incluido en la libreria CONTROL) y su sentido es OUT (salida). Una vez que se ha localizzato un puerto, se haceblick y se desplaza el cursor del raton hacerlo.   
La forma de lo encantar. En el exampleque nos ocupa, se pretende conectar el puerto de salute de Input con el puerto de entrada de Plant,ccion que se muestra en la Figura 4.17:

![](images/16c3db5d4f64e8066e948f99acb7574845f9123e5d7b66115a17684fa0c7eb4c.jpg)  
Figura 4.17 Conexión de los dos puertos de interes.

En la situacion de la Figura 4.17, se vuelve a hacer click y, de este modo, quandan definitamente enlazados también puertos. Internacionalmente realizarse la connexion de una forma mas rápida pulsando MAYUSCULAS y haciendo click sobre el primer puerto y, posteriormente (ya sin MAYUSCULAS) haciendo click en el除外.

Una vez connectadas todas las instalencias necessarias, es preciseo convertir la informacion grifica del nuevo componente, existente en la ventana de esquema, a número EL y, posteriormente, compiling para, entre otheras cosas, verificar la sintaxis y consistencia del modelo creato. Todo el se consigue hacer click en el boton Compile de la barra de herramientos principal, tal y como se indica en el Capitulo 2. Finalizada la compilation, si se selecciona la vista de número y después la pestana Files del panel inferior izquierdo, pueda aparearse que se ha createo un nuevo:fichero llama Ex1.el, que es el correspondiente al componente creato. Si se abre este:fichero, hacerdoble click, se peutecanalamar su número, generate automatamente por EcosimPro a partir del diagrama de objectos que se creo anterionmente. Este número suepe observarse en la Figura 4.18:

-- Generated automatically by - EcosimPro - 4.4 - 02/05/2008 14:05:27 USE CONTROL COMPONENT Ex1   
TOPOLOGY CONTROL.TransformFunction( n_num $= 0$ n_den $= 3$ --Non default value. ) Plant( $\mathfrak{p} = \{\mathbb{1}\}$ -- Non default value. q $=$ {1,3.2,3.56,5}, -- Non default value. output_o $= 0$ ）   
CONTROL.AnalogSource( n_out $= 1$ )Input( source $=$ Source_STEP, -- Non default value. Amp $= 1$ Tstart $= 0$ , Offset $= 0$ Phase $= 0$ Period $= 10$ pulseWidth $= 0.001$ rampDuration $= 10$ tabmethod $=$ LinearInterpWithEvents, timeTable $= \{\{0,10\} ,\{0,0\}\}$ ）   
CONNECT Input.s_out TO Plant.s_in   
END COMPONENT

# Figura 4.18

Códio del componente créé.

Finalmente, se create una partación por defecto y un experimento (ver Capitulo 2 para más detalles) llama $exp1$ . El número de este experimento se muestra en la Figura 4.19.

```sql
EXPERIMENT exp1 ON Ex1.default
DECLS
INIT
-- State variables
BOUNDNS
BODY
REPORT_TABLE("reportAll", "*")
TIME = 0
TSTOP = 15
CINT = 0.1
INTEG()
END EXPERIMENT 
```

# Figura 4.19

Ventana de número del experimento.

A continuación, se compilation el experimento hacer en el botón Compile de la barra de herramrientas principal y, posteriormente, se ejecta en la herramipta Monitor haciendo cig en Simulate experiment in Monitor (ver Capitulo 2).

Seguidamente, se create una graphical (Plot_1) que mueste la calidad del sistema ante la entrada configurada (variable Plant.s_out.signal[1]). Finalmente, se simula el Modelo, produccione la?siguiente salute:

![](images/af31da8c02905720e8653b345b158412e2bdeeff98f30316f2d0dabe656b6c7f.jpg)  
Figura 4.20 Simulación del modelo.

Si se desea comparar la calidad de la planta respecto a su entrada en la misma grafica, no hay más que editar las propiedades de Plot_1 para encontrar una nuevo variable (Entrada.s_out. signal[1]).

Seguidamente, se hace click en el botón Reset de la barra de herramientos, con el objeto de reinitializar el experimento, y después en el botón Clean all, para que se borren todas lasVentanas de graficas que se hayan hecho.

Se integra-Newamente y el的结果ado se muestra en la Figura 4.21:

![](images/629ea95da53c373f27370b626233c472fee749e4315481cfbc44a3545afb1aa7.jpg)  
Figura 4.21 Resultado final de la simulacion.

# 4.3.2.2 Ejempl0 2

En este exemple se va aETHER el comportamento de un systema en lazo abierto y también controlada en lazo cerrado por un controlador $PI$ , ante una entrada escalón unitario, con el objecto de comparar las respuestos que se obtienen. El problema en cuestion se modela con una referencia de transferencia de 2.°orden en el que se han identificado su coeficiente de amortiguamento y su fecuencia natural.

El diagrama de bloques del systema en lazo abierto se muestra en la asigniente figura:

Figura 4.22   
![](images/566366ba9760d0137345525048ce7a8130b5e5569a35b115c1ea3746704fee0a.jpg)  
Diagrama de bloques del ejempo 2 enazo abierto.

El coeficiente de amortiguamiento en este sistemas $\xi = 0,25$ , su fecuencia natural es $\omega_{n} = 2$ Hz y su ganancia es 0,25. Se va a create un nuevo componente bajo de la libreria CONTROL_EXAMPLES para la simulacion del comportamento en lozo abierto de este sistemas.

Paraarlo se create un nuevo diagrama de objectos que recibira el nombre de Ex2. Las instantias de componentes que se.agregan a este diagrama se muestran en la Figura 4.23:

Figura 4.23   
![](images/a16c85feb9a436d59723b5032982e51482bc0f3d22b7be6d71f7ecd778c030a7.jpg)  
Instanciaisintroducidas parael Ejemplo2.

Como pueda disfr的喜爱 de la figura anterior, para el sistemas se ha empleado una instancia del componente TF_2ndOrder (para más detalles, consultar el Control Library Reference Manual), que permite implementar una función de transferencia de $2.^{\circ}$ orden, asignando su ganancia, coeficiente de amortiguamente y Frequencia natural. Como se hacomedado anteriormente, el usuario puede hacer dobleblick en cada uno de los bloques para acceder a su configuracion en el editor de atributos. Las tablas siguientes indican, para cada Instancia, los parámetros o datos que se han Modifications y los values establecidos.

Tabla 4.1 Atributos modificados de la instancia Input del ejemplo 2.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>source</td><td>ENUM CONTROL. SourceOption</td><td>SourceSTEP</td></tr></table>

Tabla 4.2 Atributos modificados de la instancia Plant del exemple 2.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>frec[n]</td><td>ARRAY REAL</td><td>{2}</td></tr><tr><td>damp[n]</td><td>ARRAY REAL</td><td>{0,25}</td></tr><tr><td>gain[n]</td><td>ARRAY REAL</td><td>{0,25}</td></tr></table>

Una vez hecho este se connecta el puerto de salute de Input con el de entrada de Plantfleeting la herramienta Draw connector, de la mesma forma que en el ejemplo 1.

Seguidamente, se compilation el diagrama con el botón Compile (o pulsando F7) y se create una partación por defecto, del mesmo modo que se ha hecho previamente. Finalmente, se create un nuevo experimento (que se llama $\exp 1$ ) para esta partación. El número de este experimento se muestra en la Figura 4.24.

# Figura 4.24

Códio del experimento para el ejemplo 2 enazo abierto.

```sql
EXPERIMENT exp1 ON Ex2.default  
DECLS  
INIT  
-- State variables  
Plant.s_out.signal[1] = 0  
BOUNDINGS  
BODY  
REPORT_TABLE("reportAll", "*")  
TIME = 0  
TSTOP = 15  
CINT = 0.1  
INTEG()  
END EXPERIMENT 
```

A continuación, se hace click en Simulate in Monitor, con el objeto de que el experimento se compile y se puedaimilar en el Monitor. Una vez que se haya lanzado esta aplicación, se configura una nuevo grafica para representar simultanamente las variables Input.s_out. signal[1]y Plant.s_out.signal[1].

Finally, se hace click en el botón Play y se obtiene lo做不到 en la Figura 4.25:

Simulación del典型案例 2 en lazo abierto.

![](images/85f32f2cd039f6a5596ab9a73fcd44bfcec873c2b231f746741034d05659966a.jpg)  
Figura 4.25

Se observa claramente que la calidad del sitema no llega a la consigna, consecuencia lógica:puesto que el sistemas no presenta ganancia unitaria.A continuación se creará elsignificanteazo cerrado con un controlador $PI$ ,indicando las constantespecificas de este:

Diagrama de bloques del ejempo 2 enazo cerrado con controlador PI.

![](images/4041e7d35f15affce01c1d04bda561bb7a7e80ffd6c2d4973bdd9ff0546f0b92.jpg)  
Figura 4.26

Paraarlo se va a crear un componente llamado Ex2_cl,uyo diagrama de objetos esquematico es el que se presenta en la figura seguiente:

![](images/5be4cf51b30172b17d41304bbaa27d27697d3986eeea5cd917eff9e7e7df34c7.jpg)  
Figura 4.27

Diagrama de objetos del ejempo 2 enazo cerrado.

Como pueda observarse, el controlador PI se haimplemented con una instancia del componente Cntl.PI de la librería de control (para más detalles, consultar el manual de referencia de la librería). Los parámetros y datos modificados en el editor de atributos para esta instancia se muestran en la tabla",[sié] en el editor y Plant se han definido con anterioridad):

Tabla 4.3 Atributos modificados de la instancia Controller del ejemplo 2.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>k[n]</td><td>ARRAY_REAL</td><td>{10}</td></tr><tr><td>u_min[n]</td><td>ARRAY_REAL</td><td>{-100}</td></tr><tr><td>u_max[n]</td><td>ARRAY_REAL</td><td>{100}</td></tr><tr><td>Ti[n]</td><td>ARRAY_REAL</td><td>{10}</td></tr></table>

De la tabla anterior pueda observarse que la constante proportional $k$ se ha establecido en el valor 10, al igual que el tiempo integral Ti. Además, se han modificado también los limites superior e inferior para la seals de control, $u_{-}$ min y $u_{-}$ max, de forma que no se produzca saturación de esta (inicialmente, este rango se enquirytra entre 0 y 1).

Después de tener una partación por defecto, se create un experimento y se ejecta la herramienta Monitor para lanzar las simulaciones. A continuación, se create una ventana deogránicas para la representation de las variables Input.s_out.signal[1] y Plant.s_out.signal[1].

Seguidamente, se hace click en el botón Play y se obtiene lo siguientes:

![](images/462399a5e9cc73880fb4dffbf064535080937e0bcf78a1f9393acec4c11314c4.jpg)  
Figura 4.28

Resultado de la simulación del ejemplo 2 enazo cerrado con $Kp = 10$ y $T_i = 10$ .

En la figura anteriorSEOapan,por un lado,que la salida del sitematampoco alcanza,aparentemente,la consigna y,por othero,que la respuesta del systema presenta mucha oscilacion en el transistorio.La primera de estas cuestiones tan solo se debe al poco tiempo de simulacion que se ha programado para el experimento,que impideninger al estacionario.El bajo de este tiempo se possible促成 continually a integrazione del modelo a partir del instante final de la anterior. Para ello,se pulsal boton New integration y se introduce un nuevo Stop time de 80. El resultado obtenido se muestra en la seguiente figura:

Resultado de la simulación del ejemplo 2 enazo cerrado con $Kp = 10$ y $T_i = 10$ tras la nuevo integrazione.

![](images/7242770e7fe27530070dd76af083e85d3c81ed1fbb7de5b3b6abf53e9799e22b.jpg)  
Figura 4.29

Se observa ahora claramente que el error en estado estacionario es nulo, como era de esperar con un control PI aplicado al sistemas del exemple. Como en el futuro sera requisiteo resetear el experimento (inicializarlo al instante de comienzo) yesto supone que se toma como tiempo final de simulacion el que está programado en el numero del experimento (15). Para no tener que realizar suscesivas integraiones se possible modifier este numero y poder TSTOP a 80. Paraarlo, en la ventana de EcosimPro, dentro de la vista de simulacion, se hace dobleblick en el experimento de la partecion creada para el componente y se introduce el nuevo valor para TSTOP (Figura 4.30).

Modificacion del tiempo final de simulacion.

![](images/65da6aad12e390a440df113074448dc9234393885030e4ff4f1dd0960a0ba4ac.jpg)  
Figura 4.30

A continuación, se pulsa el botón Compile y, cuando el proceso haya finalizzato, se vuelve al Monitor. Una vez en este, se selección el menú File → Reload model (Figura 4.31). Aparecerá un cuadro deDSLogo preguntando si se DEA conservar la configuración graphical y de variables a inspeccionar del Monitor para este experimento, a lo que trabra que contestar que si.

![](images/c6a662d7fa5b27750280ec98135b729afeaeef97ae5a725c6cfff5bd19b99fcf.jpg)  
Figura 4.31

Recarga del experimento en Monitor.

Una vez hecho este, el experimento volverá a ser cargado y volverá a aparecer la ventsa de graficas que se había Creation. Puede comprobarse que, si se hace click en el botón Play, la simulación ahora alcanza las 80 unidades de tiempo.

En cuando a lasegunda cuestion,comentada anteriorsme,se pueeden modifier las constantes del controlador, tratando de促成a respuesta algo mas suave en el transistorio, sinantas oscilaciones.Esta modificacion peut provenir de un proceso riguroso de diseño o, sencillamente, mediantechangios manuales que, por ensayo y error, traten de Obtener una respuesta mas adecuada a las specifications. Precisamente, Monitor permite realizar esta labor de forma muy sencilla posibilitando, ademas,la comparacion entre differsentes respuestos delsystema controlado.

Puede observarse que el panel derecho de Monitor recibe el nombre de Watch Variablesdonde,principalmente,puede visualizarse el tiempo de simulación.En esta zona,puedenañadirse variables del modelo,tanto para visualización como para modificación.Paraañadirvariables a este panel se haceblick Derecho y,enelmenúcontextual que aparece,se selección Edit Watch (ver detailles en el Capitulo 2).Enel presente ejemplo,se han selecciónado las constantes del controlador (Controller.Ti[1]y Controller.k[1])establishiendo como新品os valores paraellas $100\mathrm{y}10$ ,respectivamente.

Si ahora se pulsa el botón Play, se obtiene el的结果 que se muestra en la Figura 4.32.

Puede observarse que la的回答sta no solo mantiene la oscilacion, sino que el tiempo de asentimiento es aun mayor que en el caso anterior. Dees el punto de vista de la herramienta, es destacable el hecho de que las dos graficas se mantienen en la misma ventana, lo qual es descable en multitud de situaciones en las que se desea comparar responderstas o salidas de casos differentes. Si en某个 momento se desea borrar el contenido de todas lasVentanas de graficas que se hayan create, se pueda hacer con el boton Clean all, commentado previamente.

Dependiendo de las specifications concretas,可以更好 ser que ninguno de los resultados obtenidos sea satisfactorio. Se possible recurrir a hacer una modificacion mas, por example,能做到 $Kp = 1$ y $Ti = 10$ . Siguiendo los pasos anteriores, el resulto comparativo de los tres casos se muestra en la Figura 4.33.

![](images/29573dbb6018b4c3fb5dc988b84748239a292a5106024970d61fdb4a32c28ff9.jpg)  
Figura 4.32 Modificacion del valor de Ti.

![](images/d98c84fdb944cfff21fe53277895fa59913e97b61c7cb5903bf6c464ab38caa8.jpg)  
Figura 4.33 Comparacion de los tres casos simulados para el exemple 2 enazo cerrado.

Comparativamente, el tcercar caso presenta un tiempo de asentimiento mayor, pero amplitude oscilacion mucho menor. Con esteultimate diseeno, se puebe introducir una perturbacion en la senal de control, de forma que pueda evaluarse el rechazo de perturbaciones delazo de control disenado. El diagrama de bloques de la Figura 4.26 se modifica de la.), forma, dando lugar al componente Ex2_cl_pert,

![](images/ceeed3a9b2f8c1c22d160589e2d902ce5c16d4655f2fdc5d4bb13fb73e51388c.jpg)  
Figura 4.34 Diagrama de bloques del ejemplo 2 en lozo cerrado con controlador PI y perturbacion.

La perturbación se modelará como un pulso con amplitud unidad y una duración de 1 unidad de tiempo, en un instante de tiempo en el que el sistemas se.Encuentre ya en el esta- cionario (a partir de 300 unidades de tiempo).

El diagrama de objetivos de EcosimPro de la Figura 4.27 se ve alterado, quédando como en la Figura 4.35:

![](images/524cb634bece7fd39e8b1fcd1ccb95452024bf63d2df9165f45e3bb045f2b002.jpg)  
Figura 4.35

Diagrama de objetivos del ejempo 2 en lozano cerrado con controlador PI y perturbacion.

La configuración de parámetros y datos de las instalencias Input, Controller y Plant se han=axado en la Tabla 4.1, Tabla 4.2 y Tabla 4.3, respectively. En cuando a la perturbacion, se ha configurado de la?sigaante forma:

Tabla 4.4 Atributos modificados de la instancia Perturb del exemple 2.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>source</td><td>ENUM CONTROL. SourceOption</td><td>Source_Pulse</td></tr><tr><td>Tstart</td><td>REAL</td><td>300</td></tr><tr><td>Period</td><td>REAL</td><td>5000</td></tr><tr><td>pulseWidth</td><td>REAL</td><td>1</td></tr></table>

Puede observarse que el periodo de la seals, Period, se ha establecido en 5000, bajo que se pretende asegurar que solo haya un pulso durante la simulación. El resto de parámedicos modificados son bastante autoexplicativos con la descripción oficial en el cuadro de dialogo.

Una vez compiling el componente y genera la parteción por defecto, se create un nuevo experimento en el que se modifica el tiempo de simulación (TSTOP) a 400, de forma que pueda observarse todos los transitorios y estaciones que se desean.

A continuación se ejecta Monitor y searga el experimento, creando dos ventanas gram-ficas: una para examinar el comportamento delsystema enazo cerrado (representacion de las variables Plant.s_out.signal[1] y Input.s_out.signal[1]) y othera para observar la evolucion de la perturbacion (Perturb.s_out.signal[1]).

Una vez executada la simulación, el的结果que presente Monitor es el做不到 en la figura singular:

Resultado de la simulación del ejemplo 2 con perturbacion.

![](images/f9f1c2dbdeec9a450d1873701e8a26af84cb77a100abbabd5728f3d5e883d87e.jpg)  
Figura 4.36

# 4.3.2.3 Ejempl0 3

En este exemple se va a comparar la的回答a que proporciona un sistema lineal deorden superior,expressado en variables de estado,con la de un Sistema aproximado deorden reducido.De este modo,seoulda observar como se modelan sistemas lineales en spacing de Estados emploando EcosimPro.

El Sistema deorden superior estárepresentado por elsiguiente modelo en espacio de Estados:

$$
A = \left[ \begin{array}{c c c} - 5, 4 & - 8, 0 4 7 1 & - 2, 5 4 1 3 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{array} \right] \quad B = \left[ \begin{array}{l} 1 \\ 0 \\ 0 \end{array} \right] \quad C = [ 0 \quad 0, 0 5 \quad 0, 1 ] \quad D = 0 \tag {4.1}
$$

Como puede observarse es un sistema deorden 3. Puede demostrarse que este sistemas, aproximamente, equivalente (desde el punto de vista de poseer una dinamica muy similar) a $F = \frac{0.04}{2.326s + 1}$ que es de primerorden.

Seguidamente, se van a similar simultaneamente ints modelos, Employment Ecosim-Pro, de forma que se comparen sus respuestos. Paraarlo, se va a create un componente que encapsule un Modelo en el spacing de Estados y/oth en func tion de transferencia (ambos SISO, es decide, con una unica entrada y una unica salute) para, posteriormente, utilizeas instanciales de ), en other componente que compare las respuestos de los dos simultaneamente. Todais ), se create an in la libreria CONTROL_EXAMPLES.

Para el componente que modela un Sistema SISO en espacio de estados, que se llama State_Space_System, se empleará una instancia del componente StateSpace de la libreria CONTROL. El número de este componente se muestra en la Figura 4.37.

De esta figura se observa que se han introducido dos puertos de tipo analog_signal (s_in y s_out), definiendo como parámetro el order del sistema $(n1)$ y como datos las quatre matrices del modelo en el spacing de Estados $(A1, B1, C1$ y $D1)$ y las conditiones iniciales $(x0)$ .

```lua
-- Linear SISO state space system   
COMPONENT State_Space_System (INTEGER n1) -- n1 is the system order   
PORTS IN CONTROL.analog_signal s_in OUT CONTROL.analog_signal s_out   
DATA REAL A1[n1,n1] -- Matrix A REAL B1[n1,1] -- Matrix B REAL C1[1,n1] -- Matrix B REAL D1[1,1] -- Matrix D REAL x0[n1] = 0 -- Initial conditions   
TOPOLOGY CONTROL.StateSpace(n_in = 1,n_out = 1,n = n1) State_Space(A = A1,B = B1,C = C1,D = D1,x_o = x0)   
CONTINUOUS s_in.signal[1] = State_Space.s_in.signal[1] s_out.signal[1] = State_Space.s_out.signal[1]   
END COMPONENT 
```

# Figura 4.37

Códio del componente que modela un sistemasISO en direccion de Estados.

De este modo, el número de entradas y salidas del sistema no se pueda modifier en este componente (a diferencia del componente StateSpace original, en el que this is possible). En la sección TOPOLOGY se instancia un componente StateSpace con el nombre StateSpace al que, simplement, se le pasa la informacion indicada anteriorsmente. Finalmente, en la seccion CONTINUOUS, se asignan a la variable signal[1] de los puertos del componente los valeurs de la mesma variable de los puertos de la instancia encapsulada. Para mas detalles sobre la creacion de componentes textuales consultar el Capitulo 2.

Para el componente que encapsula una sistemas SISO modelado mediante9funcion de transforencia,que se llama Transfer_Function_System,se employs una instancia del componente TF1stOrderllamada Transfer_Function.El dato de este nuevo componente se muestra en la Figura 4.38.

```txt
COMPONENT Transfer_Function_System  
PORTS IN CONTROL.analog_signal s_in OUT CONTROL.analog_signal s_out  
DATA REAL t_gain[1] REAL time_constant[1] REAL output0[1]  
TOPOLOGY CONTROL.TF_1stOrder(n = 1) Transfer_Function(gain = t_gain, tau = time_constant, output_o = output0)  
CONTINUOUS -- Se igualan los valeurs del componente a los del espacio de estados s_in.signal[1] = Transfer_Function.s_in.signal[1] s_out.signal[1] = Transfer_Function.s_out.signal[1]  
END COMPONENT 
```

# Figura 4.38

Códio del componente que modela un sistemas SISO en función de transferencia.

A continuación se compiling ints componentes y, si no ha habido errors, pueda comprobarse que ints se encontrartran incorporedos a la libreria CONTROL_EXAMPLES. Seguidamente, para poder usar ints componentes en un diagrama esquamático de objetivos, es Necessary create un icono para cada uno de ellos. Puede encontrarse una descripción detallada de como落户 a cabo esta labor en el Capitulo 3. Los iconos creados para ints componentes se muestran en las figuras siguientes:

Figura 4.39

Icono créé para el componente StateSpace_System.

s_in

State Space

s_out

Icono createo para el componente Transfer_Function_System.

-s_in

![](images/e135e2e8aa58408eb30dc6fb3e455e47cc5afe0d23a1e188064c023adcf82a74.jpg)  
Figura 4.40

Tan solo什么都 create el componente que permita comparar las respuestos de los dos sistemas indicados al comienzo del exemple. Este componente se llama Ex3 y se implementara en la vista de esquema de EcosimPro. Este modelo, créé a partir de instancias de los componentes anteriorsmente generados, se muestra en la Figura 4.41.

Diagrama de objetos del componente Ex3.

![](images/645569c83c55b879b0635cf65f4b93c58e36d7e33adb69ca1f20bad9fe5bc241.jpg)  
Figura 4.41

La configuración de parámetros y datos modificados de cada una de las instalarias introducidas se muestran en las siguientes tablas.

En la Tabla 4.6 y Tabla 4.7 puede acontecer que no ha sidonecessary introducir el numero de entradas y salidas de cada sistemas, bajo se han definido previamente ambos componentes como SISO.

Tabla 4.5 Atributos modificados de la instancia Input del ejemplo 3.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>source</td><td>ENUM CONTROL. SourceOption</td><td>SourceSTEP</td></tr></table>

Tabla 4.6 Atributos modificados de la instancia System1 del exemple 3.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>n1</td><td>INTEGER</td><td>3</td></tr><tr><td>A1[n1,n1]</td><td>ARRAY REAL</td><td>{[-5.4, -8,0471, -2,5413], {1,0,0}, {0,1,0}}</td></tr><tr><td>B1[n1,n1]</td><td>ARRAY REAL</td><td>{1}, {0}, {0}</td></tr><tr><td>C1[n1,n1]</td><td>ARRAY REAL</td><td>{0,0,05,0,1}</td></tr><tr><td>D1[n1,n1]</td><td>ARRAY REAL</td><td>{0}</td></tr><tr><td>x0[n1]</td><td>ARRAY REAL</td><td>{0,0,0}</td></tr></table>

Tabla 4.7 Atributos modificados de la instancia System2 del ejemplo 3.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>t_gain[1]</td><td>ARRAY REAL</td><td>{0,04}</td></tr><tr><td>time_constant[1]</td><td>ARRAY REAL</td><td>{2,326}</td></tr><tr><td>output0[1]</td><td>ARRAY REAL</td><td>{0}</td></tr></table>

Tras generar una partación por defecto para el componente y create un experimento siguiendo los pasos de costumbre, se Ejecuta Monitor para su simulación. A continuación, se create una planta de graficas para la representation de las variables System1.s_out.signal[1] y System2.s_out.signal[1]. Tras Ejecutar la simulación, el resultado obtenido es el que se muestra en la Figura 4.42.

En dicha figura pueda disfr醫arse claramente que también sistemas peuvent considerarse practicamente equivalentes, en lo que a la respecta que proportionsionan se refiere.

Figura 4.42   
![](images/70d00972fd9cc0fe9495f8f02585aec7d82533f37a962e18bd8bb0c964068751.jpg)  
Resultado de la simulación del ejemplo 3.

<!-- PAGE 274 | /home/lpelaez/docs_to_transform/libroEcosim/split_EcosimPro_Fco_Vazquez_esp/md_output/page-151-274/vlm/page-151-274.md -->

# 4.3.2.4 Ejemplo 4

En este exemple se va a做不到 como se implementa un sistema lineal在哪quiera mediante su func tion de transferencia, expresada en forma de ceros y polos. El sistemas que se pretendera similar sera unazo cerrado controlado por una red de adelanto,disendra en el dominio de la Frequencia para una planta determinada, de forma que se cumplan las specifications.

El sistemas a controlar se ha modelado con la referencia de transferencia

$$
G (s) = \frac {s + 2}{s ^ {2} + 1 0 s + 2 9} = \frac {s + 2}{(s + 0 , 1) (s + 5 - j 2) (s + 5 + j 2)}
$$

y se tiene como specifications enazo cerrado que el error estacionario de posicjion sea inferior al $1\%$ y que el margen de fase sea de $60^{\circ}$ .El resultado final del disejo conuna red de adelanto es una funcion de transferencia para esta red igual a

$$
C (s) = 1 3 3 9, 1 3 \frac {s + 2 2 , 0 6}{s + 2 0 5 , 7 9}
$$

El diagrama de bloques a similar es el representado en la Figura 4.43.

![](images/5bf6c4c2c7ed285719a80159c1c4842b2490dac94ddec3de47e18e8ed58e7e71.jpg)

El esquema o diagrama de objetos construido en EcosimPro, llama $Ex4$ , se muestra en la figura suiviente:

![](images/1017590a9d800946b47d7dd774587bb26169fd4d0ddf01c1e1c2eb4beaf9550e.jpg)

Launda novedad en este caso, respecto a ejemplos anteriores, es que la planta se ha modelado emploando una instancia del componente ZeroPole. Los parámetros y datos modificados de cada uno de los bloques se presentan de la Tabla 4.8 a Tabla 4.11.

Tabla 4.8 Atributos modificados de la instancia Input del ejemplo 4   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>source</td><td>ENUM CONTROL. SourceOption</td><td>SourceSTEP</td></tr></table>

Tabla 4.9 Atributos modificados de la instancia Gain del ejempo 4.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>k[n]</td><td>ARRAY_REAL</td><td>{1339,13}</td></tr></table>

Tabla 4.10 Atributos modificados de la instancia Controller del exemple 4.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>n_num</td><td>INTEGER</td><td>1</td></tr><tr><td>p[n_num+1]</td><td>ARRAYREAL</td><td>{1,22,06}</td></tr><tr><td>q[n_num+1]</td><td>ARRAYREAL</td><td>{1,205,79}</td></tr></table>

Tabla 4.11 Atributos modificados de la instancia Plant del ejemplo 4.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>n_poles</td><td>INTEGER</td><td>3</td></tr><tr><td>zeros[nzeros+2]</td><td>ARRAYREAL</td><td>{[-2,0]}</td></tr><tr><td>poles[npoles+2]</td><td>ARRAYREAL</td><td>{[-0,1,0],[-5,2],[-5,-2]}</td></tr><tr><td>x_o[npoles]</td><td>ARRAYREAL</td><td>{0,0,0}</td></tr></table>

A continuación, como en los casos anteriores, se compilation el componente y se create una parteción y un experimento por defecto. Posteriormente, seonga el experimento compiling en Monitor. Launda ventana gráfica que se va a employeraarrepresentaragráficamente las variables Plant.s_out.signal[1] y Input.s_out.signal[1].El resultado de la simulación es elsiguito:

A partir del número generado para este modelo可以选择 incluirse algo que做不到. Paraunaré un incremento de los datos, como el summe de los erros instantáneos tomados cada una vez. Para lo que se pueda insertar algo, se le hará suceso. Para el caso de la hora, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los datos, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso. Para el caso de los数据分析, se le hará suceso.

Figura 4.45   
![](images/0d8d7cb28235639cb543a717c481ef933ebf7cb450fdaa6a66415e9501e97cd7.jpg)  
Resultado de la simulación para el典型案例 4.

# Figura 4.46

Códiopleteodel componenteEx41.

USE CONTROL   
COMPONENT Ex4_1   
DECLS REAL Error_sum $= 0$ INTEGER i = 1   
TOPOLOGY   
CONTROL.ZeroPole( nzeros $= 1$ npoles $= 3$ --Non default value. )Plant( $\mathrm{K} = 1$ zeros $= \{\{-2,0\}\}$ --Non default value. poles $= \{\{-0.1,0\} ,\{-5,2\} ,\{-5, - 2\} \}$ --Non default value. option $=$ InitialStates, y_o $= 0$ x_o $= \{0,0,0\}$ --Non default value.   
)   
CONTROL.ANALOGSource( n_out $= 1$ )Input( source $=$ Source步步，--Non default value. Amp $= 1$ Tstart $= 0$ ， Offset $= 0$ ， Phase $= 0$ ， Period $= 10$ pulseWidth $= 0.001$ rampDuration $= 10$ tabmethod $=$ LinearInterpWithEvents, timeTable $= \{\{0,10\} ,\{0,0\}\}$ CONTROL.TransformFunction( n_num $= 1$ --Non default value. n_den $= 1$ )Controller( p $= \{1,22.06\}$ --Non default value. q $= \{1,205.79\}$ --Non default value. output_o $= 0$ CONTROL.Subtraction( n =1) Sum   
CONTROL.Gain( n =1) Gain( k $= \{1339.13\}$ --Non default value.   
CONNECT Input.s_out TO Sum.s_in_1   
CONNECT Sum.s_out TO Gain.s_in   
CONNECT Gain.s_out TO Controller.s_in   
CONNECT Controller.s_out TO Plant.s_in   
CONNECT Plant.s_out TO Sum.s_in_2   
DISCRETE WHEN TIME >i THEN Error_sum $=$ Error_sum + Sum.s_out.signal[1] i = i + 1 END WHEN

END COMPONENT

La prima parte delIELDotansolodeclare dosvariables:una quealmacenaralsuma de los erros instantaneos que se consideren y otherque almacena el instante de muestreo. En la segunda seccion signalada se detecta un evento cada unidad de tiempo (ver Capitulo 2

para más detailles) y se acumula en la variable Error_sum todos los erros que seienen en dichos instantes (que corresponden a la variable Sum.s_out.signal[1]).

Siguiendo los pasos ya conocidos, si se simula este componente en Monitor, emploando una ventana graphical (para la representation de la variable Error_sum) se obtiene el suiviente的结果：

Figura 4.48   
![](images/b13fb91d399ea4fbc5d9522dbb62ea548e2fadef3c0c6020cb6f6bb9d7953bde.jpg)  
Resultado de la simulación del componente Ex4_1.

Figura 4.47

Puede disfrçarse que lasuma acumulada del error es monotonamente)creciente, ya que, como se observa de la Figura 4.59, el error permanece constante en el estacionario.

Se pueda dar un exemple de uso de classes 创建as en EL, paraarlo serehace el cuestiono anterior (Figura 4.46) using an objecto de una nuevo clase "Example". De esta forma,se ha construido un nuevo componente $(Ex4\_ 2)$

USE CONTROL   
```txt
CLASS Example
DECLS
PRIVATE REAL sum
PRIVATE INTEGER i
METHODS
METHOD NO_TYPE Initialize()
BODY
sum = 0
i = 1
END METHOD
METHOD NO_TYPE Add_Value (REAL Value)
BODY
sum = sum + Value
i = i + 1
END METHOD
METHOD INTEGER Get_i()
BODY
RETURN i
END METHOD
METHOD REAL Get_Sum()
BODY
RETURN sum
END METHOD 
```

Códio del componente Ex4_2 (parte 1).

Figura 4.49   
```txt
Códio del componente Ex4_2 (parte 2). 
```

COMPONENT Ex4_2  
```txt
DECLS REAL sum OBJECTS Example ex 
```

TOPOLOGY   
CONTROL.ZeroPole( nzeros $= 1$ npoles $= 3$ --Non default value.   
) Plant( $\mathrm{K} = 1$ zeros $= \{\{-2,0\}\}$ --Non default value. poles $= \{\{-0.1,0\} ,\{-5,2\} ,\{-5, - 2\} \}$ -- Non default value. option $=$ InitialStates, y_o $= 0$ x_o $= \{0,0,0\}$ --Non default value.   
)   
CONTROL.AnalogSource( n_out $= 1$ )Input( source $=$ Source_Step，--Non default value. Amp $= 1$ Tstart $= 0$ ， Offset $= 0$ ， Phase $= 0$ ， Period $= 10$ pulseWidth $= 0.001$ rampDuration $= 10$ tabmethod $=$ LinearInterpWithEvents, timeTable $= \{\{0,10\} ,\{0,0\}\}$ CONTROL.TransformFunction( n_num $= 1$ --Non default value. n_den $= 1$ Controller( p $= \{1,22.06\}$ --Non default value. q $= \{1,205.79\}$ --Non default value. output_o $= 0$ ）   
CONTROL.Subtraction( n $= 1$ ) Sum   
CONTROL.Gain( n $= 1$ ) Gain( k $= \{1339.13\}$ --Non default value.   
)   
CONNECT Input.s_out TO Sum.s_in_1   
CONNECT Sum.s_out TO Gain.s_in   
CONNECT Gain.s_out TO Controller.s_in   
CONNECT Controller.s_out TO Plant.s_in   
CONNECT Plant.s_out TO Sum.s_in_2   
INIT ex.Initialize()

DISCRETE   
WHEN TIME $>$ ex.Get_i() THEN ex.Add_Value(Sum.s_out.signal[1]) END WHEN CONTINUOUS sum $=$ ex.Get_Sum() END COMPONENT

Tanto en la Figura 4.48 como en la Figura 4.49 se han resultado con un recuadro las porciones deCORDO de Interes.En la primaer deellas se muestra el cuestiono de la clase introducida (llamada Example). Puede observarse que se han declarado dos variables privadas, sum e i, de tipo REAL e INTEGER, respectivamente, asi como quatre métodos para inicializar (Initialize),actualizar (Add Value) y recuperar (Get_i y Get_Sum) los valeurs de estasvariables (para mas detalles consultar el EL Language Manual).

Seguidamente, en la sección OBJECTS del componente se instancia un的对象 de la clase Example (lamado ex) y, en la sección INIT, se llama a su método Initialize para fjar las conditiones iniciales de sus variables. El número de la sección DISCRETE es bastardante autoexplicativo, cuando que el de la sección CONTINUOUS se ha introducido para tener disponible lasuma del error en la fase posterior de simulación.

Si este componente se compila y se create una partación y un experimento por defecto, se obtiene elsame resultado que elmostrado en la Figura 4.47 (con la salvedad de que la variable a representar graficamente es sum).

# 4.3.2.5 Ejemplo 5

En este exemple se va a implementar un control todo/nada para un sistema determinado empleando el entorno EcosimPro. El sistemas a controlar se ha modelado mediante la fun- cion de transferencia $G(s) = \frac{2}{4s + 1}$ ,@minteras que el controlador se implementara con un relé. El diagrama de objetos construido,llamado Ex5,se presenta en la Figura 4.50,siguiendo los mismos pasos que en todos los ejemplos anteriores.

![](images/d6a797d989a61cc1cc6863dc1366fd39f89086eafae5fab6fbdc0c391629add3.jpg)  
Figura 4.50 Diagrama del esquema de control todo/nada.

El uncommono bloque nuevo que se ha introducido es una instancia del componente Relay, al que se ha dato el nombre de Controller. La configuracion de parámetros y datos modificados de esta instancia es la asignante:

Tabla 4.12 Atributos modificados de la instancia Controller del exemple 5.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>e_off[n]</td><td>ARRAYREAL</td><td>{-0,25}</td></tr><tr><td>e_on[n]</td><td>ARRAYREAL</td><td>{0,25}</td></tr><tr><td>u_on[n]</td><td>ARRAYREAL</td><td>{5}</td></tr></table>

De la figura anterior, pueda disfr醫arse que la brecha diferencial es de $\pm 0,25$ , definido mediante los datos $e_{-}$ off y $e_{-}$ on. Asimismo, también puede definirse el valor de la salute del controlador tanto cuando está en ON, como cuando está en OFF.

Por su parte, la configuración de la instancia Plant de TransferFunction se muestra en la Tabla 4.13.

Tabla 4.13 Atributos modificados de la instancia Controller del ejempo 5.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>p[n_num+1]</td><td>ARRAYREAL</td><td>{2}</td></tr><tr><td>q[n_den+1]</td><td>ARRAYREAL</td><td>{4,1}</td></tr></table>

Tras compiling el nuevo componente yberger una particn por defecto,se create un experimento, del que no se modifica el codigo.

En Monitor, se create una nuevo planta degraficas en la que solo se mueste la calidad delsystema (Plant.s_out.signal[1]) y la consigna (Input.s_out.signal[1]).

El的结果ado,despuésdeejecutarlasimulación,eselmostrado enlaFigura4.51.

Resultado de la simulación del典型案例 5.

![](images/6da5fd65e910edc54aa6e0fba21516e4cec3f53dcc7abd84bac1c6f3e03f12e5.jpg)  
Figura 4.51

# 4.3.2.6 Ejemplo 6

En esteultimateejemplo que se presenta de la libreria de control,se va a tratar de modelar y similar unazo cerrado emploando como controlador un PID digital o discreto.Elistema a controlar se modelará mediante la referencia $G(s) = \frac{1}{s(s + 1)}$ ,empleando un periodo de muestreo de 1 unidad de tiempo. El diseño de dicho PID, realizado previamente, ha dato como resultado las seguidentes constantes: $Kp = 1,1,Ti = 5,5yTd = 0,1818.$

El diagrama de objetivos del nuevo componente a crear, llama Do 6, se muestra en la Figura 4.52.

![](images/061beac618e30b4003bfeb822df545df8f8b92776b33f1057411acb4da03103b.jpg)  
Figura 4.52 Esquema del componente creations para el ejempo 6.

El uncommon componente nuevo introducido, Respecto a ejemplos anteriores, es Cntrl_DigitalPID, cui una instancia creada recibe el nombre de Controller. La configuración de parámetros y datos de esta y de la instancia Plant (que es de tipo TransferFunction) se muestran en la Tabla 4.14 y Tabla 4.15.

Tabla 4.14 Atributos modificados de la instancia Controller del exemple 6.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>period[1]</td><td>ARRAY_REAL</td><td>{1}</td></tr><tr><td>min_input[1]</td><td>ARRAY_REAL</td><td>{-100}</td></tr><tr><td>max_input[1]</td><td>ARRAY_REAL</td><td>{100}</td></tr><tr><td>min_output[1]</td><td>ARRAY_REAL</td><td>{-100}</td></tr><tr><td>max_output[1]</td><td>ARRAY_REAL</td><td>{100}</td></tr><tr><td>prop_gain[1]</td><td>ARRAY_REAL</td><td>{1,1}</td></tr><tr><td>reset_time[1]</td><td>ARRAY_REAL</td><td>{5,5}</td></tr><tr><td>rate_time[1]</td><td>ARRAY_REAL</td><td>{0,1818}</td></tr></table>

Tabla 4.15 Atributos modificados de la instancia Plant del exemple 6.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>n_den</td><td>INTEGER</td><td>2</td></tr><tr><td>q[n_den+1]</td><td>ARRAY_REAL</td><td>{1,1,0}</td></tr></table>

Al igual que en los casos anteriores, se compilation el nuevo componente create y se create una particion por defecto. Asimismo, se create un nuevo experimento, en el quesole se cambia el tiempo de simulacion, que se establiece a $35~s$

Una vez compiling el experimento y executado en Monitor, se van a crear dosVentanas gráficas: una para comparar la calidad del sistema con su referencia (variables Plant.s_out. signal[1] y Input.s_out.signal[1], respectively) y otra para(""); control (variable Controller.s_out.signal[1]).

La simulación conduce a los resultadosmostatados en la Figura 4.53.

Resultado de la simulación del Modelo créé en el ejemplo 6.

![](images/8e04e3a63cf06e98966f0333d0ea59018ef81083aa67a89e6706f50599b87ded.jpg)  
Figura 4.53

![](images/8512e94fa79bb18d0de19a2152814cd2614e05ccca4ebb2bcd8987a556b2c962.jpg)

4.4

# Librería mecánica

En los siguientesApartados se describe la libreria mecnica,comenzando por sus interfaces (puertos y conexiones),describiendoalgunos de sus componentes principales y finalizando conalgunos ejemplos típicos de este ambito.

# 4.4.1 Puerto y componentes

La libreria mecánica permite el modelado y simulación de este tipo de sistemas, tanto con movimiento de traslación como de rotación introduciendo, a su vez, elementos que permiten integrarlos en unazo de control. Proporción un tipo enumerativo (FrictionState, que define el tipo de fricción en los componentes en los que se Tiene en cuesta), dos puertos (mech_rot y mech_trans, que intercambian información sobre los dos temas de movimientos Mentionados) y una série de componentes abstractos que sirven de base para el resto de componentes realizables por el usuario. Estos peuvent agruparse en las siguientes categorías (para más detalles consultar el Mechanical Library Referente Manual):

- Sensors: components R_AbsoluteSensorAcceleration, R_AbsoluteSensorAngle, R_AbsoluteSensorTorque, R_AbsoluteSensorVelocity, R_RelativeSensorAcceleration, R_RelativeSensorAngle, R_RelativeSensorSpeed, T_AbsoluteSensorForce, T_AbsoluteSensorAcceleration, T_AbsoluteSensorPosition, T_AbsoluteSensor-Velocity, etc.

- Actuadores: componentes R_ActuatorAcceleration, R_ActuatorTorque, R_ActuatorVelocity, T_ActuatorAcceleration, T_ActuatorForce, T_ActuatorPosition, etc.   
- Movimiento de rotación: componentes R_BearingFriction, R_Brake, R_Clutch, R_Damper, R_Efficiency, R_ElastoBacklash, R_FixedTorque, R_FixedVelocity, R_Gear, R_GearFriction, R_GearIdeal, R_GearIdealR2T, R_Inertia, R_Spring, R_SpringBacklash, R_SpringDamper, etc.   
- Movimiento de trasmisión: componentes T_Damper, T_EWall, T_Elasto-Gap, T_FixedAcceleration, T_FixedForce, T_FixedPosition, T_Rod, T_SlidingMass, T_Spring, T_SpringBacklash, T_Stop, T_Wall, etc.

Puede observarse claramente que el nombre de todos los componentes que modelan movimientos de rotación comienza por $R_{-}$ ,@mstead que aquéllos que modelan movimientos de traslación empiezan por $T_{-}$ .

# 4.4.2 Ejemplos

Al igual que se hizo con la libreria de control, se presenta a continuacion una series de ejemplos de aplicacion construidos a partir de componentes proportionados por la libreria mecancia.

# 4.4.2.1 Ejemplo 1

Se pretendeimilar el systemamecnicorepresentado enla figura seguiente:

![](images/56bf4f828862b980c398919b79e95f8e865264c4eb22f95985788b25efe633ea.jpg)  
Figura 4.54

Esquema mecánico del ejemplo 1.

Se trata de dos masas en movimiento $(m_{1}$ y $m_{2})$ que se encontrartran ligadas mediante differsentes elementos y se encontrartran sometidas a differedes fuerzas:

- La masa $m_2$ se encuesta unida a una pared mediante un resorte con constante elástica $K = 1N\cdot m^{-1}$ . también se encuesta unida a la masa $m_1$ mediante un amortiguador con un resorte que presenta la mesma constante elástica que el anterior y un pistón con un coeficiente de amortiguación $B = 1N\cdot s\cdot m^{-1}$ . Asimismo, está sometida a una fricción viscosa,dependiente de la velocidad, con coeficiente de fricción $B_{1} = 0,3N\cdot s\cdot m^{-1}$ . Los dos resortes descriritos presentan una distancia entre extremos sin elongación de $3\mathrm{m}$ y la magnitud de esta massa $m_2$ es de $1\mathrm{kg}$ .   
- La masa $m_{1}$ (de magnitud $1\mathrm{kg}$ ) está unida al amortiguidor anterior y también seswana. En esta occasion, con coeficiente de fricción $B_{2} = 0.1N\cdot s\cdot m^{-1}$ . Finalmente, existe una fuerza $F$ que tira de esta mesa, que sera un pulso de magnitud de $1N$ ejercido durante 0,5 s.

Para construir el modelo en EcosimPro, se seleccióna la libreria MECHANICAL EXAMPLES del panel superior izquierdo, creada previamente, y se introduce un nuevo componente llama $Ex1$ con el boton New.

A continuación, para emplear la libreria mecánica, se selección, dentro de la vista de esquema, la libreria MECHANICAL del panel superior izquierdo, ya incorpORA al espacio de trabajo que se creo con anterioridad.

Siguendo los mismos pasos que para la libreria de control, se construye el siguientes diagrama de objetivos:

Diagramadevobjectodelejemplo1.

![](images/2ecc77c6740993ee54ef4c3a9b9dce84b5dd9a582539804cdc2f1ab3da111deb.jpg)  
Figura 4.55

El bloque FixedPosition0 es una instancia del componente T_FixedPosition y se usa para modelar el único comportimiento que interesa, en este exemple, de la paredamente en la Figura 4.54: que la posión de uno de los extremos del primer resorte sea siempre cero (que sera el origen de coordinadas). De esta instancia no se modifica ningún parámetro o dato.

El bloque Spring es una instancia del componente T_Spring que, como su nombre indica, modela un resorte lineal ideal,@m间隙 que el bloque Spring_Damper es una instancia del componente T_SpringDamper, que supone una aproximacion muy simple del Modelo de un amortiguidor. En las tablas seguides se muestran los atributos modificados de ambos:

Tabla 4.16 Atributos modificados de la instancia Spring del ejemplo 1.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>k</td><td>REAL</td><td>1</td></tr><tr><td>s_rel0</td><td>REAL</td><td>3</td></tr></table>

Tabla 4.17 Atributos modificados de la instancia Spring_Damper del ejemplo 1.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>d</td><td>REAL</td><td>1</td></tr><tr><td>k</td><td>REAL</td><td>1</td></tr><tr><td>s_rel0</td><td>REAL</td><td>3</td></tr></table>

Por su parte, las bloques $m_{1}$ y $m_{2}$ son instantías del componente $T\_Stop$ . Se ha utilisé este componente:puesto que implementa masas sometimes a algunostips de frictions,

independiente de que existan o no limites al desplazimiento de las malmas. Los atributos modificados de estas masas se muestran en la Tabla 4.18 y Tabla 4.19, respectively.

Tabla 4.18 Atributos modificados de la instancia $m_{1}$ del exemple 1.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>smax</td><td>REAL</td><td>50</td></tr><tr><td>smin</td><td>REAL</td><td>-50</td></tr><tr><td>F_prop</td><td>REAL</td><td>0,1</td></tr><tr><td>F_Coulomb</td><td>REAL</td><td>0</td></tr><tr><td>F_Stribeck</td><td>REAL</td><td>0</td></tr></table>

Tabla 4.19 Atributos modificados de la instancia $m_2$ del exemple 1.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>smax</td><td>REAL</td><td>50</td></tr><tr><td>smin</td><td>REAL</td><td>-50</td></tr><tr><td>F_prop</td><td>REAL</td><td>0,3</td></tr><tr><td>F_Coulomb</td><td>REAL</td><td>0</td></tr><tr><td>F_Stribeck</td><td>REAL</td><td>0</td></tr></table>

Puede observarse que se han estabecido como limites máximo y minimo para el desplazimiento de ambas masas ( datos smax y smin) los values $50\mathrm{y} - 50$ ,respectivamente. Esto se debe a que, en este ejemplo, no se desea considerar这些东西 limites y se han escogido valores suficientemente grandes para que no aparezca dicha limitacion. Por otherwise, también可以更好 apreciarse que el coeficiente de friccion viscosaiene dato por el dato F_prop, tal y como indica su campo descripción. Los datos F_Coulomb y F_Stribeck son los coeficientes correspondientes aculosos de fricaciones (Coulombiana y de Stribeck, respectivamente) que, como en el ejemplo no se consideran, se establishen a zero.

Finally, el Bloque Force es una instancia del componente T_ActuatorForce (que no tiene atributos configurable), que modela una entrada de fuerza cuya "forma" corresponde a la seals de entrada que se suministe por su puerto de tipo analog_signal, definido en la libreria de control. El Bloque Magnitude es una instancia del componente AnalogSource (que no pertenece a la libreria mecánica sino a la libreria de control),@cuyos atributos modificados se muestran en la tabla siguientes:

Tabla 4.20 Atributos modificados de la instancia $m_2$ del exemple 1.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>source</td><td>ENUM CONTROL. SourceOption</td><td>Source_Pulse</td></tr><tr><td>Period</td><td>REAL</td><td>500</td></tr><tr><td>pulseWidth</td><td>REAL</td><td>0,5</td></tr></table>

De la tabla anteriormente possible observarse que,@m间隙 el tiempo de simulación sea inferior a $500~s,$ se dispondra como entrada de un unico pulso de anchura 0,5 s y de amplitud unitaria.

Una vez configuradas las instancias del componente se compiling:haciaendo tic en el boton Compile y se create una particion por defecto. Seguidamente, se create un experimento nuevo, configurandolo de forma que su numero quede como se muestra en la Figura 4.56.

Puede observarse que las posiciones absolutas iniciales de las masas $m_{1}$ y $m_{2}$ ( $m_{1}.s$ y $m_{2}.s$ , respectively) se han estabilities a 10 y a 5. Asimismo, en la seccion BOUNDS, pueda aplciarse que se ha introducido automaticamente la linea $m1.m\_ out.F = 0$ . Esto se debe a que el puerto $m\_ out$ de la masa $m_{1}$ no se ha connectado a una ninguna fuerza, surgiendo esta condidion de contorno. Este valor introducido automaticamente es el adecuado,=puesto que no existe ninguna fuerza en ese extremo de dicha mesa. Finalmente, el tiempo de simulacion se ha fijoado a 30 s.

Figura 4.56

Códio del experimento create para el ejempo 1.

```sql
EXPERIMENT exp1 ON Ex1.default
DECLS
INIT
-- State variables
m1.s = 10
m1.v = 0
m2.s = 5
m2.v = 0
BOUNDS
-- Set expressions for boundary variables: v = f(t;...)
m1.m_out.F = 0
BODY
REPORT_TABLE("reportAll", "*")
TIME = 0
TSTOP = 30
CINT = 0.1
INTEG()
END EXPERIMENT 
```

A continuación se lanza Monitor para simular el experimento. Se va a create una planta española en la que se muestre la posición instantánea de cada una de las masas y se va a utiliser esta ferramenta de simulación para modifierar parámetros del modelo con el fin de determinar como afectan al comportamento del sistemas.

La ventanaogrifica se crea con el boton New Plot (ya commentado previamente),añadiendo las variables $m1.m\_ out.s$ y $m2.m\_ out.s$ . Asimismo, en el panel Watch Variables, seañaden los datos Spring_Damper.d, Spring_Damper.k, Spring.k, $m1.F\_ prop$ y $m2.F\_ prop$ .

Ejecutando la simulación se obtiene la respuestamostatada en la Figura 4.57.

Si, por exemple, se modifica el coeficiente de friccion viscosa de la masa $m_2$ de forma que esta no exista (es decide, que sea nula) y se vuela a executar la simulacion, se obtiene lo suiviente:

Figura 4.57   
![](images/e8183d5a603a5fa013c1fcc092fe0f1bae37511dedc69517d520761cb1260412.jpg)  
Ejecución de la   
primera simulacion en   
el ejemplo 1.

Figura 4.58   
![](images/41854864b7da63571cf476dd56b706c048c75f64a383c17ba49016ac6aa7257e.jpg)  
Ejecución de la segunda simulación en el exemple 1.

Al disminuir la fricción, lógicamente augmentan ligeramente las amplitudes de oscilación en el movimiento de ambas masas, puesto que no se producen perdidas de energia debido a ella.

PorOTHERado,si se modifica la constante elastica del amortiguador y la del muelle,por典型案例,a 0,5y0,1,respectivamente,se obtiene el resultado de la Figura 4.59.

Figura 4.59   
![](images/23d433c8fbb63d3ee21aa673cfb658b0aea084bc13e485e82d44f439b31ca686.jpg)  
Ejecución de la   
tercera simulacion en   
el exemple 1

La modificacion de las constantes elasticas produce una disminución de la Frequencia y la amplitud de las oscilaciones.

# 4.4.2.2 Ejempl02

En este exemple se van a combinar algunos elementos con movimientos de rotacion con );   
otros que poseen Movemento de traslacion. Concretamente, el Sistema a simular es el presentado en la figura seguiente:

Esquema del sistemas a simular en el ejempo 2.

Figura 4.60   
![](images/8f8942d4fa1c545206f0f5eb7e50caf00beb6369eb5d3a6ae8378cbcc3ce403e.jpg)  
Diagrama de objetivos del exemple 2.

Se tratate de dos discos en rotacion, unidos mediante un embrague $E$ sin Rozamiento. El elemento situado a la izquierda del disco con momento de inercia $J_{1}$ es un rodimiento con una friccion que es funcion de la velocidad angular de giro (esta funcion es B). Asimismo, el elemento situado a la derecha del disco con tiempo de inercia $J_{2}$ es un resorte torsional con constante elastica de torsion $K$ . Finalmente, el par $T$ Proceed de algoan actionamento que no se muestra en la figura. Los values correspondientes a todos这些 parámetros son los siguientes:

$$
\begin{array}{l} J _ {1} = 1 \mathrm {k g} \cdot m ^ {2}; \\ J _ {2} = 1 \mathrm {k g} \cdot m ^ {2}; \\ K = 0, 2 N \cdot m \cdot r a d - 1; \\ T = 1, \quad \forall t <   2 \mathrm {s} \tag {4.2} \\ \end{array}
$$

- Todos los elementos parten del reposo con posicion angular nula.

El diagrama de objetivos createo con EcosimPro, llama Do $Ex2$ ,se muestra en la figura!.   
siguiente:

![](images/93e3dae61e7e4c1bc055090d75a48143eda7deada8d96ae06f4820be1c9d418b.jpg)  
Figura 4.61

La correspondencia entre los componentes que aparecen en el diagrama de la Figura 4.61 y los elementos mecánicos presentados en la Figura 4.60 es clara. En lasuma tebla se muestran los componentes a los que pertenecen las instanciais introducidas:

Tabla 4.21 Instancias y sus componentes en el ejemplo 2.   

<table><tr><td>Instancia</td><td>Componente</td><td>Librería</td></tr><tr><td>Magnitude</td><td>AnalogSource</td><td>CONTROL</td></tr><tr><td>Input_Torque</td><td>R_ActuatorTorque</td><td>MECHANICAL</td></tr><tr><td>Friction</td><td>R_BearingFriction</td><td>MECHANICAL</td></tr><tr><td>Inertia1</td><td>R_Inertia</td><td>MECHANICAL</td></tr><tr><td>Gear</td><td>R_GearIdeal</td><td>MECHANICAL</td></tr><tr><td>Inertia2</td><td>R_Inertia</td><td>MECHANICAL</td></tr><tr><td>Rotacional_Spring</td><td>R_Spring</td><td>MECHANICAL</td></tr><tr><td>FixedVel0</td><td>R_FixedVelocity</td><td>MECHANICAL</td></tr></table>

La configuración de parámetros y datos modificados de cada uno de ellos se muestran en las tabla que se presenta y comahta a continuación.

Tabla 4.22 Atributos modificados de la instancia Magnitude del ejempo 2.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>source</td><td>ENUM CONTROL. SourceOption</td><td>Source_Pulse</td></tr><tr><td>Period</td><td>REAL</td><td>500</td></tr><tr><td>pulseWidth</td><td>REAL</td><td>2</td></tr></table>

Al igual que en el exemple anterior, se tratate de suministrar al Sistema un par de amplitud unitaria y duracion 2 s.

Por su parte, la instancia Friction permite specifiesar, mediante la tabla tau_pos de tipo TABLE_1D, la fricción en función de la velocidad de giro. Para editar esta tabla, se pulsa el botón Edit de la columna Value, obteniendo lo que se muestra en la Figura 4.62.

![](images/8dd3106742c77e6c6b1238dbd4c4086e9c00ff3fdacb311af519feb3012b1c3d.jpg)  
Figura 4.62

Configuración inicial de la tabla tan_pos.

Se va aEARFICAR la friccion en funciOn de la velocidad de giro introduciOndo puntos como parejas de valores velocidad angular $(1.^{a}$ columna)-friccion $(2.^{a}$ columna) en la tabla tau_pos, que se encuentra en la parte superior de la Figura 4.62. De manners automatica, la recta representativa de la tabla anterior cambiara conforme se vayan introduciendo valores, lo que permittirá observar grificamente la relation entre ambas variables. Para el ejemplo considerado se employan los seguidentes punto: $(0,0)$ , $(0,4,0,4)$ , $(0,6,0,8)$ , $(1,1,2)$ . De este modo, la Figura 4.62 queda de la forma mostrada en la Figura 4.63.

De las instancias Inertia1 y Inertia2 no se han Modifications atributos,øjando sus valores por defecto.

En cuando a la instancia Spring_Damper, dato que el embrague se ha considerado ideal, sin la presencia de fricción, el unico dato a configurar es la razón de transmisión (ratio) que, en este caso, se ha fjado en 0,75.

Configuración final de la tabla tau_pos.

Figura 4.63   
![](images/5ae130476eee3eb5f07976a21d41c3bec7a86d448e27d773bb1baebce6dc0d9e.jpg)  
Por lo que respects a la instancia Rotational_Spring:

Tabla 4.23 Atributos modificados de la instancia Rotational_Spring del ejemplo 2.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>c</td><td>REAL</td><td>0,2</td></tr></table>

De las descripciónes indicadas en el editor de atributos para Rotational_Spring, correspondiente a la configuración de un resorte torsional, el dato $c$ corresponde a la constante elastica, phi_rel_i es la distancia angular inicial entre los puertos y phi_rel0 es la distancia angular en la que el resorte no presente elongación.

Finalmente, para la instancia FixedVel0, solo esnecessary indicar la velocidad angular que ha de imponer en su puerto de salute. En este caso, como uno de los extremos del resorte torsional está ligado a la pared fija, su velocidad angular tendrá que ser nula.

Terminada la construccion del modelo, se compila y se create una particion por defecto. Seguidamente, se create un experimento nuevouhno dato, una vez modificado, se muestra en la Figura 4.64.

En la figurasumaqueapreciarsequeeltempodesimulacionsehaestablishido en 50s.Tambienesdignode mentionque,dentro de la seccionINIT,aparece lainitializacion de dosvariablesbajoeintertario--Algebraicvariables.Este sedebea presenciade lasoz algebracos no lineales queEcosimProtraradesolvermediante tearing（paramasdetalles deesteconcepto，verelCapitulo5).Paraelexamplenpencuestionlovaloresqueaparen paralasvariablesde tearingsonadecuados.

A continuación, se lanza Monitor, una vez compiling el experimento, y se decide qué resulta de INTERES para visualizar. En este exemple, se pueda observar la evolución de la velocidad angular de ambas masas en rotación de las que seoulda deducir, por exemple, el sentido de giro de cada una de ellas en cada instante de tiempo. En estas conditiones, se create una nuevo planta gratica para representar las variables Inertia1.w e Inertia2.w.

```sql
EXPERIMENT exp1 ON Ex2.default  
DECLS  
INIT  
-- State variables  
Inertia2.w = 0  
-- Algebraic variables  
Inertia2.w' = 0  
Friction.sa = 0  
BOUNDINGS  
BODY  
REPORT_TABLE("reportAll", "*")  
TIME = 0  
TSTOP = 50  
CINT = 0.1  
INTEG()  
END EXPERIMENT 
```

Figura 4.64

Códio del experimento del ejempo 2.

Si se lanza la simulación, fácilly click en el botón Play, se obtiene la的回答a在哪。

![](images/2857c58bc9b940289f8e322cd5b14be9e11c6ef616d0a5e6ec3eb74863c0eefd.jpg)  
Figura 4.65

Resultado de la primera simulación del ejemplo 2.

En la figura anterior se apprecia que, desde el instante inicial hasta,approximamente,2 s, ambas masas giran en sentido positivo y van acelerando hasta alcantaruna velocidad maxima deanos $0,62\mathrm{rad / s}$ .A partir de este instante, siguen girando en sentido positivo pero van desacelerando (debido a laccion del resorte torsional),hastra detenerse en torno a los 4,5s. En ese momento, comienzan a adquirir velocidad pero girando en sentido negativo, repi- tiendo el proceso oscilatorio hasta pararse definitivamente pasadosunos $30~s$ del comienzo del movimiento.

Del mesmo modo que en el exemple 1, seoulda incluir datos o parámetros en el panel Watch Variables susceptibles de ser modificados, con el fin de observar el comportamento del)...   
sistema ante转型发展es. Por example,quebecamse el valor de la constante   
elastica del resorte torsional (datoc),estableciendo un nuevo valor de 0,7.Siesto sllva a cabo,la comparacion de la simulacion anterior con el resultado obtenido con el nuevo valor del parametro,da como resultado la Figura 4.66.

Resultado de lasegunda simulacióndelejemplo2.

![](images/1ca281130d25a94cec3a56414ef924b2fed0ef3c1170c5509e58dcf7142b65db.jpg)  
Figura 4.66

Las curvas que, en la leyenda de la ventana Plot_1, presentan el nombre de la variable seguido de (branch 2), corresponden a esta SECONDA simulación.

# 4.4.2.3

# Ejempl0 3

En este exemple se va a estar como combinar componentes de la libreria mecánica y de control en un modelo en el que se lleve a cabo la regulación de velocidad de una inercia en rotación mediante un controlador PI. Concretamente, esta inercia está sometada a una fricción proportional a la velocidad angular instantánea. El esquema está el mesmo que el做不到 en la Figura 4.59 pero considerando únicamente la inercia $J_{2} = 1$ kg·m² (a la que se le suministra el par T) con la fricción E. Todos los elementos parten del reposo con posición angular nula.

El modelo que representa elazo cerrado de control, llama Ex3, créé con Ecosim-Pro se muestra en lasuma figura:

![](images/ce4edf2eeaf9c768173cb04ccc5aa51be3ec01238d3ed030e3f69e3238a21316.jpg)  
Figura 4.67 Diagrama de objetos del exemple 3.

Los componentes a los que pertenecen cada una de las instanticias 创建as en el diagrama de la Figura 4.67 son los siguientes:

Tabla 4.24 Instancias y sus componentes en el ejempo 3.   

<table><tr><td>Instancia</td><td>Componente</td><td>Librería</td></tr><tr><td>Vel_Set_Point</td><td>AnalogSource</td><td>CONTROL</td></tr><tr><td>Controller</td><td>Cntrl.PI</td><td>CONTROL</td></tr><tr><td>Actuator</td><td>R_ActuatorTorque</td><td>MECHANICAL</td></tr><tr><td>Friction</td><td>R_BearingFriction</td><td>MECHANICAL</td></tr><tr><td>Inertia</td><td>R_Inertia</td><td>MECHANICAL</td></tr><tr><td>Angular_Velocity_Sensor</td><td>R_AbsoluteSensorVelocity</td><td>MECHANICAL</td></tr></table>

La configuración de atributos modificados de cada una de las instantías se indica en la tabla",[25]

Tabla 4.25 Atributos modificados de la instancia Vel_Set_Point del ejemplo 3.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>source</td><td>ENUM CONTROL. SourceOption</td><td>SourceSTEP</td></tr><tr><td>Tstart</td><td>REAL</td><td>10</td></tr></table>

Como pueda observarse, la consigna sera una entrada escalón, de amplitud unitaria, en la que el salto se produce a los 10 s. De la instancia Actuator no hay nada que se pueda configurar y en las instancias Controller, Inertia y Angular_Velocity_Sensor seLEAN todos los parámetros y datos configurable en sus valeurs por defecto. Por su parte, de la instancia Friction se edit a el dato tau_pos de tipo TABLE_1D, quédando como se muestra en la Figura 4.68.

Seguidamente, se compilation el componente, se create una partación por defecto y se define un nuevo experimento. En esteultimate tan solo se modifica el tiempo de simulación a工程技术 de la variable TSTOP que se encontrar en la sección BODY de su número fuente.

Configuración de la tabla tau_pos del ejemplo 3.

![](images/22440edd9fdd477f3dd83345e46492d52067626cbb37badb95251de657e04532.jpg)  
Figura 4.68

![](images/aaee2dc4cb5d8990f30642b5e98712db0d32798ffb82a6cecb1aeced94f4168e.jpg)  
Resultado de la simulación del ejemplo 3 con $Kp = 1$ y $Ti = 100$ .

Posteriormente, se lanza la simulación en Monitor,representando gráficamente la consigna de velocidad angular (variable Vel_Set_Point.s_out.signal[1]) jusqu'à la velocidad angular de la inercia (variable Inertia.w). El的结果ado se muestra en la figura",[6]

![](images/d88b895583bf57181985944b6ba45d4a4e05e98fb7b74224ff3d26a02d5432b1.jpg)  
Figura 4.69

Puede disfríarse que laitters es muy lenta en su trayectoria de seguimiento de la consigna, lo que resulta en un transistorio de duración excessiva. Por lo tanto, se va a registrar de paliar esta situación modificando las constantes del controlador. Paraarlo, seañaden al panel Watch Variables los datos Controller.k[1] y Controller. Ti[1], establishiendo su valor a 4 y a 10, respectively. El的结果ado obtenido tras la simulación es el que aparece en la Figura 4.70.

Puede disfrçarse que, en este caso, la dinámica de seguímiento de la consigna de velocidad angular es más satisfactoria.

Figura 4.70   
![](images/2e1c7a908387b58831d105029fd04f502912167bcf00c78175851bbdbde01eef.jpg)  
Resultado de la simulación del ejemplo 3 con $Kp = 4$ y $Ti = 10$ .

![](images/a3f054061622b821e7effd4aff2f7803a66d497d865843560e5464a938e02f25.jpg)

# Librería térmica

Como en anteriores apartados, en los siguientes apartados se va describir othera de las librarias incluidas en EcosimPro, en concreto la libreriaTERMICA. El proceso descriativo sera el mesmo que antes: se comenzaran con puertos y componentes para finalizar con algunos ejemplos de aplicacion.

# 4.5.1

# Puertos y componentes

La libreriaTERMICA presenta dos temas enumerativos (Material, que define una série de materiales para los que se han predefinido sus propiedades termicas, y PropMat, que define dichas propiedades), un tipo de puerto (Thermal), que define el intercambio de calor entre dos componentes y una série de componentes abstractos y realizables por el usuario. Estos ultimos se describen con detaille en el Thermal Networks Library Reference Manual y pueda agruparse en las siguientes categorías:

- Sensors: components Q_Sensor, T_Sensor, etc.   
- Nodos términicos: componentes BNode, DNode, DNodeMat, DNphases, etc.   
- Conductores,aislantes y calentadores: componentes GL, GR, HeatFlowMultiplier, Heater, Insulation, Peltier, Radiator, TD_GL, etc.   
- Elementos con comportamentoTERMICO: componentes Cylinder, Cylinder.AI, Plate, Saddle, VCHP, Wall, etc.

# 4.5.2 Ejemplo

A continuación se muestra un exemple de aplicación de algunos de los componentes que proporción la libreria para Obtener la的回答a simulada de un sistemas tírmico típico. Concretamente, se trata de un modelo de conductor de calor a工程技术 de una pared constituida por tres capas de differentes materiales (fibra de vidrio-alminio-fibra de vidrio) y expuesta a un entorno irradiante.

Para modelar este sistemas se ha Creation, empleando componentes disponibles, el diagrama de objetos como en la Figura 4.71, llama Ex1, bajo de la librería THERMAL_EXAMPLES, que se introdujo al principio del capitulo.

Diagrama de objetivos del ejempo de uso de la librezza temática.

![](images/b3125cae060d2704a732bf578eb8cad70105190a672eb39265bb7afb157cc32a.jpg)  
Figura 4.71

Como puede aparearse de la figura anterior, se observa intuitivamente una correspundencia clara entre los componentes introducidos en el modelo y los elementos que forman parte del sistemas real. En la tabla?sigaune se muestran los componentes a los que pertenecen cada una de las instancias incluidas en el modelo.

Tabla 4.26 Instancias y sus componentes en el ejempo de uso de la libreriaTERMICA.   

<table><tr><td>Instancia</td><td>Componente</td><td>Librería</td></tr><tr><td>Layer1</td><td>Wall</td><td>THERMAL</td></tr><tr><td>Layer 2</td><td>Wall</td><td>THERMAL</td></tr><tr><td>Layer 3</td><td>Wall</td><td>THERMAL</td></tr><tr><td>Conductor</td><td>GR</td><td>THERMAL</td></tr><tr><td>Environment</td><td>BNode</td><td>THERMAL</td></tr></table>

Los atributos modificados de cada una de estas instancias se muestran de la Tabla 4.27 a Tabla 4.29

Tabla 4.27 Atributos modificados de la instancia Layer1 del ejempo.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>mat</td><td>ENUM THERMAL. Material</td><td>GFC</td></tr><tr><td>e</td><td>REAL</td><td>0,001</td></tr></table>

Tabla 4.28 Atributos modificados de la instancia Layer2 del ejempo.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>mat</td><td>ENUM THERMAL.Material</td><td>Aluminium</td></tr><tr><td>e</td><td>REAL</td><td>0,02</td></tr></table>

Tabla 4.29 Atributos modificados de la instancia Layer3 del exemple.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>mat</td><td>ENUM THERMAL.Material</td><td>GFC</td></tr><tr><td>e</td><td>REAL</td><td>0,001</td></tr></table>

De las tablas anteriores se apprecia que tan solo se han Modifications los datos correspondientes al tipo de material de cada capa (mat) y el espesor de las mismas $(e)$ .

Tabla 4.30 Atributos modificados de la instancia Conductor del ejempo.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>REF</td><td>REAL</td><td>0,5</td></tr></table>

En este caso, únicamente se ha Modifications el factor de irradiación.

Tabla 4.31 Atributos modificados de la instancia Layer3 del ejemplo.   

<table><tr><td>Parámetro o dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>mat</td><td>ENUM THERMAL.Material</td><td>GFC</td></tr><tr><td>e</td><td>REAL</td><td>0,001</td></tr></table>

Finalmente, para la instancia Environment no se ha alterado el valor por defecto de ningún atributo.

A continuación se create una parteción por defecto como de costumbre y un nuevo experimento. El número de este se muestra en lasuma figura:

```txt
EXPERIMENT expl ON Ex1.default
DECLS
INIT
-- State variables
BOUNDNS
-- Set expressions for boundary variables: v = f(t;...)
Environment.s_temperature.signal[1] = 1000 + 273.15
Layer1.tp_in.q[1] = 0
BODY
REPORT_TABLE("reportAll", "*")
TIME = 0
TSTOP = 2500
CINT = 10
INTEG()
END EXPERIMENT 
```

Figura 4.72

Experimento para el ejemplo de uso de la libreria termica.

En la Figura 4.72 puede acontearse que se han generate dosCONDITIONES de contorno,debidas a los puertos que se han dejado sin conectar en el modelo. La primera de ellas corresponde al calor suministrado por el puerto de entrada de la capa mas interna de la pared (la instancia Layer1),que es nula bajo que no hay aporte calorifico por ese lado.La seguda de las conditiones de contorno es la seals de temperatura a introducir por el puerto s_tempature,de tipo analog_signal,de la instancia Environment,correspondiente a la temperatura del本身就是. Como la variable signal se define en el componente con unidades de grados Kelvin,seeda claro que se pretende establecer para el entorno de la pared una temperatura constante de $1000^{\circ}\mathrm{C}.$ Finalmente,se ha fijo un tiempo de simulacion de $2500\mathrm{s}$ y un intervalo de communicacion de $10s$

Una vez compiling el experimento y cargado en Monitor, se pretende 创建 una nuevoGRAFICA en la que se observes la evolución de la energia ambiente, como como la correspondiente a las temperatas de las caras interna y externa de la pared. Paraarlo, se haceblick en elbotón New Plot y se incluyen como variables a representar Environment.tp_in.Tc[1],Layer3,tp_out.Tc[1]y Layer1.tp_in.Tc[1].

TrasOLLOWARALSIMULación,elresultadoeselmostradoenla figura siguiente:

Resultado de la simulación del ejempo de uso de la libreria térmica.

![](images/fef285f36e7f5b96d02334616cb45bf79b2668d2ff0b5ae50fea8f5c3d7f9317.jpg)  
Figura 4.73

En estaGRAMa, la variable Layer1.tp_in.Tc[1] corresponde a la temperatura de la cara interna de la pared,@m间隙 que la variable Layer3.tp_out.Tc[1] es la correspondiente a la de la cara externa,es decir,la que se encuentra en contacto directo con el entorno.

Si se desea observar el efecto queiene la modificacion de los espesores de una o varias de las capas, no hay mas que incluir los datos $e$ de cada una deellas en el panel Watch Variables, tal y como se ha sido a cabo en ejemplos anteriores.

Si, por exemple, se hace diez vezes mayor el espesor de la capa más interna, se obtiene el的结果adoamente en la Figura 4.74.

Puede aparearse como, al augmentar el citado espesor, la evolución de la temperatura de la cara interna de la pared es más lenta.

![](images/a3b6e4b987fe6715f001a194d4c0746f6a44af16cd06d501f0c92c7ffc2c2ccf.jpg)  
Figura 4.74

Resultado   
comparativo de las   
simulaciones del   
modelo con dos   
espesores differsentes   
para la capa interna de   
la pared.

# 4.6

# Librería electrica

Comoultimate caso,se va a describir other de las librerias incluidas en EcosimPro:la libreria electrica.En el Capitulo 3 se mostró como crear desde cero una libreria de este tipo,partiendo de su definacion textual paraasar la asignacion de componentes graficos.Ahora se va a partir de una libreria ya confecionada para,a partir deella,crearalgunos componentes mas complejos.

# 4.6.1

# Puertos y componentes

La version 2 de la librería electrica incorpora en EcosimPro no posee temas enumerativos y sólo define un tipo de puerto (elec), que incluye la tensión y la corriente en un punto de connexion. Por otherwise, se establen cinco componentes abstractos y una gran calidad de componentes realizables por el usuario. Estos componentes, clasificados en las siguientes categorías, se describen con detalle en el manual correspondiente (Electrical Library Reference Manual).

- Fuentes: componentes CCCS, CCVS, CurrentConstant, CurrentSignal, CurrentSine, VCCS, VCVS, VoltageConstant, VoltageSignal, VoltageSine, etc.   
- Sensors: components SensorCurrent, SensorPotential, SensorVoltage, etc.   
- Elementos pasivos: componentes Capacitor, Conductor, Inductor, Resistor, Coupled Inductor, Ground, etc.   
- Semiconductores: components Diode, IdealDiode, IdealThyristor, IdealGTOThyristor, IdealOpAmp, IdealOpAmp3Pin, NMOS, NPN, PNP, PMOS, etc.

- Commutadores: componentes ControlledIdealCommutingSwitch, ControlledIdealSwitch, IdealSwitch, etc.   
- Lineas: componentes Line_LRCG, LineRC, etc.

# 4.6.2 Ejemplos

A continuación se muestra una série de ejemplos de aplicación construidos a partir de componentes proportionados por la libería electrica de EcosimPro, aImagen y semejanza de loledge a cabo para el resto de librarias descriñas.

# 4.6.2.1 Ejempto 1

Se pretendeimilarelcircuitoelectricorepresentadoenla figura siguiente:

Circuito eletrico del exemple 1.

![](images/d78284a958ed4088d8b1d04c51bdc4af049518d617fca2a89933402881f0bc0f.jpg)  
Figura 4.75

Los values de los datos caracteristicos de los elementos del circuito se muestran en lasuma table:

Table 4.32 Datos del circuito del exemple 1.   

<table><tr><td>Elemento</td><td>Valor</td></tr><tr><td>R1</td><td>1000</td></tr><tr><td>R2</td><td>100</td></tr><tr><td>R3</td><td>100</td></tr><tr><td>L</td><td>0,1</td></tr><tr><td>C</td><td>1e-3</td></tr><tr><td>E</td><td>5</td></tr><tr><td>V1.Vpeak</td><td>10</td></tr><tr><td>V1.freqHz</td><td>100</td></tr><tr><td>VI</td><td>20e-3</td></tr></table>

Para construir el Modelo, se selección la libría ELECTRICAL_EXAMPLES, previamente creada, y se haceblick en el botón New. El nuevo componente recibira el nombre de Ex1.

Seguidamente, se selección la libreria electrica en el panel Workspace, con el fin de selección de ella los componentes que se deseen. El diagrama de objetos finalmente obtenido es el de la Figura 4.76.

Figura 4.76   
![](images/f39749cfd31ed53da2d8d1f878343a194b198f74ed10d7c3be9c5cc475d29f11.jpg)  
Diagramadeobjectodelcircuitoelectricodelejemplo1.

En lasuma table se presentan las instancias y componentes correspondientes introducidos en el modelo.

Tabla 4.33 Instancias y componentes del circuito del ejemplo 1.   

<table><tr><td>Instancia</td><td>Componente</td><td>Librería</td></tr><tr><td>R1</td><td>Resistor</td><td>ELECTRICAL</td></tr><tr><td>R2</td><td>Resistor</td><td>ELECTRICAL</td></tr><tr><td>R3</td><td>Resistor</td><td>ELECTRICAL</td></tr><tr><td>V1</td><td>VoltageSine</td><td>ELECTRICAL</td></tr><tr><td>L</td><td>Inductor</td><td>ELECTRICAL</td></tr><tr><td>C</td><td>Capacitor</td><td>ELECTRICAL</td></tr><tr><td>E</td><td>VoltageConstant</td><td>ELECTRICAL</td></tr><tr><td>Vi</td><td>CurrentConstant</td><td>ELECTRICAL</td></tr><tr><td>Ground</td><td>Ground</td><td>ELECTRICAL</td></tr></table>

La configuración de atributos modificados de cada una de las instalarias introducidas se muestra de la Tabla 4.34 a Tabla 4.41.

Tabla 4.34 Atributos modificados de la instancia $R1$ del exemple 1.   

<table><tr><td>Dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>R</td><td>REAL</td><td>1000</td></tr></table>

Tabla 4.35 Atributos modificados de la instancia R2 del exemple 1.   

<table><tr><td>Dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>R</td><td>REAL</td><td>100</td></tr></table>

Table 4.36 Atributos modificados de la instancia R3 del ejemplo 1.   

<table><tr><td>Dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>R</td><td>REAL</td><td>100</td></tr></table>

Tabla 4.37 Atributos modificados de la instancia $V1$ del ejemplo 1.   

<table><tr><td>Dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>Vpeak</td><td>REAL</td><td>10</td></tr><tr><td>freqHz</td><td>REAL</td><td>100</td></tr></table>

Tabla 4.38 Atributos modificados de la instancia $L$ del ejemplo 1.   

<table><tr><td>Dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>L</td><td>REAL</td><td>0,1</td></tr></table>

Tabla 4.39 Atributos modificados de la instancia $C$ del ejemplo 1.   

<table><tr><td>Dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>C</td><td>REAL</td><td>1e-3</td></tr></table>

Table 4.40 Atributos modificados de la instancia $E$ del exemple 1.   

<table><tr><td>Dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>V</td><td>REAL</td><td>5</td></tr></table>

Tabla 4.41 Atributos modificados de la instancia Vi del ejemplo 1.   

<table><tr><td>Dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>I</td><td>REAL</td><td>20e-3</td></tr></table>

Los datos que se han modificado en这些东西 cuadros de dialogo son bastante autodescriptivos, en relacion con los datos del circuito mostrados en la Tabla 4.33. Una vez compiling el componente y generate una partecion por defecto, se create un experimento cuandoIELDose Modifications para que quede como en la Figura 4.77.

Dada la dinamica rápida del sistema, se establiece el tiempo de simulación en tan solo 15 ms y el intervalo de communicator en $1\mu s$ imponiendo conditiones iniciales nulas tanto para la tension en bornes del condensador como para la corriente en la bobina.

```txt
EXPERIMENT expl ON Ex1.default  
DECLS  
INIT  
-- State variables  
C.v = 0  
L.i = 0  
BOUNDNS  
BODY  
REPORT_TABLE("reportAll", "*")  
TIME = 0  
TSTOP = 0.015  
CINT = 1e-6  
INTEG()  
END EXPERIMENT 
```

Compilado el experimento y executado en Monitor, se可以选择 elegir graficar在哪quiera de las variables que pudieran resultar deinteresting, típicallye在哪quiera de las caidas de tension en los componentes pasivos o las corrientes que circularan por ellos. Por exemple, si se replica el modelo representando grificamente la tension en la bobina $L$ ,se obtiene el的结果toistoardo enlaFigura4.78.

![](images/c3b34a17e691b6cbb00ed2e7cf15f2e3057170825459b5789087e9d3c22d7840.jpg)

# 4.6.2.2 Ejempl0 2

En este caso, se deseaimilar el circuito cuiyo esquema se presenta en la Figura 4.79.

![](images/6ed105eee243bc0b3a0e4568d7f518cfc5e36770e8c91a72b96d9bb17f9abe34.jpg)  
Figura 4.79

# Figura 4.77

Códio del experimento para el exemple 1.

Figura 4.78

Caía de tensión en la bobina $L$ para el exemple 1.

Circuito eletrico del exemple 2.

Como hipótesis de partir, la entrada Ve pueda ser una forma de onda cualesra. Inicialmente, los datos de los elementos de este circuito son los siguientes:

Tabla 4.42 Instancias y componentes del circuito del ejemplo 1.   

<table><tr><td>Elemento</td><td>Valor</td></tr><tr><td>Ve</td><td>1 (constante)</td></tr><tr><td>R1</td><td>1000</td></tr><tr><td>C1</td><td>1e-6</td></tr><tr><td>R2</td><td>1000</td></tr><tr><td>C2</td><td>1e-6</td></tr><tr><td>Rcarga</td><td>100</td></tr><tr><td>Ganancia AO</td><td>1e6</td></tr></table>

Empleando componentes de la libreria electrica incorpora en EcosimPro, se construye el diagrama de objetivosamente en la Figura 4.80, que forma el componente Ex2 de la libreria ELECTRICAL_EXAMPLES.

Diagramadeobjectodelodelodecircuitoelectriclejemplo2.

![](images/158037565366d6199c1fe997927e0de70f976234aa518b7018c044b8fa093552.jpg)  
Figura 4.80

Lasdietes instancias, sus componentes correspondientes y la libreria a la que pertenecen, se muestran en la Tabla 4.43.

Se puedaajsir que se emplean instancias de los componentes AnalogSource y Voltage-Signal, de forma que pueda utiliser en el modelo qualquier forma de onda de las contempladas en AnalogSource. Internacional se podra haberdeferado desconectado el puerto s_in de Ve, de mannersque en la seccion BOUNDS del experimento se hubiera especificado la func tion temporal que se眼看a.

Tabla 4.43 Instancias y componentes del circuito del ejemplo 2.   

<table><tr><td>Instancia</td><td>Componente</td><td>Librería</td></tr><tr><td>R1</td><td>Resistor</td><td>ELECTRICAL</td></tr><tr><td>R2</td><td>Resistor</td><td>ELECTRICAL</td></tr><tr><td>C1</td><td>Capacitor</td><td>ELECTRICAL</td></tr><tr><td>C2</td><td>Capacitor</td><td>ELECTRICAL</td></tr><tr><td>Ve</td><td>VoltageSignal</td><td>ELECTRICAL</td></tr><tr><td>AO</td><td>IdealOpAmp3Pin</td><td>ELECTRICAL</td></tr><tr><td>Load</td><td>Resistor</td><td>ELECTRICAL</td></tr><tr><td>Input</td><td>AnalogSignal</td><td>CONTROL</td></tr><tr><td>Ground</td><td>Ground</td><td>ELECTRICAL</td></tr></table>

La configuración de atributos modificados de cada una de las instalarias introducidas en el nuevo componente se presentan de la Tabla 4.44 a Tabla 4.46.

Tabla 4.44 Atributos modificados de la instancia $R1$ del ejemplo 2.   

<table><tr><td>Dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>R</td><td>REAL</td><td>1000</td></tr></table>

Tabla 4.45 Atributos modificados de la instancia $R2$ del exemple 2.   

<table><tr><td>Dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>R</td><td>REAL</td><td>1000</td></tr></table>

Tabla 4.46 Atributos modificados de la instancia Load del ejempo 1.   

<table><tr><td>Dato</td><td>Tipo</td><td>Valor</td></tr><tr><td>C</td><td>REAL</td><td>100</td></tr></table>

Los atributos de las capacities $C_1$ y $C_2$ seLEAN a su valor por defecto, asi como los del amplificador operacional (instancia $AO$ ) y los de Input. De la instancia Ve no es precise configurar nada.

Tras la compilation sin errors del componente y la 创建 de una partecipación por defecto, se create un nuevo experimento, cuando se modifica para que resulte como el de la Figura 4.81.

Al igual que sucedía en el ejemplo 1, el tiempo de simulación y el intervalo de comunicación son muy pequeños, fjando estas a los mismos valores que en el citado ejemplo.

Seguidamente se compila este experimento y se simula el modeloemployado Monitor. En el caso del exemple presentado, típically的结果 deinteresteda observacion de la evolucion

# Figura 4.81

Códio del experimento para el ejempo 2.

```txt
EXPERIMENT exp1 ON Ex2.default
DECLS
INIT
-- State variables
C1.v = 0
C2.v = 0
BOUNDNS
BODY
REPORT_TABLE("reportAll", "*")
TIME = 0
TSTOP = 0.015
CINT = 1e-6
INTEG()
END EXPERIMENT 
```

de la caía de tensión en la resistencia de energia. Por lo tanto, se create una nuevo grafica hacer click en New Plot y escogiendo del cuadro de dialogo de selección de variables a Load.v. El的结果ado de la simulación se muestra en la Figura 4.82.

Resultado de la simulación para el circuito del exemple 2 cuando Ve es constante.

![](images/754c7a2300209a79ff3bb9f0c1ff37950c24668ed8aa6fd8902f650ccd3f8e3d.jpg)  
Figura 4.82

Puede observarse de la figura anterior el periodo transistorio que tiene lugar en la tensión de la resistencia de energia durante la energia de los condensadores introducidos en el circuito.

Se pueda observar también la evolución de la tension en Bornes de la resistencia de cargo cuando la entrada Ve es, por exemple, una entrada senoidal. Paraarlo, se introducen en el panel Watch Variables, de laforma ya indicapreviamente,los datos Input.Amp,Input.Period y Input.source a工程技术 del cuadro de dialogo correspondiente. Los values para这些东西ados se muestran en la Tabla 4.47.

El的结果de la simulacion se muestra en la Figura 4.83.

Table 4.47 Datos a modificar para que Ve sea una entrada senoidal en el exemple 2.   

<table><tr><td>Dato</td><td>Valor</td></tr><tr><td>Input.Amp</td><td>1</td></tr><tr><td>Input.Period</td><td>0,005</td></tr><tr><td>Input.source</td><td>Source_Sine</td></tr></table>

![](images/9c2605cdf9d45c9d381b8eac3cca5c28ea6b2f1ed785b24cedc60df3fa09fee2.jpg)  
Figura 4.83

Resultado de la simulación para el circuito del exemple 2 cuando Ve es senoidal.

Puede恭喜se también el periodo transistorio que aparece con estas conditiones.

![](images/403d53dce284a9f3159c3b9167cd0537e015bd388a12874b02c8471b3f05f950.jpg)

# Tratamente matemático del modelo

Capitulo

5

5.1

# Tratimiento de ecuaciones en EcosimPro

A la hora de realizar una simulación, EcosimPro no codifica las ecuaciones tal y como lascribe el usuario, sino que realiza una série de transformaciones para书写 the problema de una forma más Conveniente. En este capítulo se abollarán cuales son estas transformaciones y qué métodos numéricosemplea para realizar la simulación. Paraarlo se analizarán algunos ejemplos caracteristicos.

5.1.1

# Generación automática de ecuaciones

Para ilustrar la problema en la generación de ecuaciones a partir de un componente de usuario o de un esquematico, se va a utiliser un exemple generado a partir de la libreria ELECTRICAL. La vista esquamática del mesmo se muestra en la Figura 5.1.

Una vez compiling tal y como se describio en los Capitulos 2 y 3, su número fuente se muestra en la vista de source code de la Figura 5.2. Este número ha sido generado automatistically por EcosimPro para convertir el esquemaGRAMO en un componente escrito en EL. Algunos parámetros se han modificado respecto a los originales, y aparecen en la section TOPOLOGY como Non default value. Las sentencias CONNECT determinan que componentes se han connectado entre si.

![](images/48d5496bb3a599e1271500aeb8294e2974b9e64a6e510e31d67729aba4cfb528.jpg)  
Figura 5.1 Circuito electrico.   
Figura 5.2   
Códio fuente del   
circuito electrico.

-- Generated automatically by - EcosimPro - 4.4 - 12/22/2007-   
USE ELECTRICAL   
COMPONENT ElecCircuit   
TOPOLOGY ELECTRICAL.Resistor R1( $\mathrm{R} = 1000$ -- Non default value. ) ELECTRICAL.Capacitor C2( $C = 1e - 006)$ ELECTRICAL.Capacitor C1( $C = 1e - 006)$ ELECTRICAL.Resistor R2( $\mathrm{R} = 1000$ -- Non default value. ) ELECTRICAL.Ground Ground1 ELECTRICAL.VoltageConstant Vo( V = 5 -- Non default value. ) CONNECT C1.e_p TO R1.e_n CONNECT C2.e_p TO R1.e_n CONNECT R2.e_p TO R1.e_n CONNECT Ground1.e_p TO R2.e_n CONNECT C2.e_n TO Ground1.e_p CONNECT C1.e_n TO Ground1.e_p CONNECT Vo.e_p TO R1.e_p CONNECT Ground1.e_p TO Vo.e_n   
END COMPONENT

Las conexiones forman una relacion de equivalencia, es decide: si el puerto $u$ está connectado con $v$ y $v$ está connectado con $w$ ,對於 $u$ está connectado con $w$ . Aplicando esta relacion a los CONNECT anteriores se obtienen las classes de equivalencia tal como se observa en la Tabla 5.1:

Tabla 5.1 Clases de equivalencia.   

<table><tr><td>Clase</td><td>Extremos</td></tr><tr><td>1</td><td>Vo.e_p,R1.e_p</td></tr><tr><td>2</td><td>R1.e_n,C1.e_p,C2.e_p,R2.e_p</td></tr><tr><td>3</td><td>Ground1.e_p,Vo.e_n,R2.e_n,C1.e_n,C2.e_n</td></tr></table>

Para determinar que ecuaciones genera EcosimPro, en primer lugar hay que ver como están definidos los componentes que se utilizen en el circuito.

Para analizar el puerto elec se hace lo siguientes: en la vista deCORDo,se hace click en ELECTRICAL y a continuacion en la pestaña Files se hace click en ELEC_Port.el,mostrado en la Figura 5.3.Se han definido dos variable reales: $\nu$ ,que es de tipo EQUAL,lo which quiere decir que tomará el mesmo valor en todos los elementos de la clase de equivalencia,e $i,$ ,que es de tipo SUM,por lo que lasuma de las intensidades de las instantias connectadas sera igual a cero. Estos conceptos se analizaron en el Capitulo 3.

USE CONTROL

PORT elec "Electrical port type" EQUAL REAL v "Potential at pin" SUM REAL i "Current flowing into the pin" END PORT

Figura 5.3

Códio de ELEC_Port.el.

En la Figura 5.4 se muestra el número correspondiente a OnePort que seswana en el fichero ELEC_CompAbstract.el.

```txt
ABSTRACT COMPONENT OnePort "Abstract component with one electrical port = Two Pins" PORTS IN elec e_p "Positive pin" IN elec e_n "Negative pin" DECLS REAL i "Current flowing from pin e_p to pin e_n (A)" REAL v "Voltage drop between the two pins = e_p.v - e_n.v (V)" CONTINUOUS V = e_p.v - e_n.v 0 = e_p.i + e_n.i i = e_p.i   
END COMPONENT 
```

Figura 5.4

Códio para OnePort.

El componente One_port se ha definido abstracto y por tanto no se pueda instanciar. Consta de dos puertos $e_p$ y $e_n$ de tipo elec. Se ha definido como positivo el sentido de entrada al puerto por medio de la cláusula IN. Internacional define dos variables: $\nu$ correspondiente

al voltaje e i correspondiente a la corriente. En la sección CONTINUOUS se.Encuentran las tres ecuacionesbasicasde todo componente que derives deOnePort,a saber:

- La tensión del componente es la diferencia de tensión entre los extremos.   
- Como se ha definido el sentido positivo de los puertos hacía adentro, la ecuación 2 expresa que la corriente que entre por $e\_ p$ sale por $e\_ n$ .   
- La intensidad del componente es la queonga por $e_p$ .

En la Figura 5.5, Figura 5.6 y Figura 5.7 se muestra el número del fichero ELEC_Comp-Basic.el para las resistencias, condensadores y tierra, Respectivamente.

# Figura 5.5

Códio para Resistor.

COMPONENT Resistor IS_A OnePort "Resistor" DATA REAL R=1 "Resistance (Ohm)" CONTINUOUS $\mathbb{R}^{\star}\mathbf{i} = \mathbf{v}$ END COMPONENT

El componente Resistor derives de la clase OnePort (por medio de la cláusula IS_A), por tanto hereda todas sus variables y ecuaciones. Sólo define un parámetro $R$ que es el valor de la resistencia y una ecuación: La Ley de Ohm.

# Figura 5.6

Códio para Capacitor.

```txt
COMPONENT Capacitor IS_A OnePort "Electrical Capacitor" DATA REAL C=1e-6 "Capacitance (F)" CONTINUOUS i = C*v' END COMPONENT 
```

Igual que la clase Resistor, Capacitor derivada de OnePort. Define el parámetro de la capacité del condensador y la ecuación constitutiva.

# Figura 5.7

Cólico para Ground.

COMPONENT Ground
	"Ground of an electrical circuit"
	PORTS
	IN elec e_p
	CONTINUOUS $\mathrm{e\_p.v} = 0$ END COMPONENT

El componente Ground no hereda de ninguna clase. Solo define un puerto que sirve de conexión con losDEMAS componentes que llama $e\_ p$ y una ecuación obvia: la tensión en tierra es cero.

La fuente constante se encuesta en el:fichero ELEC_CompSources.el. Su numero se puede ver en la Figura 5.8.El componente VoltageConstant hereda de OnePort y anade un parametro $V_{y}$ una ecuacion.

COMPONENT VoltageConstant IS_A OnePort "Source for constant voltage" DATA REAL V=1 "Value of constant voltage (V)" CONTINUOUS $\mathbf{v} = \mathbf{V}$ END COMPONENT

# Figura 5.8

Códio para la fuente constante.

Ya se pueda entender como se generate las ecuaciones del modelo. Esto se realiza mediante los siguientes pasos:

- Paso 1: se escogen todas las ecuaciones de todos los componentes, incluidas las heridas. A cada variable se le antepone el nombre del componente seguido de un punto.

Ecuaciones para $R1$

$$
R 1. v = R 1. e \_ p. v - R 1. e \_ n. v
$$

$$
0 = R 1. e \_ p i. i + R 1. e \_ n. i
$$

$$
R 1. i = R 1. e \_ p. i \tag {5.1}
$$

$$
R 1. R \cdot R 1. i = R 1. \nu
$$

Ecuaciones para $R2$

$$
R 2. v = R 2. e \_ p. v - R 2. e \_ n. v
$$

$$
O = R 2. e _ {-} p i. i + R 2. e _ {-} n. i
$$

$$
R 2. i = R 2. e \_ p. i \tag {5.2}
$$

$$
R 2. R \cdot R 2. i = R 2. v
$$

Ecuaciones para $C1$

$$
C 1. v = C 1. e _ {-} p. v - C 1. e _ {-} n. v
$$

$$
0 = C 1. e \_ p i + C 1. e \_ n. i
$$

$$
C 1. i = C 1. e _ {-} p. i \tag {5.3}
$$

$$
C 1. i \cdot C 1. C = C 1. v ^ {\prime}
$$

Ecuaciones para C2:

$$
C 2. v = C 2. e _ {-} p. v - C 2. e _ {-} n. v
$$

$$
0 = C 2. e \_ p i + C 2. e \_ n. i
$$

$$
C 2. i = C 2. e _ {-} p. i \tag {5.4}
$$

$$
C 2. i \cdot C 2. C = C 2. v ^ {\prime}
$$

Ecuaciones para Ground1:

$$
\text {G r o u n d} 1. e \_ p. v = 0 \tag {5.5}
$$

Ecuaciones para V:

$$
V o. v = V o. e \_ p. v - V o. e \_ n. v
$$

$$
O = V o. e \_ p i + V o. e \_ n. i
$$

$$
V o. i = V o. e \_ p. i \tag {5.6}
$$

$$
V _ {0}. v = V _ {0}. V
$$

- Paso 2: Por cada grupo de puertos conectados se generate las siguientes ecuaciones:

- Si la variable del puerto elec es de tipo EQUAL, se anade una ecuación por cada par de componentes de la clase de equivalencia con lasuma forma:

$$
\text {c o m p o n e n t e 1 . v a r i a b l e} = \text {c o m p o n e n t e 2 . v a r i a b l e}
$$

— Si la variable es de tipo SUM, se anade una sola ecuación con lasuma estruc-tura: en el miembro izquierdo aparecen lasuma de los puertos IN y en el miembro correcho lasuma de los puertos OUT.

En este exemple el puerto elec tiene una variable SUM que es $i$ y una variable EQUAL que es $\nu$ . Partiendo de la Tabla 5.1 las ecuaciones generadas por cada clase son:

- Clase 1:

$$
V o. e \_ p. v = R 1. e \_ p. v
$$

$$
V o. e \_ p. i + R 1. e \_ p. i = 0 \tag {5.7}
$$

- Clase 2:

$$
R 1. e \_ n. v = C 1. e \_ p. v
$$

$$
R 1. e \_ n. v = C 2. e \_ p. v
$$

$$
R 1. e _ {-} n. v = R 2. e _ {-} p. v \tag {5.8}
$$

$$
R 1. e \_ n. i + C 1. e \_ p. i + C 2. e \_ p. i + R 2. e \_ p. i = 0
$$

- Clase 3:

$$
\text {G r o u n d} 1. e \_ p. v = V o. e \_ n. v
$$

$$
\text {G r o u n d} 1. e \_ p. v = R 2. e \_ n. v
$$

$$
\text {G r o u n d} 1. e _ {-} p. v = C 1. e _ {-} n. v \tag {5.9}
$$

$$
\text {G r o u n d} 1. e \_ p. v = C 2. e \_ n. v
$$

$$
\text {G r o u n d} 1. e _ {-} p. i + V o. e _ {-} n. i + R 2. e _ {-} n. i + C 1. e _ {-} n. i + C 2. e _ {-} n. i = 0
$$

El Sistema está formado por las ecuaciones de (5.1) a (5.9). En total son 32 ecuaciones.

El valor de los datos no varía durante todo el proceso de integración (siempre son conocidos). Los estados son asimismo conocidos en cada bajo de integración. LasDSLasvariables (algebraicas y derivadas) se deben despejar pororden en cada una de las ecuaciones delsystema. Integrando las derivadas, se obtienen los values de lasvariables de estado para el singularmente bajo de integración.

Cuantas variables para calcular tiene el sistemas? Analizando componente a componente se tiene:

- Puerto elec. Dos variables: $\nu  \in  i$ .   
- Componente OnePort. Sus variables son: $e\_p.v, e\_p.i, e\_n.v, e\_n.i, i, v$   
- Componente Resistor. Sus variables son las mismas que las de OnePort, en total 6.Ana-de el parámetro $R$ .   
- Componente Capacitor. Sus variables son las mismas que las OnePort, en totalphis. Como la variable $\nu^{\prime}$ aparece derivada, $\nu$ es variable de estado y por tanto conocida. Añe el parámetro C.

- Componente Ground: Sus variables son $e\_ p.v$ , $e\_ p.i$ , en total dos variables.   
- Componente Constant source: Como derives de OnePort y no anade ninguna;nueva variable, estas son las mismas que en OnePort, en total theirs. Anade el parámetro $V$ .

Contando todas las variables se Tiene: $2\times 6$ (Resistencias/Resistors) $+2\times 6$ (Condensados/Capacitors) $+1\times 6$ (Fuente constante/Constant source) $+1\times 2$ (Tierra/Ground) $= 32$ variables para calcular por medio de las ecuaciones. Tanto los parámetros como las variables de estado se conocen durante todo el proceso de integrazione.

Creando la partecion por defecto y seleccionando en el menu contextual de la particnla option View Mathematical Model, se ve que las variables son 39, como se muestra en la Figura 5.9, que se clasifican en: datos (DATAVAR), explicitas (EXPLICIT),variables de estado (DYNAMIC), derivadas (DERIVATIVE). $\text{念}$ Que significa cada uno de thesetips?

- Las variables de tipo dato (DATAVAR) son aquellas que se han definido en la section DATA de los componentes y por tanto su valor no necesita ser calculado en tiempo de simulacióndeferido a que permanecen constantes alo largodel tiempo.

<table><tr><td>NUM</td><td>NAME</td><td>UNITS</td><td>EQUIV-TO</td><td>TYPE</td><td>MATH-TYPE</td><td>INITIAL</td><td>LRANGE</td><td>RRANGE</td></tr><tr><td>1</td><td>C1.C</td><td>F</td><td></td><td>REAL</td><td>DATA_var</td><td>1e-006</td><td></td><td></td></tr><tr><td>2</td><td>C1.e_n.i</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>3</td><td>C1.e_n.v</td><td></td><td>18</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>4</td><td>C1.e_p.i</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>5</td><td>C1.e_p.v</td><td></td><td>7</td><td>REAL</td><td>DYNAMIC</td><td></td><td></td><td></td></tr><tr><td>6</td><td>C1.i</td><td>A</td><td>4</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>7</td><td>C1.v</td><td>V</td><td></td><td>REAL</td><td>DYNAMIC</td><td></td><td></td><td></td></tr><tr><td>8</td><td>C1.v&#x27;</td><td></td><td></td><td>REAL</td><td>DERIVATIVE</td><td></td><td></td><td></td></tr><tr><td>9</td><td>C2.C</td><td>F</td><td></td><td>REAL</td><td>DATA_var</td><td>1e-006</td><td></td><td></td></tr><tr><td>10</td><td>C2.e_n.i</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>11</td><td>C2.e_n.v</td><td></td><td>18</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>12</td><td>C2.e_p.i</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>13</td><td>C2.e_p.v</td><td></td><td>7</td><td>REAL</td><td>DYNAMIC</td><td></td><td></td><td></td></tr><tr><td>14</td><td>C2.i</td><td>A</td><td>12</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>15</td><td>C2.v</td><td>V</td><td>7</td><td>REAL</td><td>DYNAMIC</td><td></td><td></td><td></td></tr><tr><td>16</td><td>C2.v&#x27;</td><td></td><td>8</td><td>REAL</td><td>DERIVATIVE</td><td></td><td></td><td></td></tr><tr><td>17</td><td>Ground1.e_p.i</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>18</td><td>Ground1.e_p.v</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>19</td><td>R1.R</td><td>Ohm</td><td></td><td>REAL</td><td>DATA_var</td><td>1000.</td><td></td><td></td></tr><tr><td>20</td><td>R1.e_n.i</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>21</td><td>R1.e_n.v</td><td></td><td>7</td><td>REAL</td><td>DYNAMIC</td><td></td><td></td><td></td></tr><tr><td>22</td><td>R1.e_p.i</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>23</td><td>R1.e_p.v</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>24</td><td>R1.i</td><td>A</td><td>22</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>25</td><td>R1.v</td><td>V</td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>26</td><td>R2.R</td><td>Ohm</td><td></td><td>REAL</td><td>DATA_var</td><td>1000.</td><td></td><td></td></tr><tr><td>27</td><td>R2.e_n.i</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>28</td><td>R2.e_n.v</td><td></td><td>18</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>29</td><td>R2.e_p.i</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>30</td><td>R2.e_p.v</td><td></td><td>7</td><td>REAL</td><td>DYNAMIC</td><td></td><td></td><td></td></tr><tr><td>31</td><td>R2.i</td><td>A</td><td>29</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>32</td><td>R2.v</td><td>V</td><td>7</td><td>REAL</td><td>DYNAMIC</td><td></td><td></td><td></td></tr><tr><td>33</td><td>Vo.V</td><td>V</td><td></td><td>REAL</td><td>DATA_var</td><td>5.</td><td></td><td></td></tr><tr><td>34</td><td>Vo.e_n.i</td><td></td><td>22</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>35</td><td>Vo.e_n.v</td><td></td><td>18</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>36</td><td>Vo.e_p.i</td><td></td><td>20</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>37</td><td>Vo.e_p.v</td><td></td><td>23</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>38</td><td>Vo.i</td><td>A</td><td>20</td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>39</td><td>Vo.v</td><td>V</td><td>33</td><td>REAL</td><td>DATA_var</td><td>5.</td><td></td><td></td></tr></table>

Figura 5.9

Variables y sus tips.

- Las variables explicadas (EXPLICIT) nécessitan Obtenerse a partir de las ecuaciones de los componentes, y por tanto las ecuaciones debenordenarse de tal forma que todas ellas sean calculadas por una y solo una ecuación.   
- Las variables de estado (DYNAMIC) son variables que eneldom活动现场 aparecen derivadas en el modelo y su valor se obtiene integrando el modelo por un algo-rimo de integrazione.   
- Las variables derivadas (DERIVATIVE) son las complementarias de las variables de estado como se ha indicado y expresan la derivada respecto a la variable independiente del sistema (normalmente el tiempo). Por exemple $C1.v'$ es la derivada respecto a $C1.v$ . Estas variables se calcularan de forma explicita.

Además existen los siguientes temas de variables:

- Las variables algebraicas (ALGEBRAIC) son variables que no han podido ser calculadas por métodos explicitos y se resuelven por un resolverdor implicito de forma iterativa. Aparecen en todos los laxos algebraicos no lineales del modelo y se calculan de forma implicita.   
- Las variables de contorno (BOUNDARY) son variables continuas (como REAL) que el usuario ha decide que seran conditiones de contorno y no son calculadas internamente. La diferencia con los datos (DATAVAR) es que pueda ser dadas como variables independentes del tiempo y no solo como una constante.   
- Las variables discretas (DISCRETE) son todas las variables que no sean de tipo REAL (es decide son INTEGER, BOOLEAN, STRING o FILEPATH) y las etiquetadas como DISCR REAL. Son variables que EcosimPro no tratara de calcularlas nunca del sistema de ecuaciones y son responsabilidad del modelador cambiarlas de forma discrete en el modelo (tipically en los bloques INIT y DISCRETE).   
- Parametros de construcción. Son parámetro usados en componentes y puertos en el momento de su instanciación. Son usados para dimensional arrays o Conjunto de ecuaciones y no pueda ser modificados en ningún momento afterwards. Los datos (DATA.Var) también permanecen constantes durante los calculos,可以更好 ser modificados entre dos calculos, los parámetros de construcción no.

El Jacobiano del modelo lo forman las variables de estado (DYNAMIC) y las variables algebraicas (ALGEBRAIC). Los métodos numéricos para integrar el modelo calculan los valeurs de las variables de estado y algebraicas. Para que la integrazione numérica puedaVLV a cabo es necessario dar al integrador el valor iniciai de las variables de estado y algebraicas (normalmente en el bloque INIT del experimento). Las ecuaciones de residuos que guian al integrador son generadas automatamente por EcosimPro en base a transformaciones symbólicas del bloque de ecuaciones global.

Por tanto, y a modo de resumen, el tratimiento matematico del modelo de EcosimProsole necessita "despejar" las variables que Sean de algo nuo de these dos tips: explicitas o derivadas,las demas o no intenta calcularlas (DATA,BOUNDARY y DISCRETE) o se calculan con un resolvedor (DYNAMIC y ALGEBRAIC).

Volviendo al View Mathematical Model, su columna EQUIV-TO indica que variable es equivalente a la correspondiente en la columna NAME. Por exemple, la variable número 3

C1.e_n.v es equivalente a la variable numero 18 Ground1.e_p.v. La equivalencia se traduce en que toman exactamente los mismos values las dos variables y que por tanto, se possible sustituir una variable por othera en las ecuaciones donde la prima este presente, sin que el sistema se vea afectado. Esto permite reducir el numero de variables y el de ecuaciones. Dos variables equivalentes seDICen que son alias.

La equivalencia entre variables se establishe por medio de "ecuaciones de alias", que son de la forma variable1 = variable2. Para este exemple las ecuaciones de alias son:

- Para $R1$ : $R1.i = R1.e\_ p.i$   
- Para R2: $R2.i = R2.e\_ p.i$   
- Para C1: C1.i = C1.e_p.i   
- Para C2: $C2.i = C2.e\_ p.i$   
- Para $V_o: V_o.i = V_o.e\_p_i.y$ $V_o.v = V_o.V$   
- Para la clase 1: $V_{0}.e\_p.\nu = R1.e\_p.\nu$   
- Para la clase 2: $R1.e\_n.v = C1.e\_p.v = C2.e\_p.v = R2.e\_p.v$   
- Para la clase 3: Ground1.e_p.v = V0.e_n.v = R2.e_n.v = C1.e_n.v = C2.e_n.v

EcosimPro utilizes que Ground1.e_p.v = 0 y jusqu'à con las ecuaciones de alias de la clase 3 deduce que:

$$
V o. v = V o. e \_ p. v
$$

$$
R 2. v = R 2. e _ {-} p. v
$$

$$
C 1. \nu = C 1. e _ {-} p. \nu \tag {5.10}
$$

$$
C 2. v = C 2. e _ {-} p. v
$$

Teniendo en cuenta los alias de la clase 2 y los dos ultimos alias, se tiene:

$$
C 2. v ^ {\prime} = C 1. v ^ {\prime} \tag {5.11}
$$

Tambienrealiza la siguiente transformacion:

las ecuaciones

$$
O = V o. e \_ p. i + V o. e \_ n. i
$$

$$
O = V o. e \_ p. i + R 1. e \_ p. i \tag {5.12}
$$

$$
O = R 1. e \_ p. i + R 1. e \_ n. i
$$

- las sustituya por estas equivalentes:

$$
O = V o. e \_ p. i + V o. e \_ n. i
$$

$$
R 1. e \_ p. i = V o. e \_ n. i \tag {5.13}
$$

$$
R 1. e \_ n. i = V o. e \_ p. i
$$

Los conjuntos de alias están formados por todas las ecuaciones y variables de alias. Se recogen en la Tabla 5.2.

Tabla 5.2 Ecuaciones de alias.   

<table><tr><td>Ecuaciones</td><td>Variables</td></tr><tr><td>R1.i = R1.e_p.iR1.e_p.i = Vo.e_n.i</td><td>R1.i, [R1.e_p.i],Vo.e_n.i</td></tr><tr><td>R2.i = R2.e_p.i</td><td>R2.i, [R2.e_p.i]</td></tr><tr><td>C1.i = C1.e_p.i</td><td>C1.i, [C1.e_p.i]</td></tr><tr><td>C2.i = C2.e_p.i</td><td>C2.i, [C2.e_p.i]</td></tr><tr><td>Vo.i = Vo.e_p.iVo.e_p.i = R1.e_n.i</td><td>Vo.i,Vo.e_p.i, [R1.e_n.i]</td></tr><tr><td>Vo.v = Vo.V</td><td>[Vo.v],Vo.V</td></tr><tr><td>Vo.e_p.v = R1.e_p.v</td><td>Vo.e_p.v, [R1.e_p.v]</td></tr><tr><td>R1.e_n.v = C1.e_p.vR1.e_n.v = C2.e_p.vR1.e_n.v = R2.e_p.vC1.v = C1.e_p.vC2.v = C2.e_p.vR2.v = R2.e_p.v</td><td>[C1.v], C1.e_p.v, C2.v, C2.e_p.v, R2.v, R2.e_p.v, R1.e_n.v</td></tr><tr><td>C1.v&#x27; = C2.v&#x27;</td><td>[C1.v&#x27;], C2.v&#x27;</td></tr><tr><td>Ground1.e_p.v = Vo.e_n.vGround1.e_p.v = C1.e_n.vGround1.e_p.v = C2.e_n.vGround1.e_p.v = R2.e_n.v</td><td>[Ground1.e_p.v],Vo.e_n.v, C1.e_n.v, C2.e_n.v, R2.e_n.v</td></tr></table>

De cada Conjunto de alias se eliminan las ecuaciones, y se sustituyen las variables por una delconjunto (EcosimPro escoge la que está entre corchetes).Si seCNTAN las ecuaciones eliminadas,son 19 (no se considera $C1.\nu^{\prime} = C2.\nu^{\prime}$ ),pues no forma parte delconjunto inicial de ecuaciones).El systemafinal tendrá $32 - 19 = 13$ ecuaciones.El numero devariables a despejar también se reduce a 13.En la Figura 5.10 se recogen las ecuaciones finalejunto con lasvariablesdealiasya sustituidas:

Ecuaciones finale del systema.

```ini
[9] Ground1.e_p.v = 0 {E@Ground1.e_p.v@}  
[10] R1.e_p.v = Vo.v + Vo.e_n.v {E@R1.e_p.v@}  
[2] R1.v = R1.e_p.v - R2.v {E@R1.v@}  
[1] R1.e_p.i = R1.v / R1.R {E@R1.e_p.i@}  
[8] R2.e_p.i = R2.v / R2.R {E@R2.e_p.i@}  
[11] R1.e_n.i = -Vo.e_n.i {E@R1.e_n.i@}  
[3] C2.e_p.i + C1.e_p.i + R2.e_p.i + R1.e_n.i = 0. {L@C2.e_p.i@1}  
[6] C1.e_p.i = C1.C * C1.v' {L@C1.e_p.i@1}  
[4] C2.e_p.i = C2.C * C1.v' {L@C1.v'@1}  
[5] C1.e_n.i = -C1.e_p.i {E@C1.e_n.i@}  
[7] R2.e_n.i = -R2.e_p.i {E@R2.e_n.i@}  
[12] C2.e_n.i = -C2.e_p.i {E@C2.e_n.i@}  
[13] Ground1.e_p.i = 0 {E@Ground1.e_p.i@} 
```

![](images/f323fce35d5827aa81f95b23c7cdb5c7ff717506df48d3009c8fa551dfedf434.jpg)

# Asignación de la causality

Una vez generadas las ecuaciones, el suiviente Paso es decide en quéorden se resuelven las variables del modelo. Aparte de ser el punto de vista del usuario final EcosimPro es un lenguaje acausal, como se indica en el Capitulo 1, está claro que para realizar cualquier simulación con un modelos esnecessary convertir elconjunto de ecuacioneswrites por el usuario enotroconjuntodeecuacionesescritasde forma secuencial,ondecadalineacontenga variables que hayan sido previamente calculadas. EcosimPro implementa estas ecuaciones en un lenguaje causal, en este caso $C + +$ . Este過程 se denomina asignacion de la causality. En EcosimPro se describe elsystemapor medio de ecuaciones,el compiling deciduedeqalles elorden adecuado para cada ecuacion yla variableque resuelve.

# 5.2.1 Ejemplo preliminar

En la Figura 5.11 se observa un sistema mecánico compuesto por una pared, un muelle, una mesa y una fuerza constante aplicada a la mesa.

![](images/d5f110fff93ab9aa0abe5b3a72eabc69dff7e3a4d99f412a8ec262344a641fc5.jpg)  
Figura 5.11 Sistema mecánico.

El muelle se conecta a la pared por su extremo izquierdo. El extremo derechojo ejerce una fuerza de recuperacion sobre la masa $m$ . La fuerza $F_{c}$ actua sobre $m$ desplazandola hacer la derecha. La variable $x$ representa la posicion de $m$ en elsystema de coordinadas.

Las ecuaciones del sistemason:

$$
F = F _ {k} + F _ {c} \tag {1}
$$

$$
F _ {k} = - k \cdot (x - x _ {0}) \quad [ 2 ]
$$

$$
F = m \cdot a \tag {5.14}
$$

$$
v ^ {\prime} = a \tag {4}
$$

$$
x ^ {\prime} = v \tag {5}
$$

$$
x _ {0} = 0 \tag {6}
$$

La clasificacion de las variables realizada por EcosimProenia:

- Datos: $F_{c}, k, m$   
- Explicitas: $F, F_{k}, a, x_{0}$   
Derivadas: $x^{\prime},\nu^{\prime}$   
- Estados: $x, \nu$

Se llama asignación de causality alorden especializo en el que se despejan las variables en cada ecuación. Para poder explicar esta asignación se utilizes a recurso didáctico de un grafo bipartito. Este método suele emplearse para describir la asignación de ecuaciones a variables. En los nodos de la izquierda se writesen los número de las ecuaciones (como losmostatlos en la ecuación 5.14) y en los nodos de la derecha las variables no conocidas del sistema (explicitas y derivadas). Si la variable TIME apareciera en una ecuación se considerará como conocida y por tanto no tendrá asociado ningún nods. Así el grafo de este sistemas es el que se ve en la Figura 5.12. En el se ve en trazo continuo la asociación de variables-ecuaciones, por exemple, la prima ecuación tiene como variables $F \gamma F_{k}$ , la segunda $F_{k}$ y $x$ , y assi suscesivamente.

Grafo bipartito del   
sistema.

![](images/47ac1ed098ece4514f1acd368fd04496427c0ea75d144a4b68d8423b19fedfae.jpg)  
Figura 5.12

Los criterios a la hora de decideir el order en el que se resuelven las ecuaciones son:

- Regla-1: Si una ecuación Tiene una sola variable entoces dicha variable se despeja en esta ecuación.   
- Regla-2: Si una variable pertenece a unaunda ecuacion, eta variable se despeja en esta ecuacion. Se debe esperar a que las demas variables de la ecuacion hayan sido despejadas en otheras ecuaciones previamente.

Despejando $x^{\prime},x_{0}$ y $\nu^{\prime}$

![](images/ddbde885cb212e8a8e680bd1145cd5317d78334d62edb449176d3ad5dc9214c5.jpg)  
Figura 5.13

Aplicando these criterios al grafo de la Figura 5.12, seiene que por la Regla-1 $x'$ se despeja en [5] y $x_0$ en [6]; por la Regla-2 $v'$ se deben despejar en [4]. En la Figura 5.13, con linea discontinua de punto se ha trazado la variable que despeja cada ecuacion, por ejemplo, la ecuacion [5] despeja la variable $x'$ . En trazado con lineas y punto se ha dibujado la variable, $v'$ , que se despejará de la ecuacion [4], según la Regla-2. En el paso suiviente, como $x_0$ ya se ha despejado, la ecuacion [2] tendría sólo la variable $F_k$ por despejar,對於ces por la Regla-1 $F_k$ iddy asociada a [2]. Así el grafo sera el de la Figura 5.14.

Figura 5.14   
![](images/fbf909db657f1ba89bfb8c243335d3fd13b50ab2db880fca1a27af3e9333a631.jpg)  
Despejando $F_{k}$

Por la Regla-1 en la ecuación [1] se debe despejar $F$ . Por la misma regla a se despeja en [3]. La variable de la que dependía $\nu'$ en [4] para poder despejarse ya se ha asociado. El grafo final se muestra en la Figura 5.15.

El Sistema yaordenado con la variable a despejar introducida entre corchetes [ ] en cada ecuacion sera el suiviente:

$$
\begin{array}{l} \left[ x ^ {\prime} \right] = v \\ \left[ x _ {0} \right] = 0 \\ [ F _ {k} ] = - k \cdot (x - x _ {0}) \\ [ F ] = F _ {k} + F _ {c} \tag {5.15} \\ F = m \cdot [ a ] \\ [ v ^ {\prime} ] = a \\ \end{array}
$$

Figura 5.15   
![](images/2773cdf25ff92df82758b4e5ac5813aee6e52595974a387de6af8aae12855f44.jpg)  
Grafo bipartito final.

# 5.2.2 Asignación de causality en EcosimPro

En elApartado 5.2.1 se ha visto un procedimiento practico para asignar variables a ecuaciones.A continuacion se expondra un nuevo ejempo que muestra el proceso que signe EcosimPro para determinar elorden en el que se despejan lasvariables.Paraarlo seutilizar alequema de la Figura 5.16.

Circuito para ejemplo de asignacion de causidad.

![](images/f77bb071e929be46d3e1375b055c667a998aed66b9a3958d833191f16d09c54b.jpg)  
Figura 5.16

El circuito está formado por una fuente senoidal de $50\mathrm{Hz}$ y $5\mathrm{V}$ de tension $(V_0)$ , 2 resistencias $(R1$ y $R2)$ y dos condensadores $(C1$ y $C2)$ . Las variables $i1$ e $i2$ representan las corrientes que circulan por la prima y la segunda malla respectivamente. Las ecuaciones para este circuito son:

$$
v _ {0} = 5 \cdot \sin (1 0 0 \cdot P I \cdot T I M E) \tag {1}
$$

$$
v _ {1} = R _ {1} \cdot i _ {1} \tag {2}
$$

$$
v _ {2} = R _ {2} \cdot i _ {2} \tag {3}
$$

$$
v _ {c 1} ^ {\prime} = \frac {i _ {1} - i _ {2}}{C _ {1}} \tag {5.16}
$$

$$
v _ {c 2} ^ {\prime} = \frac {i _ {2}}{C _ {2}} \tag {5}
$$

$$
v _ {0} = v _ {1} + v _ {c 1} \tag {6}
$$

$$
v _ {c 1} = v _ {2} + v _ {c 2} \tag {7}
$$

La clasificacion de variables es:

- Constantes: PI   
- Datos: $R_{1}, R_{2}, C_{1}, C_{2}$   
- Independientes: TIME   
Derivadas: $\nu_{c1}^{\prime},\nu_{c2}^{\prime}$   
- Estados: $\nu_{c1},\nu_{c2}$   
- Explicitas: $\nu_{0},\nu_{1},\nu_{2},i_{1},i_{2}$

La selección de variables-ecuaciones, regidas por los criterios de asignación de causality está lasuma: De la ecuación [1] se obtendra el valor de $\nu_{0}$ (resulta claro que establescido el valor para el tiempo, se pueda Obtener el valor de $\nu_{0}$ ).

$$
[ v _ {0} ] = 5 \cdot \sin (1 0 0 \cdot P I \cdot T I M E) [ 1 ] \tag {5.17}
$$

Conocido $\nu_{0}$ , se pueda despejar las variables $\nu_{1}$ en [6] y $\nu_{2}$ en [7], puis tanto $\nu_{c1}$ como $\nu_{c2}$ son variables de estado y por lo tanto siempre se conocen en caso bajo de integrazione (debido a que $\nu_{c1}^{\prime}$ y $\nu_{c2}^{\prime}$ se integran al final de cada bajo de integrazione, dando los values de $\nu_{c1}$ y $\nu_{c2}$ para el seguido bajo).

$$
\begin{array}{l} \nu_ {0} = [ \nu_ {1} ] + \nu_ {c 1} \\ \nu_ {c 1} = \left[ v _ {2} \right] + v _ {c 2} \quad [ 7 ] \tag {5.18} \\ \end{array}
$$

Conocidas $\nu_{1}$ y $\nu_{2}$ , se pueda despejar $i_{1}$ e $i_{2}$ de las ecuaciones [2] y [3].

$$
\begin{array}{l} \nu_ {1} = R _ {1} + \left[ i _ {1} \right] \\ v _ {2} = R _ {2} + \left[ i _ {2} \right] \quad [ 3 ] \tag {5.19} \\ \end{array}
$$

Porultimate,de las ecuaciones [4] y [5] se despeja $\nu_{c1}^{\prime}$ y $\nu_{c2}^{\prime}$

$$
\begin{array}{l} [ v _ {c 1} ^ {\prime} ] = \frac {i _ {1} - i _ {2}}{C _ {1}} \\ \left[ v _ {c 2} ^ {\prime} \right] = \frac {i _ {2}}{C _ {2}} \quad [ 5 ] \tag {5.20} \\ \end{array}
$$

Esteistema,ordenado con las variables que se van a despejar en cada ecuacion quedarria:

$$
\begin{array}{l} [ v _ {0} ] = 5 \cdot \sin (1 0 0 \cdot P I \cdot T I M E) (1) \\ v _ {0} = \left[ v _ {1} \right] + v _ {c 1} (6) \\ v _ {c 1} = \left[ v _ {2} \right] + v _ {c 2} (7) \\ v _ {1} = R _ {1} \cdot [ i _ {1} ] (2) \\ v _ {2} = R _ {2} \cdot [ i _ {2} ] (5.21) \\ \left[ v _ {c 1} ^ {\prime} \right] = \frac {i _ {1} - i _ {2}}{C _ {1}} (4) \\ \left[ v _ {c 2} ^ {\prime} \right] = \frac {i _ {2}}{C _ {2}} (5) \\ \end{array}
$$

Una vez que se ha asignado causality al sistema, resolverlo es sencillo. Al principio de cada paso de integración se conocen TIME, $\nu_{c1} \gamma \nu_{c2}$ . Utilizando las ecuaciones anteriores se calcula $\nu_{0}, \nu_{1}, \nu_{2}, i_{1}, i_{2}, \nu_{c1}^{\prime} \gamma \nu_{c2}^{\prime}$ . Integrando estas dos ultimas se obtiene el valor de $\nu_{c1} \gamma \nu_{c2}$ para elsignificantorado integrazione. Elalgorithmo se muestra en la Figura 5.17.

Se ha visto como se podra realizar manualmente la simulación. Pero, volviendo a la pregunta inicial del exemple ÚCuál es el proceso que sigue EcosimPro para la asignación de la calidad? En los apartados siguientes se做不到arlos conceptos necessarios para tenerlo.

EcosimPro no trabaja con grafos, como los utilizados de forma didáctica en apartados anteriores, sino que lo hace a工程技术 de matrices. De esta manière se implementan la asociación de ecuaciones-variables. En primer lugar EcosimPro establishe la matriz de incidencia original, $M$ , donde se recoge por cada ecuación las variables que están presentes.Esta matriz está formada por uno y ceros. Si la variable de la columna $c$ , aparece en la ecuación de la fila $f$ ,對於 el elemento $M_{f,c}$ es 1. Para las cuales variables que no se encontrartran en la ecuación se writescribe cero.

Algoritmo de simulación.

![](images/0240c8c88c4eb2dd6e11ab16a23fc7de741cad1f5955463fe2d061d5a311bf2b.jpg)  
Figura 5.17

Para el ejemplo del circuito anterior la "matriz de incidencia original" es:

$$
\begin{array}{l} v _ {0} \quad v _ {1} \quad v _ {2} \quad v _ {c 1} ^ {\prime} \quad v _ {c 2} ^ {\prime} \quad i _ {1} \quad i _ {2} \\ [ 1 ] \left( \begin{array}{l l l l l l l} 1 & 0 & 0 & 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 1 & 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 1 & 0 & 1 & 1 \\ 0 & 0 & 0 & 0 & 1 & 0 & 1 \\ 1 & 1 & 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 & 0 & 0 & 0 \end{array} \right) \end{array} \tag {5.22}
$$

Asignada la causality, se forma la matriz de incidencia ordinada, que en el ejemploGMT.   
citado es:

$$
\left[ \begin{array}{l l l l l l l} v _ {0} & v _ {1} & v _ {2} & i _ {1} & i _ {1} & v _ {c 1} ^ {\prime} & v _ {c 2} ^ {\prime} \\ 1 & 0 & 0 & 0 & 0 & 0 & 0 \\ 1 & 1 & 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 1 & 1 & 0 \\ 0 & 0 & 0 & 0 & 1 & 0 & 1 \end{array} \right] \tag {5.23}
$$

Se observa que esta matriz es triangular inferior en la que la diagonal está formada porodos. En general se busca una matriz triangular inferior por bloques (BLT).El problema consiste en partir de la matriz de incidencia original y por medio de permutaciones de filas y columnasURT a la matriz BLT.

El primer paso para encontrar la matriz $BLT$ , consiste en transformar la matriz de incidencia original aplicandole el denominado algoitmo del maximum transversal que busca encontrar queonga el maximum numero de uno en la diagonal, mediante permutaciones de columnas.

Se muestran, a continuación, uno ejentes de transformación de matrices por medio del máximo transversal.

1. Partiendo de la matriz: $A = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 1 & 0 & 0 \end{pmatrix}$ y realizando la asigniente permutation de co-  
lumnas $1\to 3,2\to 1$ y $3\to 2$ seiene su Tmaximo transversal: $MT(A) = \begin{pmatrix} 1 & 0 & 0\\ 0 & 1 & 0\\ 0 & 0 & 1 \end{pmatrix}$   
2. Sea ahora la matriz: $B = \begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix}$ , la asigniente permutacion de columnas $1 \rightarrow 2, 2 \rightarrow 3$ y $3 \rightarrow 1$ aplicada a $B$ obtiene su maximum transversal dato por $MT(B) = \begin{pmatrix} 1 & 0 & 0 \\ 1 & 1 & 0 \\ 0 & 0 & 1 \end{pmatrix}$ .   
3. Considerando la matriz $C = \begin{pmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix}$ se ve que hay una columna de ceros, que corresponderia a una variable que no está presente en ninguna ecuacion. Se diceentries,que el systema presenta una singularidad.Su maxima transversal sera:

$$
M T (C) = \left(\begin{array}{c c c}1&0&0\\0&1&0\\1&0&0\end{array}\right) y \text {l a p e r m u t a c i o n :} 1 \rightarrow 3, 2 \rightarrow 1 y 3 \rightarrow 2.
$$

APLICando este processo a la matriz de incidencia del exemple del circuito de la Figura 5.16 se Tiene que su maxima transversal es:

$$
M T = \left( \begin{array}{c c c c c c c} 1 & 0 & 0 & 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 1 & 0 & 0 & 0 & 1 \\ 0 & 1 & 1 & 1 & 0 & 0 & 1 \\ 0 & 0 & 1 & 0 & 1 & 0 & 0 \\ 1 & 0 & 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 & 0 & 0 & 1 \end{array} \right) \tag {5.24}
$$

Y la permutación está $1 \to 1, 2 \to 6, 3 \to 7, 4 \to 4, 5 \to 5, 6 \to 2, 7 \to 3$ .

Para lasuma transformacion de la matriz de incidencia original es requisite aclarar una series de conceptos sobre Grafos.

Sea una matriz $A = (a_{ij})$ deorden $N\times N$ , a la que se le pueda asociar un grafo dirigido, $G$ , de la?singularmente forma: El numero de vertices de $G$ es $N$ . Se dibuja una arista dirigida del vertice i al vertice j siempre que $a_{ij} = 1$ . Los elementos de la diagonal se ignoran.

Si $A = \left( \begin{array}{cccc}1 & 1 & 1 & 0\\ 0 & 1 & 1 & 0\\ 0 & 1 & 1 & 1\\ 0 & 0 & 0 & 1 \end{array} \right),$ el grafo asociado seria el de la Figura 5.18.

Grafo dirigido  
asociado a la matriz $A$ .

![](images/a17d12bacd516822b27dfa4934b11aa0d7992e6ca4f2e35700b4075ec73a8f7b.jpg)  
Figura 5.18

Elsuma pao es hallar las componentes conexas del grafo y orderarlas. Pero primo hay que definir quse entiende por conexo.Un Conjunto de vertics, $V$ ,del grafo se dice conexo si dados dos vertics cualesquiera de $V$ existe un camino entre los de ida y vuelta. Una componente conexa, $C,$ ademas cumple lasuma propidad: si se anade un verticeequalquiera que no este en C,la componente deja de ser conexa.En la Figura 5.18 las componentes conexas son $\{1,2,3\}$ y $\{4\}$

Además de calcular las componentes conexas, esnecessary dotarlas de unorden:se dice queuna componente conexa $C$ es anterior a other $C^\prime$ ,siexistena flecha dealgun nods de $C^\prime$ a $C$ .Obviamente no puede haber other flecha partiendo de un nods de $C$ que vaya a $C^\prime$ (si no $C$ y $C^\prime$ formarian parte de la misma componente conexa).Elorden de las componentes conexas de la Figura 5.18 es $C_1 = \{4\}$ y $C_2 = \{1,2,3\}$

Volviendo al exemple del circuito de la Figura 5.16, su matriz $MT$ es:

$$
M T = \left( \begin{array}{c c c c c c c} v _ {0} & i _ {1} & i _ {2} & v _ {c 1} ^ {\prime} & v _ {c 2} ^ {\prime} & v _ {1} & v _ {2} \\ 1 & 0 & 0 & 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 1 & 0 & 0 & 0 & 1 \\ 0 & 1 & 1 & 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 & 1 & 0 & 0 \\ 1 & 0 & 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 0 & 0 & 0 & 1 \end{array} \right) \tag {5.25}
$$

Su grafo asociado se muestra en la Figura 5.19.

Grafo de la Matriz MT.

![](images/203fbb2d668a1a085388847deaad175a48162e6cbb78d527146ff14afc88df59.jpg)  
Figura 5.19

Las componentes conexas estan formadas por nodos individuales. Existen varias formas deordenar las componentes conexas,una possible eleccion es: $\{1\} ,\{6\} ,\{7\} ,\{2\} ,\{3\} ,\{4\}$ 5).Para construir la matriz BLT partirando de laordenacion anterior,se aplica la permutacion: $1\to 1,6\to 2,7\to 3,2\to 4,3\to 5,4\to 6,5\to 7$ .Esta permutacion se aplica a filas y columnas de $MT$ ,quendo:

$$
B L T = \left( \begin{array}{c c c c c c c} v _ {0} & v _ {1} & v _ {2} & i _ {1} & i _ {2} & v _ {c 1} ^ {\prime} & v _ {c 2} ^ {\prime} \\ 1 & 0 & 0 & 0 & 0 & 0 & 0 \\ 1 & 1 & 0 & 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 1 & 0 & 0 & 0 \\ 0 & 0 & 1 & 0 & 1 & 0 & 0 \\ 1 & 0 & 0 & 1 & 1 & 1 & 0 \\ 0 & 0 & 0 & 0 & 1 & 0 & 1 \end{array} \right) [ 1 ] \tag {5.26}
$$

Tambien es possible(otherordenpara las componentesconexas:{7},{3},{5},{1},{6}, $\{2\} ,\{4\}$ .Su permutacion asociada es: $7\to 1,3\to 2,5\to 3,1\to 4,6\to 5,2\to 6,4\to 7.\mathrm{Y}$ la matriz BLT para este caso:

$$
B L T ^ {\prime} = \left( \begin{array}{c c c c c c c} v _ {2} & i _ {2} & v _ {c 2} ^ {\prime} & v _ {0} & v _ {1} & i _ {1} & v _ {c 1} ^ {\prime} \\ 1 & 0 & 0 & 0 & 0 & 0 & 0 \\ 1 & 1 & 0 & 0 & 0 & 0 & 0 \\ 0 & 1 & 1 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 1 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 & 1 & 1 & 0 \\ 0 & 1 & 0 & 0 & 0 & 1 & 1 \end{array} \right) \tag {5.27}
$$

Lasuma.

Se compilation el número anterior, despues se create la partecion por defecto y se anade un experimento. Si se observa el:fichero SAMPLES.sample3.default.txt en el directorio autode de la libreria (cuya ruta es <directorio de instalacion de EcosimPro>\\USER_LIBS\\SAMPLES), Figura 5.21,se ve una descripción del modelo tal como lo ve EcosimPro,cuyas variables que dan resumidas en la Tabla 5.3:

Hay que不符ar que las variables de tipo explicito se ha despejado en su ecuacion. Por exemple, la variable i1 ha sido despejada en la ecuacion [2], ver Figura 5.21, linea 53.

En las lineas 30 a 39 se declaran las variables, su temas, valeurs iniciales, en qué vectores se almacenan y los indices correspondentes en dichos vectores.

Si se observan las lineas 49 a 55, se ve como EcosimPro ha asignado la causality. Así, por典型案例, la prima ecuación corresponde a [1] y la variable que despeja es $\nu_{0}$ {E@v0@@}; lasuma es [7] y la variable que despeja es $\nu_{2}$ {E@v2@@}; la tercera ecuación es [6] que ha sufrido una transformación algebraica, ha pasado de ser $\nu_{0} = \nu_{1} + \nu_{c1}$ a书写se como $\nu_{1} = \nu_{0} - \nu_{c2} - \nu_{2}$ .

Figura 5.20

Cólico de sample3.

```vba
COMPONENT sample3  
DATA  
REAL PI=3.14151926  
REAL R1=1000 UNITS "Ohm"  
REAL R2=1000 UNITS "Ohm"  
REAL C1=1e-6 UNITS "F"  
REAL C2=1e-6 UNITS "F"  
DECLS  
REAL v0 UNITS "V"  
REAL v1 UNITS "V"  
REAL v2 UNITS "V"  
REAL vc1 UNITS "V"  
REAL vc2 UNITS "V"  
REAL i1 UNITS "A"  
REAL i2 UNITS "A"  
CONTINUOUS  
v0 =5*sin(100*PI*TIME)  
v1 =R1*i1  
v2 =R2*i2  
vc1'=(i1-i2)/C1  
vc2' =i2/C2  
v0 =v1+vc1  
vc1=v2+vc2  
END COMPONENT 
```

Figura 5.21

Variables y ecuaciones de sample3.

```txt
1 Number of boxes (coupled subsystems of equations): 0  
2 Number of linear boxes: 0  
3 Number of nonlinear boxes: 0  
4 Number of EXPLICIT variables: 5  
5 Number of DERIVATIVE variables: 2  
6 Number of ALGEBRAIC variables: 0  
7 EXPLICIT + DERIVATIVE + ALGEBRAIC variables: 7  
8 Number of BOUNDARY variables: 0  
9 Size of Jacobian matrix (DYNAMIC+ALGEBRAIC): 2x2  
10 Sparsity factor in Jacobian matrix (% of zeros): 0  
11 Default integration method: DASSL  
12 TYPE VARIABLE DATA CONSTANT  
13 REAL 9 5 0  
14 INTEGER 0 0 0  
15 STRING 0 0 0  
16 TABLE 0 0 0  
17  
18 GLOBAL FLAGS:  
19 Remove derivatives FALSE  
20  
21 BOUNDARIES:  
22 ## bounds 0  
23  
24 USER DATA TYPES:  
25 ##symssizes 0 14  
26 TYPE NAME CNAME CINDEX  
27 MODEL VARIABLES:  
28 ##startsym  
29 NUM NAME UNITS EQUIV-TO TYPE MATH-TYPE INITIAL CNAME CINDEX LRANGE RRANGE  
30 1 C1 *** 1 REAL DATAVAR 1e-006 unkR 0 0  
31 2 C2 *** 2 REAL DATAVAR 1e-006 unkR 1 0 0  
32 3 PI *** 3 REAL DATAVAR 3.14151926 unkR 2 0 0  
33 4 R1 *** 4 REAL DATAVAR 1000 unkR 3 0  
34 5 R2 *** 5 REAL DATAVAR 1000 unkR 4 0  
35 6 i1 *** 6 REAL EXPLICIT NO unkR 5 0 0  
36 7 i2 *** 7 REAL EXPLICIT NO unkR 6 0 0  
37 8 v0 *** 8 REAL EXPLICIT NO unkR 7 0 0  
38 9 v1 *** 9 REAL EXPLICIT NO unkR 8 0 0  
39 10 v2 *** 10 REAL EXPLICIT NO unkR 9 0 0  
40 11 vc1 *** 11 REAL DYNAMIC NO dyn 0 0  
41 12 vc1' *** 12 REAL DERIVATIVE NO ldr 0 0  
42 13 vc2 *** 13 REAL DYNAMIC NO dyn 1 0 0  
43 14 vc2' *** 14 REAL DERIVATIVE NO ldr 1 0 0  
44  
45  
46 Note 3: In equations 'E' means explicit, 'I' implicit, 'L' linear,,'F' function  
47 SORTED EQUATIONS:  
48 ###eqts  
49 [1] v0 = 5. * sin(100. * PI * TIME) {E@v0@}  
50 [7] v2 = vc1 - vc2 {E@v2@}  
51 [6] v1 = v0 - vc2 - v2 {E@v1@}  
52 [2] i1 = v1 / R1 {E@i1@}  
53 [3] i2 = v2 / R2 {E@i2@}  
54 [4] vc1' = (i1 - i2) / c1 {E@vc1'@}  
55 [5] vc2' = i2 / c2 {E@vc2'@} 
```

Tabla 5.3 Variables del componente sample3.   

<table><tr><td>Variable</td><td>Tipo</td><td>Valor Inicial</td><td>Vector</td><td>Índice</td></tr><tr><td>C1</td><td>Dato</td><td>1e-6</td><td>unkR</td><td>0</td></tr><tr><td>C2</td><td>Dato</td><td>1e-6</td><td>unkR</td><td>1</td></tr><tr><td>PI</td><td>Dato</td><td>3.1415926</td><td>unkR</td><td>2</td></tr><tr><td>R1</td><td>Dato</td><td>1000</td><td>unkR</td><td>3</td></tr><tr><td>R2</td><td>Dato</td><td>1000</td><td>unkR</td><td>4</td></tr><tr><td>i1</td><td>Explicit</td><td></td><td>unkR</td><td>5</td></tr><tr><td>i2</td><td>Explicit</td><td></td><td>unkR</td><td>6</td></tr><tr><td>v0</td><td>Explicit</td><td></td><td>unkR</td><td>7</td></tr><tr><td>v1</td><td>Explicit</td><td></td><td>unkR</td><td>8</td></tr><tr><td>v2</td><td>Explicit</td><td></td><td>unkR</td><td>9</td></tr><tr><td>vc1</td><td>State</td><td></td><td>dyn</td><td>0</td></tr><tr><td>vc1&#x27;</td><td>Derivative</td><td></td><td>ldr</td><td>0</td></tr><tr><td>vc2</td><td>State</td><td></td><td>dyn</td><td>1</td></tr><tr><td>vc2&#x27;</td><td>Derivative</td><td></td><td>ldr</td><td>1</td></tr></table>

# 5.3

# Lazos algebraicos

Hasta el momento sólo se han visto sistemas en los que las variables se podía despejar expliquitamente. A continuación se muestran ejemplos de cuando this no es possible, bajo a la existencia de los denominados lazos algebraicos, tanto lineales como no.

# 5.3.1 Lazos lineales

Sea un sistema caracterizzato por el Conjunto de ecuaciones:

$$
x ^ {\prime} = 8 \cdot \cos (2 \cdot P I \cdot T I M E) \tag {1}
$$

$$
u + v + x = \text {T I M E} \tag {5.28}
$$

$$
2 \cdot u - 7 \cdot v = 6 \tag {3}
$$

Formando elgrafo que asocia ecuaciones con variables y aplicando las reglas 1 y 2 del apartado 5.2.1,se ve que $x^{\prime}$ se pueda emparejar con la ecuacion [1],pero que tanto u como

$\nu$ quedan sin asignar, como se muestra en la Figura 5.22. Se dice que las ecuaciones [2] y [3]RUNTO con las variables u y $\nu$ forman unazo.

Grafo bipartito del ejempo-4.

![](images/642433a15a4bfc75cec59a22fae3ff8002b5f2dfbf6fdb78955220f5d3306ecd.jpg)  
Figura 5.22

¿Cómo detecta EcosimPro los lazos? Lo hace a partir de la matriz de incidencias. Para el exemple anterior está es la?siga:

$$
\left( \begin{array}{c c c} x & u & v \\ \framebox {1} & 0 & 0 \\ 1 & \framebox {1} & 1 \\ 0 & \framebox {1} & 1 \end{array} \right) \left[ \begin{array}{l} 1 \\ 2 \\ 3 \end{array} \right] \tag {5.29}
$$

Se observa que es diagonal inferior por bloques. Estos bloques se han Seedalado en cajas. EcosimPro detecta que hay unazo porque elbloqueonde estan las ecuaciones [2] y [3]iene dimensiones $2\times 2$

Para similar este ejemplo se create en la libreria SAMPLES un nuevo ficHERo fuente llama loop. Despues, se codifica el componente loop tal como se muestra en el asignante lista.

Cólico para loop.

![](images/2dfa00373ec8f8713f8213cb156fafeca5b164ccdfa4363b01684f5f7fc06183.jpg)  
Figura 5.23

Para ver la causality asignada por EcosimPro: se compilation, se create la partecion por defection y un experimento para lazo1. A continuacion se edits el fichero SAMPLES.loop.default.txt en el directorio autocode, ver Figura 5.24.

La ecuación [3] del bloque ha sufrido una Manipulación algebraica, transformándose en otra equivalente, donde se ha despejado $u$ . Elazo de este exemple es lineal.

Para resolver esteazo plantea unystema matricial que resuelve numéricamente en cada paso de integrazione. El systema para esteejemplo sera el de la Figura 5.25.

46 Note 3: In equations 'E' means explicit, 'I' implicit, 'L' linear, 'F' function
47 SORTED EQUATIONS:
48 ###eqts
49 [1] $x^{\prime} = 8$ * cos(2. * PI * TIME) {E@X'@}
50
51
52
53
54
55
56
57
58
59
60
61
62
63
64
65
66
67
68

Figura 5.24

Causalidad asignada por EcosimPro.

$$
\left( \begin{array}{c c} 1 & 1 \\ 1 & - 3, 5 \end{array} \right) \cdot \left( \begin{array}{c} u \\ v \end{array} \right) = \left( \begin{array}{c} T I M E - x \\ 3 \end{array} \right) \quad [ 2 ]
$$

# 5.3.2 Lazos no lineales

Figura 5.25

Matriz del systema lineal.

Los lazos no lineales son más costosos en tiempo de計算O que los lineales. Además neces-itan procedimientos más complejos. Esto se va a ilustrar mediante un exemple.

Sea el asigniente sistemas no lineal:

$$
x ^ {\prime} + 8 x = 7 \quad [ 1 ]
$$

$$
3 e ^ {y} + 7 z = x \quad [ 2 ] \tag {5.30}
$$

$$
4 y + 8 e ^ {- z} = 1 \quad [ 3 ]
$$

Se va a estudioar la informacion generada por EcosimPro, para elo se create en la libreria SAMPLES el:fichero loopnl, tal y como se muestra en el listado:

COMPONENT loopnl
DECLS
	REAL x
	Real y
	Real z
	CONTINUOUS ${\mathrm{x}}^{\prime } + 8 * \mathrm{x} = 7$ 3 * exp (y) + 7 * z = x
	4 * y + 8 * exp (-z) = 1
END COMPONENT

Figura 5.26

Cólico para loopnl.

Una vez creada la partación, como createy compiling el experimento, si se observa en el directorio autocode el:fichero SAMPLES.loopnl.default.txt, Figura 5.27, se comprueba que:

Las ecuaciones [2] y [3] forman elazo no lineal.   
- En la ecuación [2] EcosimPro ha despejado la variable y por medio de Manipulaciones algebraicas.

- La ecuación [3] la ha transformado en una ecuación de residuo, es decir, en una expresión de la forma: $f$ (variables) = 0.

![](images/5596b34106c67c572712ec9c649f1532ec91ceddb26c18ec7ab554d6e8fc2537.jpg)

Có como calcula EcosimPro los values de las variables y $y$ y $z$ ?: Primero create una configuración, que por comodidad se va a llamar $f$ , que recibe como entrada $z$ (a esta variable $z$ se le llama variable de tearing o variable algebraica) y que da como calidad el valor del residuo de la ecuación [3]. A continuación, por medio del método de Newton, Halla el valor de $z$ que anula a $f$ . En pseudocódigo está:

# Figura 5.28

Pseudocórgido del método de tearing.

```txt
FUNCTION f(z)  
    y = log((x - 7 * z) / 3)  
    residue = 4 * y + 8 * exp(-z) -1  
    RETURN residue  
END FUNCTION  
FUNTION Solve  
    z = initial value  
    WHILE solution not found DO  
        calculate a new z using Newton method applied to f  
    END WHILE  
END FUNCTION 
```

¿Qué ventajas aporta las variables algebraicas o de tearing frete al método de Newton clásico? Al escoger una variable de tearing se ha logrado reducir un sistemas no lineal en el que para resolver lo habría que aplicar el método de Newton a una función de $R^2$ en $R^2$ a una funciona de $R$ en $R$ .

# 5.3.3 SeLECTION DE Variables de tearing o algebraicas

En elARRYe ejempo, EcosimPro va a seleccionar una sola variable de tearing y dos ecuaciones de residuos.

```vba
COMPONENT loopn12  
DECLS  
REAL u  
REAL x  
REAL y  
REAL z  
CONTINUOUS  
u' + u = 6  
2 * x + 2 * y + cos(x + y) = TIME  
z + exp(y + z) = u  
x + exp(x + z) = 1  
END COMPONENT 
```

Figura 5.29

Códigos para loopn12.

Las ecuaciones [2], [3] y [4] forman unazo algebraico no lineal. EcosimPro escoge como variables de tearing a $x$ e $y$ como ecuaciones de residuos la [2] y la [3] tal como se muestra en las lines 60 a 62 en la Figura 5.30. La ecuacion [4] la utilizes para calcular el valor de $z$ .

```txt
46 Note 3: In equations 'E' means explicit, 'I' implicit, 'L' linear, 'F' function  
47 SORTED EQUATIONS:  
48 ##eqts  
49 [1] u' = 6. - u {E@u'@}  
50  
51  
52  
53 BOX 1 IS NONLINEAR  
54  
55 ALGEBRAICS:  
56 x  
57 y  
58  
59 Equations:  
60 [2] 0 = 2. * x + 2. * y + cos(x + y) - (TIME) {I@x@1}  
61 [4] z = log(1. - x) - x {E@z@1}  
62 [3] 0 = z + exp(y + z) - (u) {I@y@1}  
63  
64  
65 END OF BOX 1  
66  
67 ###endEqts 
```

Figura 5.30

Ecuaciones para loopnl2.

Si seiene un sistema en el que, por unarzon matematica,sea conveniente seleccionarunasvariablesde tearing y no las de la particn por defecto,hyalghuna forma de poderocrir a EcosimPro cuales poder ser las variables de tearing?Afortunadamente,EcosimPro proportionscna un asistente que permite elegir que variables se poder escoger para realizarel tearing.

Seguidamente se está cuando es el proceso que se vigue para poder selectionar other variables de tearing. Partiendo del exemple loopn12 se selección unanea partación en el menú contextual, tal como se ve en la Figura 5.31. Cuando se ha的选择ado dicha.option, se muestra un asistente que pide que se selectionen las variables de tearing. Se muestra en la Figura 5.32.

En este asistente, el campo Boxes indica el número de lasos del sistema, en box se selección que lozano se quiere Cambiar (en este exemple como solo hay unazo, no permite selectionar除外). En Categories se pueda escoger o bien Suggested, para que muestre las variables sugeridas por EcosimPro, o bien Box Vars para que muestre todas las variables delazo y escoger entre ellas. En este exemple se selecciona Box Vars. Para que las variables de tearing scan $x$ y $z$ , se pincha sobre ellas y a continuacion se pulsa el boton Select, ver Figura 5.33.

Figura 5.31

Selección de una nova partación.

Figura 5.32   
![](images/5416245761af1b05842c120726638baab996f2ca46a8a44b0197e6b0d4809fa7.jpg)  
Asistente selección variables de tearing.

Figura 5.33   
![](images/b0064540de121d7b81aeef71cd55bfbc8b48704488dad6f36dec76657b1a2985.jpg)  
Selección de $x$ y $z$ como variables de tearing.

![](images/72b205a3873f54dd3332ab709fe6785748ab410a158771e7ceb60e5c54a61232.jpg)

Una vez seleccionadas, pulsando el botón Next se avanza a lasuma pantalla del asistente. En esta se ve un resumen de la información del sistema. Aquí se writes el nombre de lareshaerta: MyPartition, como se muestra en la Figura 5.34. Pulsando el botón Finish se cierra el asistente y se create lareshaerta partión.

Para saber el aspecto final que tienen las ecuaciones, con el botón derecho del ratón sobre MyPartition se selección el item View Mathematical Model, en este momento se muestra una páginacan la información del modelo. Desplazando hacía abajo hastaURTAR a Box1,se comprueba que las variables de tearing o algebraicas son $x$ y $z$ .La ecuacion [4] y la [2] son de residuo.La ecuacion [3] se utilizes para calcular $\gamma$ ,ver Figura 5.35.

![](images/ce3c3c5b65ef3f58f6fb117786fb6ba707a7cad50ad6160a2915a956dcc0f60c.jpg)  
Figura 5.34

Ultima pantalla del asistente devariables de tearing.

BOX 1 IS NONLINEAR

![](images/5864c811cf3d74b8117aedf5f8edf0df8c5a69fa0b5e7c12769cf05626368894.jpg)  
Figura 5.35

Ecuaciones del Box 1.

# Equations:

[4] $0 = x + \exp (x + z) - [1]\{1@x@21}$ [3] $y = \log (u - z) - z$ {E@y@1}  
[2] $0 = 2.^{*}x + 2.^{*}y + \cos (x + y) - (TIME)\{1@z@21}$

END OF BOXX1

![](images/4d50316201a891afa73a9477421832aa27bca0e35e5ae8350d7e70a6020d2888.jpg)

# Sistemas singulares

No tiempo es possible Obtener las matrices triangularares inferiores por bloques, como se ha sido en apartados anteriores. Existen sistemas en los que esnecessary transformarlos antes de poder Obtener dicha matriz. En these cases seiene que derivar una parte para poder scribirlos en forma BLT. Paraarlo EcosimPro usa el Algoritmo de Pantelides (Ref. [Panta 1998]).

# 5.4.1 Índice de un système

Un concepto importante a la hora de estudio sistemas singulares es su indice. Se va que, en general, todo sistema singulariene caracterizzato por un indice mayor que 1.

Dado un sistema modelado mediante un Conjunto de ecuaciones diferenciales algebraicas (denominado en la literatura como DAE) $f(x', x, y, t) = 0$ , donde $x$ representa un vector de variables de estado, $x'$ sus derivadas, $y$ las variables algebraicas y $t$ el tiempo. Se define el indice del sistemas como el número de veces que hay que darvar todo o parte de $f$ hasta convertirlo en un sistema de ecuaciones diferenciales (EDO) (ver [Petzold 1996]).

Si el sistema yaiene modelado como una EDO, no hace falta derivaraculars, por tanto su indices es cero. Algunos de los sistemas DAE que se pueda encontrar van a tener indices 1. Por exemple, el DAE:

$$
x ^ {\prime} = \cos (2 \cdot \pi \cdot T I M E) \tag {5.31}
$$

$$
\gamma = x + p
$$

donde $x$ es un estado, $x'$ su derivada, $y$ una variable explicita y $p$ un parámetro. Para calcular su indices, las variables que deben aparecer en el sistema de ecuaciones diferenciales son las derivadas de los estados y de las variables explicitas. Para este caso, solo se Tiene que darvar lasegunda ecuación,y sustituir $x'$ por $\cos (2\cdot \pi \cdot TIME)$

$$
x ^ {\prime} = \cos (2 \cdot \pi \cdot T I M E) \tag {5.32}
$$

$$
y ^ {\prime} = \cos (2 \cdot \pi \cdot T I M E) \tag {5.32}
$$

Por tanto this DAEiene indices 1.

Hay que不符ar que un DAE, que tengas tantas variables desconocidas (derivadas de estados jusqu con variables algebraicas) como ecuaciones, que logre书写se directamente como BLT, sempre tiene indice 1.

# 5.4.2 Algorithm de Pantelides

Supongase una masa sobre la que actúa una fuerza, de talerable que sea conocida la expresión de su velocidad, las ecuaciones serian:

$$
F = m \cdot a \tag {1}
$$

$$
v ^ {\prime} = a \tag {2}
$$

$$
x ^ {\prime} = v \tag {3}
$$

$$
\nu = 5 \cdot \sin (2 \cdot P I \cdot T I M E) [ 4 ] \tag {5.33}
$$

Según la clasificacion de la sección 5.1.1, entre las variables se pueda distinguir:

- Constantes: $PI$   
- Datos: $m$   
- Explicitas: $F, a$

- Estados: $x, v$   
Derivadas: $x^{\prime},\nu^{\prime}$   
- Independiente: TIME

Su matriz de incidencias originales:

$$
\left( \begin{array}{c c c c} F & a & v ^ {\prime} & x ^ {\prime} \\ 1 & 1 & 0 & 0 \\ 0 & 1 & 1 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \end{array} \right) \left[ \begin{array}{l} 1 \end{array} \right] \tag {5.34}
$$

Se observa que la ecuación [4] no tiene asignada;ninguna variable para calcular. Sólo forman parte de la ecuación variables de estado. Siempre que un sistemaonga ecuaciones de este tipo es singular. Su matriz de incidencia ordinada es:

$$
\left( \begin{array}{c c c c} x ^ {\prime} & v ^ {\prime} & a & F \\ 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 0 \\ 0 & 1 & 1 & 0 \\ 0 & 0 & 1 & 1 \end{array} \right) \left[ \begin{array}{l} 4 ] \\ 3 ] \\ 2 ] \\ 1 ] \end{array} \right. \tag {5.35}
$$

La ecuación número [4] ha;quedado en primer lugar. La matriz que se forma no es BLT, por tanto el sistemas tal y como está no se pueda resolver. Al analizar la causa, se ve que el problema está en considerar que $\nu^{\prime}$ es una variable queiene que resolverse por integrazione y que por tanto, $\nu$ sera conocida al final de cada paso del algoitmo de integrazione. Sin embargo, hay una expresión que calcula $\nu$ : la ecuacion [4].

La solución a este problema la aportó Constatinos Pantelides mediante el algoitmo queriba su nombre, que constiene en:

Derivar las ecuaciones singulares.   
- Relajar una variable de estado por cada ecuación singular. Por relajar se entiene que pase la variable de estado a explicita.   
- La derivada de la variable relajada para ser variable explicita y por tanto ya no se integra.   
- El sistema final está formado por las ecuaciones iniciales y por las derivadas de las ecuaciones singulares.

Aplicando el Algoritmo de Pantelides al exemple, hay que derivar [4]:

$$
v ^ {\prime} = 1 0 \cdot P I \cdot \cos (2 \cdot P I \cdot T I M E) [ 5 ] \tag {5.36}
$$

Para decide si es necessario seguir derivando, se construye un nuevo sistemas en el que la ecuacion [4] se ha sustituido por su derivada. Si este nuevo sistemas se puedaberger en forma BLT,對於 no es必需o volver a aplicar Pantelides.

$$
F = m \cdot a \tag {1}
$$

$$
v ^ {\prime} = a \tag {2}
$$

$$
x ^ {\prime} = v \tag {5.37}
$$

$$
x = 5 \cdot \sin (2 \cdot P I \cdot T I M E) \tag {4}
$$

$$
v ^ {\prime} = 1 0 \cdot \mathrm {P I} \cdot \cos (2 \cdot P I \cdot T I M E) \quad [ 5 ]
$$

La clasificacion de las variables para este nuevo sistemas:

- Constantes: $PI$   
- Datos: $m$   
- Explicitas: $a, F$   
- Estados: $x, \nu$   
Derivadas: $x^{\prime},v^{\prime}$

Sus matrices de incidencia son:

$$
\text {O r i g i n a l} = \left( \begin{array}{c c c c} a & F & x ^ {\prime} & v ^ {\prime} \\ 1 & 1 & 0 & 0 \\ 1 & 0 & 0 & 1 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{array} \right) \left[ \begin{array}{l} 1 ] \\ 2 ] \\ 3 ] \\ 5 ] \end{array} \right. \tag {5.38}
$$

$$
\mathrm {O r d e n a d a} = \left( \begin{array}{c c c c} v ^ {\prime} & a & F & x ^ {\prime} \\ 1 & 0 & 0 & 0 \\ 1 & 1 & 0 & 0 \\ 0 & 1 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{array} \right) [ 5 ] \tag {5.39}
$$

Ya que la matriz ordinada es BLT, el algo itmo de Pantelides finaliza. Elistema a resolver está formado por las quatre ecuaciones iniciales junto con la ecuacion [5]. Además, hay que relajar una variable de la ecuación [4], como la una possible es $\nu$ , el sistemaonga:

$$
F = m \cdot a \tag {1}
$$

$$
v ^ {\prime} = a \tag {2}
$$

$$
x ^ {\prime} = v \tag {5.40}
$$

$$
\nu = 5 \cdot \sin (2 \cdot P I \cdot T I M E) \tag {4}
$$

$$
v ^ {\prime} = 1 0 \cdot P I \cdot \cos (2 \cdot P I \cdot T I M E) \tag {5}
$$

Las variables, finalmente, quedan clasificadas como:

- Constantes: $PI$   
- Datos: $m$   
- Expécitas: $F, a, \nu, \nu'$   
- Estados: $x$   
Derivadas: $x^{\prime}$

Su matriz de incidencia originales:

$$
\text {O r i g i n a l} = \left( \begin{array}{c c c c c} F & a & v & v ^ {\prime} & x ^ {\prime} \\ 1 & 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 1 & 0 \\ 0 & 0 & 1 & 0 & 1 \\ 0 & 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 0 \end{array} \right) \tag {5.41}
$$

y la ordinada:

$$
\text {O r d e n a d a} = \left( \begin{array}{c c c c c} v ^ {\prime} & a & F & v & x ^ {\prime} \\ 1 & 0 & 0 & 0 & 0 \\ 1 & 1 & 0 & 1 & 0 \\ 0 & 1 & 1 & 0 & 0 \\ 0 & 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 & 1 \end{array} \right) [ 5 ] \tag {5.42}
$$

Observese que el DAE inicial de este apartado ha tenido que ser derivado una vez para poder ser escrito en forma BLT. Por la confirmacion del apartado 5.4.1, se sabe que todo DAE escrito en forma BLT tiene indice uno, por tanto el sistema de inizio tiene indice 2. Todo sistemas de indice mayor que uno se dice que es de alto indice. En general, todos los sistemas singulares son de alto indice.

# 5.4.3 Sistemas de alto indices

Al exemple de la sección anterior se le va a hacer una modificacion, en vez de poderar la expresion para $\nu$ ,se conoce la de $x$ .Las ecuaciones para este modelo son:

$$
F = m \cdot a \tag {1}
$$

$$
v ^ {\prime} = a \tag {2}
$$

$$
x ^ {\prime} = v \tag {5.43}
$$

$$
x = 5 \cdot \sin (2 \cdot P I \cdot T I M E) \tag {4}
$$

Las matrices de incidencia son:

$$
\text {O r i g i n a l} = \left( \begin{array}{c c c c} F & a & v ^ {\prime} & x ^ {\prime} \\ 1 & 1 & 0 & 0 \\ 0 & 1 & 1 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \end{array} \right) \left[ \begin{array}{l} 1 \\ [ 2 ] \\ [ 3 ] \\ [ 4 ] \end{array} \right] \quad \text {O r d e n a d a} = \left( \begin{array}{c c c c} x ^ {\prime} & v ^ {\prime} & a & F \\ 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 0 \\ 0 & 1 & 1 & 0 \\ 0 & 0 & 1 & 1 \end{array} \right) \left[ \begin{array}{l} [ 4 ] \\ [ 3 ] \\ [ 2 ] \\ [ 1 ] \end{array} \right] \tag {5.44}
$$

La situación es análoga a la del ejemplo anterior. Se Tiene que derivar la ecuación [4], obtiénése:

$$
x ^ {\prime} = 1 0 \cdot P I \cdot \cos (2 \cdot P I \cdot T I M E) [ 5 ] \tag {5.45}
$$

El nuevo sistemas está formado por las ecuaciones [1], [2], [3] y [5]. Sus matrices de incidencia original yordenada son:

$$
\text {O r i g i n a l} = \left( \begin{array}{l l l l} F & a & x ^ {\prime} & v ^ {\prime} \\ 1 & 1 & 0 & 0 \\ 0 & 1 & 0 & 1 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 1 & 0 \end{array} \right) \left[ \begin{array}{l} [ 1 ] \\ [ 2 ] \\ [ 3 ] \\ [ 4 ] \end{array} \right] \quad \text {O r d e n a d a} = \left( \begin{array}{l l l l} x ^ {\prime} & v ^ {\prime} & a & F \\ \framebox {1} & 0 & 0 & 0 \\ \framebox {1} & 0 & 0 & 0 \\ 0 & \framebox {1} & 1 & 0 \\ 0 & \framebox {0} & 1 & 1 \end{array} \right) \left[ \begin{array}{l} [ 5 ] \\ [ 3 ] \\ [ 2 ] \\ [ 1 ] \end{array} \right] \tag {5.46}
$$

La matriz de incidencia ordinada tiene dos bloques, el primero es de dimensiones $2 \times 1$ (dos ecuaciones y una sola variable), este tipo de bloques (los que tienen más ecuaciones que variables) son los causantes de la singularidad del sistema. ElSEGundo Bloque tiene de dimensiones $2 \times 3$ .

Como no se ha podido formar una MATRIX BLT seiene que volver a aplicar Pantelides, derivando las ecuaciones de bloque singular, [3] y [5]:

$$
\begin{array}{l} x ^ {\prime \prime} = v ^ {\prime} (6) \\ x ^ {\prime \prime} = - 2 0 \cdot P I ^ {2} \cdot \sin (2 \cdot P I \cdot T I M E) [ 7 ] (5.47) \\ \end{array}
$$

El nuevo sistemas estaré formado por las ecuaciones:

$$
\begin{array}{l} F = m \cdot a (1) \\ v ^ {\prime} = a (2) \\ x ^ {\prime \prime} = v ^ {\prime} (5.48) \\ x ^ {\prime \prime} = - 2 0 \cdot P I ^ {2} \cdot \sin (2 \cdot P I \cdot T I M E) (7) \\ \end{array}
$$

Su matriz de incidencia ordinada (sobre las variables $F, a, \nu' \text{ y } x''$ ) es:

$$
\left( \begin{array}{c c c c} x ^ {\prime \prime} & v ^ {\prime} & a & F \\ 1 & 0 & 0 & 0 \\ 1 & 1 & 0 & 0 \\ 0 & 1 & 1 & 0 \\ 0 & 0 & 1 & 1 \end{array} \right) [ 7 ] \tag {5.49}
$$

Esta matriz es BLT. Como se ha derivado dos veces, el sistema tiene indices tres. El Sistema final está formado por las ecuaciones iniciales junto con las derivadas de las ecuaciones singulares. El número de ecuacionesañadidas es por tanto 3 ([5], [6] y [7]). La eclución [7] anade una nuevo variable $x^{\prime \prime}$ . De las ecuaciones [3] y [4] hay que relajar una variable de estado, las únicas posibles son v y x respectively.

$$
\begin{array}{l} F = m \cdot a (1) \\ v ^ {\prime} = a (2) \\ x ^ {\prime} = \nu (3) \\ x = 5 \cdot \sin (2 \cdot P I \cdot T I M E) (5.50) \\ x ^ {\prime} = 1 0 \cdot P I \cdot \cos (2 \cdot P I \cdot T I M E) (5) \\ x ^ {\prime \prime} = v ^ {\prime} (6) \\ x ^ {\prime \prime} = - 2 0 \cdot P I ^ {2} \cdot \sin (2 \cdot P I \cdot T I M E) (7) \\ \end{array}
$$

Las variables quandan clasificadas como:

- Constantes: $PI$   
- Datos: $m$   
- Explicitas: $F, a, x, x', x'', \nu, \nu'$

Las matrices de incidencia son:

$$
\text {O r i g i n a l} = \left( \begin{array}{c c c c c c c} F & a & x & x ^ {\prime} & x ^ {\prime \prime} & v & v ^ {\prime} \\ 1 & 1 & 0 & 0 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 1 & 0 & 1 & 0 \\ 0 & 0 & 1 & 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 1 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 1 & 0 & 1 \\ 0 & 0 & 0 & 0 & 1 & 0 & 0 \end{array} \right) \tag {5.51}
$$

$$
\text {O r d e n a d a} = \left( \begin{array}{c c c c c c c} x ^ {\prime \prime} & v ^ {\prime} & a & F & x ^ {\prime} & v & x \\ 1 & 0 & 0 & 0 & 0 & 0 & 0 \\ 1 & 1 & 0 & 0 & 0 & 0 & 0 \\ 0 & 1 & 1 & 0 & 0 & 0 & 0 \\ 0 & 0 & 1 & 1 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 & 1 & 0 & 0 \\ 0 & 0 & 0 & 0 & 1 & 1 & 0 \\ 0 & 0 & 0 & 0 & 0 & 0 & 1 \end{array} \right) \tag {5.52}
$$

# 5.4.4 Ejemplo del pendulo en cartesianas

Como ejemplo de problema de alto indice se va a utiliser un clásico en simulación: el pendulo en coordinadas cartesianas. En la Figura 5.36 se representa el sistemas físico: $T$ indica la tensión, $P$ el peso, $L$ la longitud de la性和 m la masa suspendida de esta.

Las ecuaciones para este modelo son:

$$
x ^ {\prime \prime} = \frac {T}{L \cdot m} \cdot x \tag {1}
$$

$$
\gamma^ {\prime \prime} = \frac {T}{L \cdot m} \gamma - g \tag {5.53}
$$

$$
x ^ {2} + \gamma^ {2} = L ^ {2} \tag {3}
$$

Pendulo en cartesianas.

![](images/09fd7795ca6dafc7ba3af0490997377f430546f975f6abec12e7eccfbead022d.jpg)  
Figura 5.36

La clasificacion de las variables queda como sigue:

- Datos: $L, m, g$   
- Explicitas: $T$   
- Estados: $x, x'$ , $\gamma, \gamma'$   
Derivadas: $x^{\prime \prime},y^{\prime \prime}$

Las matrices de incidencia son:

$$
\text {O r i g i n a l} = \left( \begin{array}{l l l} T & x ^ {\prime \prime} & y ^ {\prime \prime} \\ 1 & 1 & 0 \\ 0 & 1 & 1 \\ 0 & 0 & 0 \end{array} \right) [ 1 ] \quad \text {O r d e n a d a} = \left( \begin{array}{l l l} 0 & 0 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 1 \end{array} \right) [ 3 ] \tag {5.54}
$$

Se observa que la ecuación [3] es singular, por tanto se aplicca Pantelides. Una vez derivada y simplificada, la ecuación es:

$$
x \cdot x ^ {\prime} + y \cdot y ^ {\prime} = 0 [ 4 ] \tag {5.55}
$$

El nuevo sistemas se forma sustituyendo la ecuación [3] por la [4]. Sus matrices de incidencia respecto de la variables $T, x'' \in y''$ son:

$$
\text {O r i g i n a l} = \left( \begin{array}{l l l} T & x ^ {\prime \prime} & y ^ {\prime \prime} \\ 1 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 0 & 0 \end{array} \right) [ 1 ] \quad \text {O r d e n a d a} = \left( \begin{array}{l l l} 0 & 0 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 1 \end{array} \right) [ 4 ] \tag {5.56}
$$

De nuevo el sistema es singular y la ecuación que aporta la singularidades [4]. Hay que aplicar Pantelides a la ecuación [4]. Se obtiene:

$$
(x ^ {\prime}) ^ {2} + x \cdot x ^ {\prime \prime} + (y ^ {\prime}) ^ {2} + y \cdot y ^ {\prime \prime} = 0 \quad [ 5 ] \tag {5.57}
$$

El sugiuente sistemas se obtiene del anterior, reemplazando la ecuacion [4] por la [5]. Sus matrices de incidencia son:

$$
\text {O r i g i n a l} = \left( \begin{array}{c c c} T & x ^ {\prime \prime} & y ^ {\prime \prime} \\ 1 & 1 & 0 \\ 1 & 0 & 1 \\ 0 & 0 & 0 \end{array} \right) [ 1 ] \quad \text {O r d e n a d a} = \left( \begin{array}{c c c} y ^ {\prime \prime} & x ^ {\prime \prime} & T \\ 0 & 0 & 0 \\ 1 & 0 & 1 \\ 0 & 1 & 1 \end{array} \right) [ 4 ] \tag {5.58}
$$

La matriz ordinada de este sistemas está ya en forma BLT. Por tanto, el sistemas final estaré formado por las ecuaciones de [1] a [5].

$$
x ^ {\prime \prime} = \frac {T}{L \cdot m} \cdot x \tag {1}
$$

$$
y ^ {\prime \prime} = \frac {T}{L \cdot m} y - g \tag {5.59}
$$

$$
x ^ {2} + y ^ {2} = L ^ {2} \tag {3}
$$

$$
x \cdot x ^ {\prime} + y \cdot y ^ {\prime} = 0 \tag {4}
$$

$$
(x ^ {\prime}) ^ {2} + x \cdot x ^ {\prime \prime} + (y ^ {\prime}) ^ {2} + y \cdot y ^ {\prime \prime} = 0 \quad [ 5 ]
$$

Se tienen que relajar dos variables de estado de las ecuaciones singulares [3] y [4]. Reflexionando sobre las conditiones iniciales que se le van a proportionsar al sistema, parece conveniently elegir la variable para estado $\gamma$ , porque con ella se indica donde se inicia el pendulo. Internacional es importante indicar la velocidad inicial del pendulo que normalmente es 0, por tanto se escoge $x'$ como la other variable de estado. Las variables a relajar son $x \in \gamma'$ . La clasificacion de las variables queda:

- Datos: $m, L, g$   
- Explicitas: $T, x, y'$   
- Estados: ${x}^{\prime },y$   
Derivadas: $x^{\prime \prime},y^{\prime \prime}$

Las matrices de incidencia original yordenada de este sistemason respectivamente:

$$
\left( \begin{array}{c c c c c} T & x & x ^ {\prime \prime} & y ^ {\prime} & y ^ {\prime \prime} \\ 1 & 1 & 1 & 0 & 0 \\ 1 & 0 & 0 & 1 & 1 \\ 0 & 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 1 & 0 \\ 0 & 0 & 1 & 1 & 1 \end{array} \right) \left[ \begin{array}{l} [ 1 ] \\ [ 2 ] \\ [ 3 ] \\ [ 4 ] \\ [ 5 ] \end{array} \right] \quad \left( \begin{array}{c c c c c} \framebox {1} & 0 & 0 & 0 & 0 \\ 1 & \framebox {1} & 0 & 0 & 0 \\ 0 & 1 & \framebox {1} & 0 & 1 \\ 0 & 1 & \framebox {1} & 1 & 0 \\ 1 & 0 & \framebox {0} & 0 & 1 \end{array} \right) \left[ \begin{array}{l} [ 3 ] \\ [ 4 ] \\ [ 2 ] \\ [ 5 ] \\ [ 1 ] \end{array} \right] \tag {5.60}
$$

La matriz ordinada está en forma BLT. Las ecuaciones [2], [5] y [1] forman unazo algebraicoonde se resuelven lasvariables $x^{\prime \prime},y^{\prime \prime},T.$

¿Cóme se indica a EcosimPro cuales son las variables a relajar? Paraarlo, se simula el pendulo. El número es elARRYante:

# Figura 5.37

Cólico de pendulum.

COMPONENT pendulum DATA REAL g $=$ 9.81UNITS $\mathrm{"m / s^2}$ REAL L $=$ 1 UNITS "m" REAL m $=$ 1 UNITS "kg"   
DECLS REAL T UNITS "N" REAL x UNITS "m" REAL y UNITS "m"   
CONTINUOUS $\mathrm{x}^{\prime \prime} = -\mathrm{T}*\mathrm{x} / (\mathrm{m}*\mathrm{L})$ $\mathrm{y}^{\prime \prime} = -\mathrm{T}*\mathrm{y} / (\mathrm{m}*\mathrm{L}) - \mathrm{g}$ $\mathrm{x**2 + y**2 = L**2}$ END COMPONENT

Hay que create una nuevo participation, mediante el menu decontexto seleccionando la optacion New Partition... aparece el cuadro de dialogo de la Figura 5.38:

# Figura 5.38

Asistente selección de variables a relajar.

![](images/551f75082ce14c6873fc079d3e1f7b2321bd3458d8ade0770f104cd08dce6fbc.jpg)

# Figura 5.39

Se han escogido $x$ e $\gamma^\prime$ como variables a relajar.

![](images/7c03f5584150c83ba42204b1d8efa36600dc60890f64f34319ad9eafa8078a05.jpg)

En el panel de la izquierda se seleccionan las variables a relajar y en el de la derecha las variables de estado. Por tanto, en la izquierda deben aparecer $x \in y'$ , y en la derecha $x' \in y$ , ver Figura 5.39.

Selección y nombre asignado a la parteción: MyPartition, se obtiene el resultado做不到 en la Figura 5.40. Pulsando sobre Finish estaria creada la partación.

Figura 5.40   
![](images/cad3f4bdb354af5f1860d65416d49710101c4d519fc6a4193b591cc6d0a63032.jpg)  
Ultima pantalla del asistente.

Seguidamente se creará el experimento 1 con las conditiones iniciales $x = 0,70710678$ , $y = -0,70710678$ y $x' = 0$ . Así se le asignan al pendulo una condición iniciales consistentes,lisho que debe cumplirse que $x^{2} + y^{2} = L2$ ,De esta forma al fjar para $x = 0,70710678$ ,los values de $y$ solo能把 ser dos: $-0,70710678$ y $+0,70710678$ correspondentes a las dos posiciones del pendulo. Se ha escogido la prima optación porque el problema calcula $y^\prime$ a partir de la ecuación $x\cdot x^{\prime} + y\cdot y^{\prime} = 0$ ,despejándola:

$$
y ^ {\prime} = - \frac {x \cdot x ^ {\prime}}{y} \tag {5.61}
$$

Asievita el error de división por cero.

Si se hubiera seleccionado la othera posicion $(y = 0.70710678$ , sobre la linea $y = 0$ ), en- tones, al descender la bola se cruzaria por el valor $y = 0$ provocando una división por cero lo que abortarla la simulacion.

¿Cómo ha resuelto la parteción EcosimPro? En el menu de simulación selecciónando con el botón derecho del ratón "View Mathematical Model", se obtiene el resultado de la Figura 5.41. Se pueda disfr醫ar las variables del modelo. En la columna MATH-TYPE, las variables con DATA.Var son los datos. Las variables EXPLICITIT son explicables y para calcarlas se utilizes una ecuación de la forma "variable = expresión". Las variables con DYNAMIC son las variables de estado. Las derivadas son variables del tipo DERIVATIVE y porultimate las ALGEBRAIC son variables algebraicas implicativas.

Observando las ecuaciones, Figura 5.42, la prima que se resuelve es la ecuacion [1] creada por EcosimPro para introducir una variable interna $x'$ , el valor de $x$ lo resuelve a continuacion por medio de la ecuacion de residuo [5].

# Figura 5.41

Vista de las variables del pendulo.

VARIABLES:   

<table><tr><td>NUM</td><td>NAME</td><td>UNITS</td><td>EQUIV-TO</td><td>TYPE</td><td>MATH-TYPE</td><td>INITIAL</td><td>LRANGE</td><td>RRANGE</td></tr><tr><td>1</td><td>L</td><td></td><td></td><td>REAL</td><td>DATA_var</td><td>1.</td><td></td><td></td></tr><tr><td>2</td><td>T</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>3</td><td>g</td><td></td><td></td><td>REAL</td><td>DATA_var</td><td>9.81</td><td></td><td></td></tr><tr><td>4</td><td>m</td><td></td><td></td><td>REAL</td><td>DATA_var</td><td>1.</td><td></td><td></td></tr><tr><td>5</td><td>x</td><td></td><td></td><td>REAL</td><td>ALGEBRAIC</td><td>0.707106781186548</td><td></td><td></td></tr><tr><td>6</td><td>x&#x27;</td><td></td><td></td><td>REAL</td><td>DYNAMIC</td><td></td><td></td><td></td></tr><tr><td>7</td><td>x&#x27;&#x27;</td><td></td><td></td><td>REAL</td><td>DERIVATIVE</td><td></td><td></td><td></td></tr><tr><td>8</td><td>y</td><td></td><td></td><td>REAL</td><td>DYNAMIC</td><td>-0.707106781186548</td><td></td><td></td></tr><tr><td>9</td><td>y&#x27;</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr><tr><td>10</td><td>y&#x27;&#x27;</td><td></td><td></td><td>REAL</td><td>EXPLICIT</td><td></td><td></td><td></td></tr></table>

# Figura 5.42

Ecuación para calcular $x$

# ###eqts

[1]x' = x{E@x'.@@}

BOX 1 IS NONLINEAR

<table><tr><td>ALGEBRAICS</td><td>UNITS</td><td>DESCRIPTION</td><td>INITIAL</td></tr><tr><td>X</td><td></td><td></td><td>0.707106781186548</td></tr></table>

# Equations:

$$
[ 5 ] 0 = x ^ {* *} 2. + y ^ {* *} 2. - (L ^ {* *} 2.) \{1 @ x @ @ 1 \}
$$

END OF BOX1

Lasuma e cuación que resuelve es [6] donde calcula $y'$ . Se advierte de nuevo que la variable $y$ está dividendo por lo que para registrar un error de división por cero, el pendulo no debe rebasar al eje $x$ . La ecuación [2] también la introduce para registrar la variable interna $y'$ , porultimate aparece el bloque 2,que es lineal,onde calcula las variables $T,x^{\prime \prime}\in y^{\prime \prime}$ (Figura 5.43).

# Figura 5.43

Ecuaciones que resuelven $\gamma^{\prime},T,x^{\prime \prime},\gamma^{\prime \prime}$

$$
\begin{array}{l} [ 6 ] y ^ {\prime} = - \left(2. ^ {*} x ^ {*} x ^ {\prime}\right) / \left(2. ^ {*} y\right) \{E @ y ^ {\prime} @ @ \} \\ [ 2 ] y ^ {\prime} = y ^ {\prime} \{E @ y ^ {\prime}. @ @ \} \\ \end{array}
$$

BOX2IS LINEAR

<table><tr><td>LINEAR VARIABLES</td><td>UNITS</td><td>DESCRIPTION</td></tr><tr><td>I</td><td></td><td></td></tr><tr><td>x&quot;</td><td></td><td>Derivative of variable x&#x27;</td></tr><tr><td>y&quot;</td><td></td><td>Derivative of variable y&#x27;</td></tr></table>

# Equations:

[3]x"=-T\*x/(m\*L){L@T@@2}   
[7]2. $^{\text{串}}x^{\prime \prime}x^{\prime} + 2.$ x"xx"+2.yy' y' +2.yy" =0{L@x''@2}   
[4]y"=-T\*y/(m\*L)·g{L@y''@2}

Este bloque 2 es resuelto matricialmente por el Sistema de lasuma forma:

$$
\left( \begin{array}{c c c} \frac {x}{m L} & 1 & 0 \\ 0 & 2 x & 2 y \\ \frac {\gamma}{m L} & 0 & 1 \end{array} \right) \cdot \left( \begin{array}{c} T \\ x ^ {\prime \prime} \\ \gamma^ {\prime \prime} \end{array} \right) = \left( \begin{array}{c} 0 \\ - 2 x ^ {\prime} - 2 \gamma^ {\prime} \\ - g \end{array} \right) \tag {5.62}
$$

![](images/34fbca17896077cbf3a0df48eac909e8c2c24d275d09f9ae000ee541108f94b7.jpg)  
Figura 5.44

# Tratamente de eventos

Como se ha visto en el Capitulo 2, una de las fortalezaas de EcosimPro está en su tratamiento de eventos. En ese capitulo se describio la sintaxis de lasdietres sentencias que lo permiten. En este apartado se va a describir como EcosimPro tratata internamente los eventos.

Paraarlo, supóngase elsiguienteejemplo:"una pelota querebota entre doslaminas.Cada vez que la pelota choca con una lamina se produce un evento, en el qual se Tiene que cambiar la direccion de la velocidad".El dato se muestra a continuacion:

```sql
COMPONENT rebound  
DATA  
-- Walls Limits  
REAL x0=0 UNITS "m"  
REAL x1=5 UNITS "m"  
DECLS  
-- Position and speed  
REAL x UNITS "m"  
REAL v UNITS "m/s"  
DISCRETE  
--When the ball collides with any wall  
--change speed (rebound)  
WHEN (x<x0 OR x>x1) THEN  
V=-v  
END WHEN  
CONTINUOUS  
--Equation  
x'=v  
END COMPONENT 
```

Componente rebound.

Las constantes $x0$ y $x1$ marcan los limites del rebote a la izquierda y a la derecha, Respectivamente. En la sección Discrete se han definido las dos conditiones de rebote: queCHOque con $x0$ o que lo haga con $x1$ .Cuando se produce el choque,la ecuacion $\nu = -\nu$ hace que la velocidad cambie de sentido. Al simular un experimento hay que asegurarde que el valor de $x$ inicial eseste entre las dos laminas, tal como se muestra en el suiviente.)   
cdo:

# Figura 5.45

Experimentode rebound.

```txt
EXPERIMENT expl ON rebound.default  
DECLS  
INIT  
    v = 2.5  
    x = 1  
BOUNDS  
BODY  
    REPORT_TABLE("reportAll", "*")  
    TIME = 0  
    TSTOP = 15  
    CINT = 0.1  
    INTEG()  
END EXPERIMENT 
```

Una vez realizada la simulación, el gráfico que se obtiene se pueda ver en la Figura 5.46.

# Figura 5.46

Simulación del rebate.

![](images/a2724a696a2270ead5551a45f01267aacf2694a93158396e484ae4ac79207921.jpg)

Para analizar la informacion generada por EcosimPro, se selecciona la option View Mathematical Model. En la Figura 5.47, se muestran las variables del modelo, su tipo (TYPE), y el tipo considerado desde el punto de vista de la simulacion (MATH-TYPE).

# Figura 5.47

Descripción de las variables del ejemporebote.

VARIABLES:   

<table><tr><td>NUM</td><td>NAME</td><td>UNITS</td><td>EQUIV-TO</td><td>TYPE</td><td>MATH-TYPE</td><td>INITIAL</td><td>LRANGE</td><td>RRANGE</td></tr><tr><td>1</td><td>v</td><td>m/s</td><td></td><td>REAL</td><td>DISCRETE</td><td></td><td></td><td></td></tr><tr><td>2</td><td>x</td><td>m</td><td></td><td>REAL</td><td>DYNAMIC</td><td></td><td></td><td></td></tr><tr><td>3</td><td>x&#x27;</td><td></td><td></td><td>REAL</td><td>DERIVATIVE</td><td></td><td></td><td></td></tr><tr><td>4</td><td>x0</td><td>m</td><td></td><td>REAL</td><td>DATA_var</td><td>0.</td><td></td><td></td></tr><tr><td>5</td><td>x1</td><td>m</td><td></td><td>REAL</td><td>DATA_var</td><td>5.</td><td></td><td></td></tr></table>

En la Figura 5.48 se pueda ver la informacion que considera EcosimPro sobre eventos.

# Figura 5.48

Información sobre eventos.

# DISCRETE STATEMENTS:

WHEN $[x\times 1]$ THEN $v = -v$ END WHEN

Porultimate, en la Figura 5.49 se muestran las ecuaciones del modelo en la particion por defecto realizada.Solo hay una ecuacion de tipo explicito,la [1],donde calcula la variable $x^{\prime}$

# SORTED EQUATIONS:

###egts

[1]x' = v{E@x'@@}

Terminology for Equations/Variable matrix

X: Variable used in equation

E: Explicit variable

A:Algebraic variable

L: Variable solved linearly

0:Calculated as output of a function orSEQUENTIAL block

NOTE: Some internal equations are not presented (typically with variables ended in "..."

# Figura 5.49

Ecuaciones del modelo.

El algo rimo que sigue EcosimPro para la simulacion con eventos se encuentra en la Figura 5.50.

![](images/d8f06fa97abd29e232cb0618d934389d60dc94f15f0b8e9bbdcb0edc14ea2b90.jpg)

# Figura 5.50

Algorito tramento de eventos.

¿Cóme se detecta que se ha producido un evento? Volviendo al exemple de estaSECTION, EcosimPro asociía a cada condición una variable de control, que llama $ev$ , de este modo, para $x < x0$ , create la ecuación $ev = x - x0$ . Mientras la pelota está entre las dos láminas, $ev$ es positivo. Cuando la pelota atraviese la lámina de la posición $x0$ , $ev$ sera negativo y por tanto, EcosimPro detectará que se ha producido un evento mirando el signo de $ev$ , si este cambia de + a - se ha producido un evento.

Una vez lanzado el evento, elSEGUIENTE pas es determinar el momento exacto en el cui se produce el cruce por la lamina de x0, paraarlo utilize un algoitmo de buesque da raices hasta encontrar la raiz (el valor de TIME) con una precision determinada.

![](images/5161bfdcaae42a2f18e11096cca45f1c991a9e3763ff660239f354a084429899.jpg)

# Métodos numéricos

Habitualmente los sistemas de simulación presentan sistemas de ecuaciones que tienen que ser resuettos en poco tiempo. Otras vezes, no es possible tener la solución exacta. La aplicación de métodos numéricos subsana这些东西 dos problemas.

# 5.6.1 Resolución de sistemas lineales: método LU

Para resolver un sistema de la forma $Ax = b$ , donde $A$ es una matriz cuadrada de dimension $N \times N$ , $x$ y $b$ son matrices columna de dimension $N \times 1$ , EcosimProsuma el método de factorización $LU$ . Este método consiste en书写ir la matriz $A$ como producto de dos matrices $L$ y $U$ , donde $L$ es diagonal inferior con toda la diagonalLLLena deodos y $U$ es diagonal superior. Una vez hecha esta descomposión, el sistema de partida se resuye de la",[siguiente] forma:

$$
\begin{array}{l} L \gamma = b [ 1 ] \\ U x = y \quad [ 2 ] \tag {5.63} \\ \end{array}
$$

Todo este se va a ver mediante un exemple. Sea el suiviente sistemas:

$$
\left( \begin{array}{r r r} 1 & 1 & 2 \\ 2 & - 1 & 2 \\ - 1 & - 2 & 4 \end{array} \right) \left( \begin{array}{l} x _ {1} \\ x _ {2} \\ x _ {3} \end{array} \right) = \left( \begin{array}{l} 4 \\ 1 \\ - 3 \end{array} \right) \tag {5.64}
$$

Primero se calcula la factorizacion $LU$ de la matriz $3 \times 3$ , paraarlo se aplica el método de eliminacion de Gauss: se escoge como pivote $a_{11}$ , para hacer ceros por debajo de el en la prima columna. Multiplicando la prima fila por $c_{21} = 2$ y restándosela a la segunda, se hace cero el elemento $a_{21}$ . Repitiendo el proceso para $a_{31}$ se Tiene que $c_{22} = -1$ . La matriz queda de la?sigaante forma:

$$
A ^ {\prime} = \left( \begin{array}{c c c} 1 & 1 & 2 \\ 0 & - 3 & - 2 \\ 0 & - 1 & 6 \end{array} \right) \tag {5.65}
$$

Para hacer cero $a_{32}$ , se escoge como pivote $a_{22} \mathrm{y} c_{32} = 1/3$ . Por tanto la matriz $A$ quedaría:

$$
A ^ {\prime \prime} = \left( \begin{array}{c c c} 1 & 1 & 2 \\ 0 & - 3 & - 2 \\ 0 & 0 & \frac {2 0}{3} \end{array} \right) \tag {5.66}
$$

Una vez llegado a este punto, el calculo de $L$ y $U$ es sencillo:

$$
L = \left( \begin{array}{c c c} 1 & 0 & 0 \\ c _ {2 1} & 1 & 0 \\ c _ {3 1} & c _ {3 2} & 1 \end{array} \right) \quad \mathrm {y} \quad U = A ^ {\prime \prime} \tag {5.67}
$$

Para resolver el problema de partida se plantean todos dos:

$$
\left( \begin{array}{c c c} 1 & 0 & 0 \\ 2 & 1 & 0 \\ - 1 & \frac {1}{3} & 1 \end{array} \right) \cdot \left( \begin{array}{l} y _ {1} \\ y _ {2} \\ y _ {3} \end{array} \right) = \left( \begin{array}{c} 4 \\ 1 \\ - 3 \end{array} \right) \tag {5.68}
$$

$$
\left( \begin{array}{r r r} 1 & 1 & 2 \\ 0 & - 3 & - 2 \\ 0 & 0 & \frac {2 0}{3} \end{array} \right) \cdot \left( \begin{array}{l} x _ {1} \\ x _ {2} \\ x _ {3} \end{array} \right) = \left( \begin{array}{l} \gamma_ {1} \\ \gamma_ {2} \\ \gamma_ {3} \end{array} \right) \tag {5.68}
$$

Del primeristema se obtiene $\gamma_{1} = 4, \gamma_{2} = -7$ e $\gamma_{3} = 10 / 3$ . Sustituyendo los values de $\gamma$ en el segundo Sistema salen los valeurs para $x: x_{1} = 1, x_{2} = 2, x_{3} = 1 / 2$ .

El programasumaiente contiene el número para simularlo en EcosimPro:

```txt
COMPONENT lu DATA -- matrix coefficients REAL a[3,3]={{1,1,2},{2,-1,2},{-1,-2,4}} REAL b[3]={{4,1,-3}} DECLS --variables to be calculated REAL x[3] CONTINUOUS EXPAND (i IN 1,3) b[i]=SUM(j IN 1,3; a[i,j]*x[j]) END COMPONENT 
```

Figura 5.51

Cólico para LU.

La variable $a$ es una matriz $3 \times 3$ donde se almacenan los coeficientes de las incognitas $x$ . La variable $b$ es una MATRIX $3 \times 1$ donde se guardan los关键时刻 independentes de las ecuaciones. La cláusula EXPAND expands la expresión de su derecha para los values desde $i = 1$ hasta $i = 3$ . SUM efectúa lasuma desde $j = 1$ hasta $j = 3$ de la expresión $a[i,j] \cdot x[j]$ . En este caso todoarlo equivale a:

$$
b [ 1 ] = a [ 1, 1 ] \cdot x [ 1 ] + a [ 1, 2 ] \cdot x [ 2 ] + a [ 1, 3 ] \cdot x [ 3 ]
$$

$$
b [ 2 ] = a [ 2, 1 ] \cdot x [ 1 ] + a [ 2, 2 ] \cdot x [ 2 ] + a [ 2, 3 ] \cdot x [ 3 ] \tag {5.69}
$$

$$
b [ 3 ] = a [ 3, 1 ] \cdot x [ 1 ] + a [ 3, 2 ] \cdot x [ 2 ] + a [ 3, 3 ] \cdot x [ 3 ]
$$

Como el sistema no requires de integración, el experimento queda como sigue:

```txt
EXPERIMENT exp1 ON lu.default
DECLS
INIT
BOUNDNS
BODY
REPORT_TABLE("reportAll","*")
TIME = 0
STEADY()
WRITE ("x[1] = %f\n", x[1])
WRITE ("x[2] = %f\n", x[2])
WRITE ("x[3] = %f\n", x[3])
END EXPERIMENT 
```

Figura 5.52

Códio del experimento exp1 de lu.

Con STEADY(), se resuelve el sistema de ecuaciones algebraicas-diferenciales a tiempo 0. WRITE写道 unacedena en la consola con el formatting de printf() en el lenguaje C. En la Figura 5.53 se muestra la salute en la pestaña experiment tras pulsar

“simulate experiment (F5)”.

Salida por consola de la simulación.

![](images/30365780c2090dd819dfe60f740c49df52e1d75732a90c3a02d521d6b0543517.jpg)  
Figura 5.53

# 5.6.2 Resolución de sistemas no lineales: método de Newton

El método de Newton-Raphson es el másempleado a la hora de resolver sistemas de ecuaciones no lineales y es el escogido por EcosimPro. Es un método iterativo que partiendo de un punto anterior calcula elsignificante. Para problemas de una sola variable, el método de Newton-Raphson toma la forma:

$$
x _ {n + 1} = x _ {n} - \frac {f (x _ {n})}{f ^ {\prime} (x _ {n})} \tag {5.70}
$$

Donde: $f$ es una función real de variable real, $f'$ es su derivada, $x_{n}$ es elTERMINO $n$ -simpo de laapproximación y $x_{n+1}$ es elsiguiente. Y la ecuación que resuelve es $f(x) = 0$ .

La interpretación geométrica del método es sencilla: calcula el punto de corte de la recta tangente a la función $f$ en el punto $x_{n}$ con el eje $x$ . Ese punto de corte es $x_{n+1}$ , tal como seuya en la Figura 5.54.

Interpretación geometría método de Newton.

![](images/4f536fd62ab4a2010c4bf5915e00843c99bf75206dc05731bdcf28db6cbdcbfc.jpg)  
Figura 5.54

Como ejemplo se va a resolver la ecuacion $x = \cos (x)$ . Tomando $f(x) = x - \cos (x)$ ,se Tiene $f^{\prime}(x) = 1 + \sin (x)$ . Si el punto inicial es $x_0 = 0$ , empezando a iterar se obtienen los values de la tabla?sigaune con el methodo aplicado a la function $f$ ..

Tabla 5.4 Metu do de Newton aplicado a $f(x)$   

<table><tr><td>n</td><td>xn</td><td>e = |xn+1 - xn|</td><td>f(xn)</td></tr><tr><td>0</td><td>0</td><td></td><td>-1</td></tr><tr><td>1</td><td>1</td><td>1</td><td>0,45969769</td></tr><tr><td>2</td><td>0,750363868</td><td>0,24963613</td><td>0,01892307</td></tr><tr><td>3</td><td>0,739112891</td><td>0,01125098</td><td>4,6456E-05</td></tr><tr><td>4</td><td>0,739085133</td><td>2,7758E-05</td><td>2,8472E-10</td></tr><tr><td>5</td><td>0,739085133</td><td>1,7012E-10</td><td>0</td></tr></table>

Se toma como solucion $x_{5} = 0,73905133$ . Se observa que el método, cuando converge, calcula la solución en muy poco pasos.

Si $f$ es una función de $R^k$ en $R^k$ , para resolver la ecuación vectorial $f(x) = 0$ , seonga el método de Newton para做一些 functions de $k$ variables que adopta la forma:

$$
x _ {n + 1} = x _ {n} - J ^ {- 1} \left(x _ {n}\right) \cdot f \left(x _ {n}\right) \tag {5.71}
$$

donde $J$ es la matriz jacobiana de $f$ . Se recuerda que la matriz jacobiana está formada por las derivadas parciales de $f$ respecto de sus variables. $x_{n}$ y $x_{n+1}$ son vectores de dimension $k$ .

Se aplica el método de Newton para resolver el sistema de ecuaciones no lineales:

$$
x ^ {2} + y ^ {2} = 1 \tag {5.72}
$$

$$
x - 3 y = 0
$$

A partir de las ecuaciones anteriores, se construye la func tion $f\colon \mathbb{R}^2\to \mathbb{R}^2$ ,definida como:

$$
f (x, y) = \left( \begin{array}{c} x ^ {2} + y ^ {2} - 1 \\ x - 3 y \end{array} \right) \tag {5.73}
$$

Su matriz Jacobiana es:

$$
J = \left( \begin{array}{l l} \frac {\partial f _ {1}}{\partial x} & \frac {\partial f _ {1}}{\partial y} \\ \frac {\partial f _ {2}}{\partial x} & \frac {\partial f _ {2}}{\partial y} \end{array} \right) = \left( \begin{array}{l l} 2 x & 2 y \\ 1 & - 3 \end{array} \right) \tag {5.74}
$$

La inversa es:

$$
J ^ {- 1} = \left( \begin{array}{c c} \frac {3}{6 x + 2 y} & \frac {2 y}{6 x + 2 y} \\ \frac {1}{6 x + 2 y} & \frac {- 2 x}{6 x + 2 y} \end{array} \right) \tag {5.75}
$$

El método de Newton aplicado a esta función queda:

$$
\left( \begin{array}{l} x _ {n + 1} \\ \gamma_ {n + 1} \end{array} \right) = \left( \begin{array}{l} x _ {n} \\ \gamma_ {n} \end{array} \right) - \left( \begin{array}{c c} \frac {3}{6 x _ {n} + 2 \gamma_ {n}} & \frac {2 \gamma_ {n}}{6 x _ {n} + 2 \gamma_ {n}} \\ \frac {1}{6 x _ {n} + 2 \gamma_ {n}} & \frac {- 2 x _ {n}}{6 x _ {n} + 2 \gamma_ {n}} \end{array} \right). \left( \begin{array}{l} x _ {n} ^ {2} + \gamma_ {n} ^ {2} - 1 \\ x _ {n} - 3 \gamma_ {n} \end{array} \right) \tag {5.76}
$$

En la tablasuma se Tiene los values de las iteraciones.

Table 5.5 M etodo de Newton aplicado a $f(x,y)$   

<table><tr><td>n</td><td>\( {x}_{n} \)</td><td>\( {\gamma }_{n} \)</td><td>\( e = \left| \left( {{x}_{n + 1},{y}_{n + 1}}\right)  - \right. \) \( \left. {-\left( {x}_{n},{y}_{n}\right) }\right| \)</td><td>\( {f}_{1}\left( {{x}_{n},{y}_{n}}\right) \)</td><td>\( {f}_{2}\left( {{x}_{n},{y}_{n}}\right) \)</td></tr><tr><td>0</td><td>0,5</td><td>0,1</td><td></td><td>-0,74</td><td>0,2</td></tr><tr><td>1</td><td>1,18125</td><td>0,39375</td><td>0,741883161</td><td>0,55039063</td><td>0,55039063</td></tr><tr><td>2</td><td>0,97157738</td><td>0,32385913</td><td>0,221014346</td><td>0,04884734</td><td>0,04884734</td></tr><tr><td>3</td><td>0,94895303</td><td>0,31631768</td><td>0,023848155</td><td>0,00056873</td><td>0,00056873</td></tr><tr><td>4</td><td>0,94868334</td><td>0,31622778</td><td>0,000284286</td><td>8,0819E-08</td><td>8,0819E-08</td></tr><tr><td>5</td><td>0,9486833</td><td>0,31622777</td><td>4,04094E-08</td><td>0,00000000</td><td>0,00000000</td></tr></table>

La solución del sistema es $x_{5} = 0,9486833$ , $y_{5} = 0,31622777$ .

Se suelen utilizar varientes del Metodo de Newton para no tener que calcular $J^{-1}$ . Por exemple, se resuelve: $J(x_{n})(x_{n + 1} - x_{n}) = F(x_{n})$ por medio de una factorizacion LU. Ademas suele ser muy costoso calcular en cada punto el jacobiano, por lo que si se possible se mantiene el valor de este entre iteraciones.

Por exemple, si se toma como $x_0' = x_3$ e $y_0' = y_3$ , y Maintainiendo constante el Jacobiano del exemple, el的结果は：

Table 5.6 Variación del método de Newton aplicado a $f(x,y)$ .   

<table><tr><td>n</td><td>xn</td><td>yn</td><td>e = | (xn+1, yn+1) - (xn, yn) |</td><td>f1(xn, yn)</td><td>f2(xn, yn)</td></tr><tr><td>0</td><td>0,94895303</td><td>0,31631768</td><td></td><td>0,00056873</td><td>-1E-08</td></tr><tr><td>1</td><td>0,94868334</td><td>0,31622778</td><td>0,000284281</td><td>8,4612E-08</td><td>-1,8E-08</td></tr><tr><td>2</td><td>0,9486833</td><td>0,31622778</td><td>3,91443E-08</td><td>6,8546E-09</td><td>-3,24E-08</td></tr></table>

Como conclusión se ve que con menor esfuerzo de calculo se ha llegado a resultados≦mejantes. Obviamente, se tiene que estar de reutilizar el Jacobiano cuando el error empiece a crecer en vez de disminuir.

El talón de Aquiles del método de Newton es que hay que dar el punto de inizio del algo; it mo suficientemente circa de la solución, de lo contrario no se pueda asegurar que el método converja.

El asignantecedecontiene la simulaciondeesteSYSTEMA.

```txt
COMPONENT newton  
DECLS  
-- variables to be calculated  
REAL x  
REAL y  
CONTINUOUS  
x**2+y**2-1=0  
x-3*y=0  
END COMPONENT 
```

Figura 5.55

Cólico de Newton.

Igual que en elApartado anterior, no esnecessarylaintegracion.El@cdoigo parael experimentoes:

```txt
EXPERIMENT expl ON newton.default
DECLS
INIT
-- Initial values for algebraic variables
y = 0.1
x = 0.5
BOUNDS
BODY
REPORT_TABLE("reportAll", "*")
TIME = 0
STEADY()
WRITE ("x= %f\n", x)
WRITE ("y= %f\n", y)
END EXPERIMENT 
```

Figura 5.56

Códio del experimento $exp1$ de Newton.

Los values de las variables $x$ e $y$ se muestran en la pestaña experimente de la ventsa de salute. EcosimPro usa un Sofisticado algoitmo de resolution basado en Newton-Raphson pero mucho más robusto y preparado para problemas con modelos complejos

# 5.7

# Métodos de integrazione en EcosimPro

Los métodos de integración más realizados en EcosimPro son: Runge-Kutta deorden 4 (de forma abreviada RK4) y DASSL. Por defecto el método de integración es DASSL, pero se pueda selectionar cualquier othero por medio de la variable IMETHODO asignándole el nombre del método de integración.

El proposto de un método de integración es elsignificante: dato un problema de valor inicial calcular unaapproximación de la solution en una série de+puntos, de tal forma que lafunciónquedefuicientemente determinada para el estudio que sepretende. Porejemplo, suponiendo la significante ecuacion diferencial ordinaria (EDO):

$$
\begin{array}{c} \gamma^ {\prime} = f (t, \gamma) \\ \gamma \left(t _ {0}\right) = \gamma_ {0} \end{array} \tag {5.77}
$$

Un método de integración numérico devuye una série de tuplas $\{(t_i, y(t_i))\}$ que son una aproximación a la solución real de la EDO en $t = t_i$ . A la diferencia $t_{i+1} - t_i$ se le denomina bajo integrazione y se suele representar como $h_{i+1}$ . Los métodos de integrazione se peuvent clasificar:

- De paso constante, si $h_i$ siempre toma el mesmo valor, en cuyo caso $t_i = i \cdot h + t_0$ .   
- De paso variable, si $h_i$ no es constante.

# 5.7.1 Métodos de Runge-Kutta

El método más clásico para resolver ecuaciones diferenciales ordinarias es Runge-Kutta (abviadamente RK). Este método se usa en una EDO de la forma:

$$
y ^ {\prime} = f (t, y) \tag {5.78}
$$

$$
\gamma (t _ {0}) = \gamma_ {0}
$$

A continuación se van a deducir las formulas de RK de order 2. La idea consiste enapproximar $\gamma (t_{i + 1})$ por unasuma de valeurs de $f$ . Paraarlo se desarrollo por Taylor $\gamma (t_{i + 1})$ en un entorno de $t_i$ :

$$
\gamma \left(t _ {i + 1}\right) = \gamma \left(t _ {i}\right) + \gamma^ {\prime} \left(t _ {i}\right) \cdot h _ {i} + \frac {1}{2} \gamma^ {\prime \prime} \left(t _ {i}\right) h _ {i} ^ {2} + \frac {1}{3 !} \gamma^ {\prime \prime \prime} (e) h _ {i} ^ {3} \tag {5.79}
$$

donde:

$t_{i + 1} = t_i + h$   
- $e$ es un número en el intervalo $\left( {{t}_{i},{t}_{i + 1}}\right)$ .   
- El error local está en $O(h^3)$ . Al integrar el error global sera del order $O(h^2)$ .

Derivando (5.78) respecto de $t$ , se obtiene:

$$
\gamma^ {\prime \prime} = \frac {\partial f}{\partial t} + \frac {\partial f}{\partial y} \cdot \gamma^ {\prime} = \frac {\partial f}{\partial t} + \frac {\partial f}{\partial y} \cdot f \tag {5.80}
$$

Sustituyendo $t$ por $t_i$ en (5.78) y (5.80) y estas expresiones en (5.79), se tiene:

$$
\gamma (t _ {i + 1}) = \gamma (t _ {i}) + f (t _ {i}, \gamma_ {i}) \cdot h _ {i} + \frac {1}{2} \left\{\frac {\partial f}{\partial t} (t _ {i}, \gamma_ {i}) + \frac {\partial f}{\partial \gamma} (t _ {i}, \gamma_ {i}) \cdot f (t _ {i}, \gamma_ {i}) \right\} h _ {i} ^ {2} + \frac {1}{3 !} \gamma^ {\prime \prime \prime} (e) h _ {i} ^ {3} \tag {5.81}
$$

El método consiste en aproximar los factores de $h_i$ y $h_i^2$ por medio de una expresión más fácil de calcular. Paraarlo se considera la expresión:

$$
p \cdot f \left(t _ {i}, \gamma_ {i}\right) + q \cdot f \left(t _ {i} + a, \gamma_ {i} + b\right) \tag {5.82}
$$

Se desarrollo en el punto $(t_i, y_i)$ por Taylor, y se toma solo el factor lineal, obteniéndose:

$$
p \cdot f \left(t _ {i}, \gamma_ {i}\right) + q \cdot f \left(t _ {i} + a, \gamma_ {i} + b\right) = p \cdot f \left(t _ {i}, \gamma_ {i}\right) + \dot {q} \left\{f \left(t _ {i}, \gamma_ {i}\right) + \frac {\partial f}{\partial t} \left(t _ {i}, \gamma_ {i}\right) \cdot a + \frac {\partial f}{\partial \gamma} \left(t _ {i}, \gamma_ {i}\right) \cdot b \right\} \tag {5.83}
$$

Comparando los关键时刻 de (5.81) y (5.83) se deducen las siguientes igualdades:

$$
p + q = h _ {i}
$$

$$
q \cdot a = \frac {h _ {i} ^ {2}}{2} \tag {5.84}
$$

$$
q \cdot b = \frac {h _ {i} ^ {2}}{2} \cdot f (t _ {i}, \gamma_ {i})
$$

En las tablas seguides se recogen los métodos deSEGundoorden segun los values de $p$ y $q$

Tabla 5.7 Fórmulas del punto medio.   

<table><tr><td>Método del punto medio (p=0,q=h)</td></tr><tr><td>a=h/2 b=f(ti, yi)·h/2</td></tr><tr><td>yi+1=yi+h·f(ti+2/h, yi+2/h)f(ti, yi)</td></tr></table>

Tabla 5.8 Fórmulas de método de Euler modificado.   

<table><tr><td>Método de Euler modificado (p=q=h/2)</td></tr><tr><td>a=h b=h·f(ti, yi)</td></tr><tr><td>yi+1= yi+ h/2·f(ti, yi)+ h/2·f(ti+ h, yi+ h·f(ti, yi))</td></tr></table>

Tabla 5.9 Fórmulas del método de Heun.   

<table><tr><td>Método de Heun
(p=h/4,q=3h/4)</td></tr><tr><td>a=2h/3
b=2hf(ti,yi)/3</td></tr><tr><td>yi+1= yi+4·f(ti, yi)+3h/4·f(ti+2h/3, yi+2h/3·f(ti, yi)</td></tr></table>

Se van a comparar these métodos en el suiviente ejemplo:

$$
\gamma^ {\prime} = \gamma + t - 1 \tag {5.85}
$$

$$
\gamma (0) = 0, 5
$$

La solución exacta es $y = -t + 0.5e^{t}$ . Tomando como $h = 0,1$ y calculando los 10 primeros关键时刻, se obtienen los siguientes datos. Asimismo se muestra una medida del error con la solución exacta.

Table 5.10 Comparacion de la solution exacta con la del método del punto medio.   

<table><tr><td>i</td><td>ti</td><td>Exacto</td><td>P. medio</td><td>|Exacto-Medio|</td></tr><tr><td>0</td><td>0</td><td>0,5</td><td>0,5</td><td>0</td></tr><tr><td>1</td><td>0,1</td><td>0,45258546</td><td>0,45</td><td>0,002585459</td></tr><tr><td>2</td><td>0,2</td><td>0,41070138</td><td>0,4055</td><td>0,005201379</td></tr><tr><td>3</td><td>0,3</td><td>0,3749294</td><td>0,367105</td><td>0,007824404</td></tr><tr><td>4</td><td>0,4</td><td>0,34591235</td><td>0,33548655</td><td>0,010425799</td></tr><tr><td>5</td><td>0,5</td><td>0,32436064</td><td>0,311390071</td><td>0,012970565</td></tr><tr><td>6</td><td>0,6</td><td>0,3110594</td><td>0,295642978</td><td>0,015416422</td></tr><tr><td>7</td><td>0,7</td><td>0,30687635</td><td>0,289163706</td><td>0,017712648</td></tr><tr><td>8</td><td>0,8</td><td>0,31277046</td><td>0,292971714</td><td>0,019798751</td></tr><tr><td>9</td><td>0,9</td><td>0,32980156</td><td>0,308198602</td><td>0,021602954</td></tr><tr><td>10</td><td>1</td><td>0,35914091</td><td>0,336100448</td><td>0,023040466</td></tr></table>

Table 5.11 Comparación de la solución exacta con la del método de Euler.   

<table><tr><td>i</td><td>ti</td><td>Exacto</td><td>Euler</td><td>|Exacto-Euler|</td></tr><tr><td>0</td><td>0</td><td>0,5</td><td>0,5</td><td>0</td></tr><tr><td>1</td><td>0,1</td><td>0,45258546</td><td>0,4525</td><td>8,5459E-05</td></tr><tr><td>2</td><td>0,2</td><td>0,41070138</td><td>0,4105125</td><td>0,000188879</td></tr><tr><td>3</td><td>0,3</td><td>0,3749294</td><td>0,374616313</td><td>0,000313091</td></tr><tr><td>4</td><td>0,4</td><td>0,34591235</td><td>0,345451025</td><td>0,000461324</td></tr><tr><td>5</td><td>0,5</td><td>0,32436064</td><td>0,323723383</td><td>0,000637252</td></tr><tr><td>6</td><td>0,6</td><td>0,3110594</td><td>0,310214338</td><td>0,000845062</td></tr><tr><td>7</td><td>0,7</td><td>0,30687635</td><td>0,305786844</td><td>0,00108951</td></tr><tr><td>8</td><td>0,8</td><td>0,31277046</td><td>0,311394462</td><td>0,001376002</td></tr><tr><td>9</td><td>0,9</td><td>0,32980156</td><td>0,328090881</td><td>0,001710675</td></tr><tr><td>10</td><td>1</td><td>0,35914091</td><td>0,357040423</td><td>0,002100491</td></tr></table>

Table 5.12 Comparación de la solución exacta con la del método de Heun.   

<table><tr><td>i</td><td>ti</td><td>Exacto</td><td>Heun</td><td>|Exacto-Heun|</td></tr><tr><td>0</td><td>0</td><td>0,5</td><td>0,5</td><td>0</td></tr><tr><td>1</td><td>0,1</td><td>0,45258546</td><td>0,4525</td><td>8,5459E-05</td></tr><tr><td>2</td><td>0,2</td><td>0,41070138</td><td>0,4105125</td><td>0,000188879</td></tr><tr><td>3</td><td>0,3</td><td>0,3749294</td><td>0,374616313</td><td>0,000313091</td></tr><tr><td>4</td><td>0,4</td><td>0,34591235</td><td>0,345451025</td><td>0,000461324</td></tr><tr><td>5</td><td>0,5</td><td>0,32436064</td><td>0,323723383</td><td>0,000637252</td></tr><tr><td>6</td><td>0,6</td><td>0,3110594</td><td>0,310214338</td><td>0,000845062</td></tr><tr><td>7</td><td>0,7</td><td>0,30687635</td><td>0,305786844</td><td>0,00108951</td></tr><tr><td>8</td><td>0,8</td><td>0,31277046</td><td>0,311394462</td><td>0,001376002</td></tr><tr><td>9</td><td>0,9</td><td>0,32980156</td><td>0,328090881</td><td>0,001710675</td></tr><tr><td>10</td><td>1</td><td>0,35914091</td><td>0,357040423</td><td>0,002100491</td></tr></table>

Se observa que no todos los métodos tienen la misma precision, excepte todos son de依旧是 el numero.

El método que aplica EcosimPro es un RK deorden 4, cuyas formulas son:

$$
k _ {1} = h \cdot f (t _ {i}, \gamma_ {i})
$$

$$
k _ {2} = h \cdot f \left(t _ {i} + \frac {h}{2}, y _ {i} + \frac {1}{2} k _ {1}\right)
$$

$$
k _ {3} = h \cdot f \left(t _ {i} + \frac {h}{2}, y _ {i} + \frac {1}{2} k _ {2}\right) \tag {5.86}
$$

$$
k _ {1} = h \cdot f \left(t _ {i}, \gamma_ {i}\right)
$$

$$
\gamma_ {i + 1} = \gamma_ {i} + \frac {1}{6} \left(k _ {1} + 2 k _ {2} + 2 k _ {3} + k _ {4}\right)
$$

con un error local de orden $O(h^5)$ y un error global de orden $O(h^4)$ .

Se va a resolver el problema de valor inicial anterior por medio de EcosimPro. Se create en la libreria SAMPLES un nuevo modulo fuente llama rk4.el, con número fuente:

```txt
COMPONENT rk4  
DECLS  
REAL y  
CONTINUOUS  
y' = y + TIME - 1  
END COMPONENT 
```

Figura 5.5   
Códio de rk4.

Primero se compila y a continuación se create la parteción por defecto. Después, en la vista de simulación, se construye un experimento con los siguientes datos:

Figura 5.58

Códio del experimento exp1 de rk4.

```sql
EXPERIMENT exp1 ON rk4.default
DECLS
INIT
-- State variables
y = 0.5
BOUNDS
BODY
REPORT_TABLE("reportAll", "*")
IMETHOD=RK4 --select rk4 as integration method
TIME = 0
TSTOP = 15
CINT = 0.1
INTEG()
END EXPERIMENT 
```

A continuación se analiza el contenido de BODY:

REPORT_TABLE("reportAll","*") $\rightarrow$ Crea un:fichero llamado reportAlldonde se,) escribe las variables y su valor. Por medio de \*\*se ha indicado que se quieren los values de todas las variables. Para indicar solo una lista deellas secribe los nombres de las variables seperadas por espacios.   
- IMETHOD $= \mathrm{RK4} \rightarrow$ SeLECTIONA el método de integración RK4.   
- $TIME = 0 \rightarrow$ Inicio del intervalo de integración.   
- $TSTOP = 15 \rightarrow$ Fin del intervalo de integración.   
- $CINT = 0,1 \rightarrow$ Cada cuando valor de TIME se writes en el:fichero reportAll.   
- INTEG() $\rightarrow$ Integrar el sistema.

Si après de similar se observa el fichero reportAll.rpt, sua ruta es USER_LIBS\SAM-PLES\experiments\rk4.default\exp1, se ven los valeurs que ha obtenido EcosimPro en los instantes TIME $= 0.1 \cdot k$ con $k = 0,1,2,\ldots$ Ver Figura 5.59.

Figura 5.59

Resultado de $rk4$ .

```txt
Experiment: expl Library: SAMPLES Component: rk4 Partition: default
User: Administrator Date: 03/03/08 Time: 17:52:39
Library dependency list: SAMPLES V0.0
Programme & Version: EcosimPro V4.4
STATUS TIME y y'
INTEG_BEGIN 0 0.5 -0.5
IS_CINT 0.1 0.4534625 -0.4465375
IS_CINT 0.2 0.412453914 -0.387546086
IS_CINT 0.3 0.377546022 -0.322453978
IS_CINT 0.4 0.34936974 -0.25063026
IS_CINT 0.5 0.328621228 -0.171378772
IS_CINT 0.6 0.31606864 -0.0839313605
IS_CINT 0.7 0.312559571 0.0125595713
IS_CINT 0.8 0.319029274 0.119029274
IS_CINT 0.9 0.336509718 0.236509718
IS_CINT 1 0.366139598 0.366139598 
```

# 5.7.2 Método DASSL

DASSL es un método más moderno orientado a laResolution de sistemas de ecuaciones algebraico-diferencias o DAE (ver [Petzold 1996]). A diferencia de RK; en el que la derivadaeniaque estarede forma explicita, en este método no esnecessary. Elystema peut estar escrito de forma mas general:

$$
f (t, y, y ^ {\prime}) = 0
$$

$$
\gamma (t _ {0}) = \gamma_ {0} \tag {5.87}
$$

$$
\gamma^ {\prime} \left(t _ {0}\right) = \gamma_ {0} ^ {\prime}
$$

DASSL calcula $\gamma_{n + 1}$ a partir de los $k + 1$ terminos anteriores $\gamma_{n},\gamma_{n - 1},\gamma_{n - 2},\dots ,\gamma_{n - k}$ , (con $k$ variando desde 1 hasta 5 de forma dinamica durante la integrazione) procediendo de la。， que llama $w_{n + 1}(t)$ y a continuacion define:

$$
\gamma_ {n + 1} ^ {(0)} = w _ {n + 1} \left(t _ {n + 1}\right)
$$

$$
\gamma_ {n + 1} ^ {\prime (0)} = w _ {n + 1} ^ {\prime} \left(t _ {n + 1}\right) \tag {5.88}
$$

$$
\alpha_ {s} = - \sum_ {j = 1} ^ {k} \frac {1}{j}
$$

Para calcular $\gamma_{n + 1}$ DASSL resuelve la ecuacion implicita seguidente por el methodo de Newton, tomando como punto de arranque: $\gamma_{n + 1}^{(0)}$

$$
F (t _ {n + 1}, \gamma_ {n + 1}, \alpha \cdot \gamma_ {n + 1} + \beta) = 0 \tag {5.89}
$$

donde:

$$
\alpha = - \frac {\alpha_ {s}}{h _ {n + 1}} \tag {5.90}
$$

$$
\beta = \gamma_ {n + 1} ^ {\prime (0)} - \alpha \gamma_ {n + 1} ^ {(0)}
$$

Si se define lasuma的功能：

$$
H (\gamma) = F (t, \gamma , \alpha \gamma + \beta) \tag {5.91}
$$

$G$ es la matriz jacobiana de $H$ , y la iteracion $m + 1$ del método de Newton para (5.89) es:

$$
y ^ {(m + 1)} = y ^ {(m)} - c G ^ {- 1} \cdot F (t, y ^ {(m)}, \alpha y ^ {(m)} + \beta) \tag {5.92}
$$

donde $c$ es una constante que se utilizes para augmentar elorden de convergencia de la sola. Si en cadaayo se va a calcular de nuevo la matriz jacobiana, el valor de $c$ es 1.

Como se calculó en el método de Newton para sistemas de ecuaciones no lineales, no suele ser habitual calcular $G^{-1}$ , sino resolver el sistema con $G$ por medio del método LU. Además se reutiliza $G$ en las siguientes iteraciones sin tener que volver a calcularlo. Por tanto el sistema que resuelve es:

$$
G \left(y ^ {(m + 1)} - y ^ {(m)}\right) = - c F (t, y ^ {(m)}, \alpha y ^ {(m)} + \beta) \tag {5.93}
$$

Si el ejemplo de la seccion de Runge-Kutta se quiere integrar por DASSL, bastardar suprimir la linea IMETHOD ya que este es el método por defecto. Internacional se pueda encontrar imethod $= \mathrm{DASSL}$ , asi el dato para exp1 queda de lasuma forma:

Figura 5.59

Selección de DASSL como método de integrazione.

```sql
EXPERIMENT expl ON rk4.default
DECLS
INIT
-- State variables
y = 0.5
BOUNDNS
BODY
REPORT_TABLE("reportAll", "*")
IMETHOD=PASSL --select DASSL as integration method
TIME = 0
TSTOP = 15
CINT = 0.1
INTEG()
END EXPERIMENT 
```

En la tablasuma se pueda ver el resultado de la simulacion. Los datos han sido obtenidos del fichero reportAll.rpt. Se han comparado con el valor obtenido en la solution exacta.

Table 5.13 Comparacion de la solution exacta con la del methodo de DASSL.   

<table><tr><td>i</td><td>ti</td><td>Exacta</td><td>DASSL</td><td>|Exacta-DASSL|</td></tr><tr><td>0</td><td>0</td><td>0,5</td><td>0.5</td><td>0</td></tr><tr><td>1</td><td>0,1</td><td>0,45258546</td><td>0,45258706</td><td>1,60096E-06</td></tr><tr><td>2</td><td>0,2</td><td>0,41070138</td><td>0,410703315</td><td>1,93592E-06</td></tr><tr><td>3</td><td>0,3</td><td>0,3749294</td><td>0,374932019</td><td>2,61521E-06</td></tr><tr><td>4</td><td>0,4</td><td>0,34591235</td><td>0,345915419</td><td>3,07018E-06</td></tr><tr><td>5</td><td>0,5</td><td>0,32436064</td><td>0,324364417</td><td>3,78165E-06</td></tr><tr><td>6</td><td>0,6</td><td>0,3110594</td><td>0,311063343</td><td>3,9428E-06</td></tr><tr><td>7</td><td>0,7</td><td>0,30687635</td><td>0,306880553</td><td>4,19926E-06</td></tr><tr><td>8</td><td>0,8</td><td>0,31277046</td><td>0,312775019</td><td>4,55475E-06</td></tr><tr><td>9</td><td>0,9</td><td>0,32980156</td><td>0,329806625</td><td>5,06942E-06</td></tr></table>

EcosimPro dispone también de una version de DASSL para trabajo con matrices dispersas. En este caso se selección a DASSL-SPARSE. Su uso está recommendado cuando sea un Jacobiano muy grande y con un percentaje alto de ceros (ver vista matematica). Este método reduce de forma appreciable los tiempos de calculo.

# Conexión con除外 software

Capitulo 6

# 6.1 Introduccion

En este capítulo se dan ejentes de las posibilidades que EcosimPro pone al alcance del usuario para su connexion con lenguajes de programación de propósito general o aplicaciones externas. Esto permite que pueda usarse toda la potencia que proportora la herramienta sin necesidad deemployer el entorno de simulación y que pueda incluirse su funcionalidad en aplicaciones independentes desarrolladas por el usuario.

El capítulo se ha escrito en forma de tutorial, de modo que el usuario pueda seguir con claridad cada uno de los ejemplos indicados.

# 6.2

# Aplicaciones DECK

Un DECK es una aplicacion executable independiente que pueda ser lanzada fuera del entorno de simulacion y que pueda disponible o no de entorno grafico.

Para explicar su uso se Employmente el Modelo construido en el exemple 4.3.2.2 (componente llama Do $Ex2\_ cI$ ), en el que se做不到a la simulacion de un systema en lozano cerrado

con controlador (Figura 4.26), que se desarrollo empleando la librería de control incorpora en EcosimPro. El diagrama de objetivos diseñado para este modelo se presentó en la Figura 4.27 y la configuración de atributos de cada una de las instanciales de componentes introducidas se indicó desde la Tabla 4.1 a la Tabla 4.3. Este ejemplo sera también el que se emplee para estaras demás posibilidades de connexion externa de EcosimPro con otheras aplicaciones y lenguajes.

A continuación, seSEOnallos pasos necessarios para la creación de una aplicación DECK para este modelo. En el manual External Connections, incluido en EcosimPro, se describen con detaille cada uno de这些东西 pasos.

En primer lugar, es NEEDo tener createo un experimento para una particn del componente. En el caso del ejemplo considerado, todos los pasos necessarios paraarlo se describen en el ejemplo 3.3.2.2. Una vez disponible un experimento, se hace click en la entrada de menu Tools $\rightarrow$ Deck Generation $\rightarrow$ New..., tal y como se muestra en la Figura 6.1.

Creación de una nuevo aplicación DECK.

![](images/84c03a1a28e2f5f130a7d3872b4b54a675ee3db479b0504a96aad75ec1e01246.jpg)  
Figura 6.1

Se presenta un cuadro deDSLgo que solicita el componente,particn y experimento para los que se desea create la aplicacion DECK. Para el exemple considerado,se selecciona el experimento exp1 de la particn default del componente Ex2_cl (Figura 6.2).

Selección del experimento.

![](images/d677962cf2202efca3c09676ac170df2fcf721e7ff64edf67d6970d3b309929f.jpg)  
Figura 6.2

A continuación, se lanza un asistente en el que, en primer lugar, se solicita al usuario que specifiesque aquellas variables que vaya a permitir modifier antes de una simulación. En el exemple considerado, se ha optado pordeo libertad para Cambiar las constantes del controlador y las caracteristicas de la entrada y del sistema (Figura 6.3).

Seguidamente, tras hacer click en el botón Next, se pide al usuario que indique las variables que desejar que se muestren durante la execución de la simulación (salidas del experimento). En el caso del exemple en cuestion, con el的对象 to be compared to the response of the system in la zona cerrado con la consigna, se seleccionan las variables ygostadas en la Figura 6.4.

![](images/d77929e4fe6e407be53de78f4582eeff483b95f5fa08941d14ec69b6387eb153.jpg)  
Figura 6.3

Selección de variables que pueda modifierse antes de la simulación.

![](images/a1e47491d537bd7e4e2b81174a8eb094f9a1e1a2512af6419ce0114631f971e8.jpg)  
Figura 6.4

Selección de variables escogidas como等奖 del experimento.

Se pulsa el botón Next y, finalmente, se solicita al usuario información adicional para la 创建 de la aplicación DECK, como si se deseña que dispon o no de entorno grafico, la carpeta en la que se genera la aplicación, el nombre de la misma, la version, datos del modelador, una descripción del experimento en HTML y unawendung de uso. En el ejemplo considerado, en este cuadro deDSLgo se ha configurado una aplicación con entorno grafico y cuando nombre se hacaeado a Ex2_cl_exp1 (Figura 6.5).

![](images/f73a9fc3a1d600ebcc95d0e8d0a78818d183625f1c4f961f0ec9cd031710fa4c.jpg)  
Figura 6.5

Configuración adicional de la aplicación.

Pulsando en Next aparece un cuadro de dialogo con el resumen de la configuracion realizada y, volviendolo a pulsar, aparece el de generation. Parapearla a efecto se pulsa en Generate y, despues deunos instantes, Habra finalizo el proceso (Figura 6.6).

Generación de la aplicación.

![](images/c8fd99a714e1cf104d5975b3b723d6fa2fd6669e5832a343973c6b5c3380ed5f.jpg)  
Figura 6.6

Porultimate, haceroclic enFinishdesapareceelasistenteysevueltealentorno de EcosimPro.

Para laexecution de la aplicacion es precisemooverse por el arbol de directorios a la carpetaonde seHayageneradoelexecutable(el GenerationFolderdelaFigura6.5).Una vez en esta carpeta (usando,porejemplo,elexploradordeWindows)sehace dobleclic en el executable y aparece laventana de la aplicacion, como se muestra en la Figura 6.7.En esta ventana aparece la informacion proportionada por el usuario en la configuracion realizada anteriormente.

Ventana de la aplicacion DECK genera.

![](images/9a6c31872d190e943d72b406a27183deefdf34bf1c8f292b6f20c68969a71ff9.jpg)  
Figura 6.7

Una vez lanzada la aplicacion, se hace click en el menu Load y, si el experimento se ha carrado correctamente, se salta automatistically a la pestana Simulation donte se podran modifier las entradas especialicas, asi como visualizar el tiempo y las calidas consideradas.

Si se descan modifier valeurs de las variables o datos configurados como entradas, habrán de introducirse en la columna Value (a su izquierda, en la columna Model Value, se muestran sus valeurs por defecto). A continuación, para executar la simulación, se hace click en la entrada de menú Play, como se indica en la Figura 6.8.

![](images/c11e3af3f08136dd18ae64c8941b967c67d5ddd10c0f761642c2315e8bd6ddcd.jpg)

# Figura 6.8

Ventana de simulación de la aplicación  
DECK.

Durante la simulación, en el panel Outputs se muestra el valor instantáneo de las variables de salute y en el panel Status se exhibe una tabla con los values de estas variables en cada intervalo de communicatoración (Figura 6.9).

Outputs   

<table><tr><td>Name</td><td>Value</td><td>Units</td><td>Category</td><td>Type</td></tr><tr><td>Input.s_out.signal...</td><td>1</td><td>-</td><td>EXPLICIT</td><td>REAL</td></tr><tr><td>Plant.s_out.signal...</td><td>0.999089916</td><td>-</td><td>DYNAMIC</td><td>REAL</td></tr></table>

# Figura 6.9

Resultados de la simulación tras la的操作 de la aplicación DECK.

Status   

<table><tr><td colspan="2">Calculus</td><td>Status</td><td>Error</td><td>TIME</td><td colspan="2">iput_s_out_signal[1](</td></tr><tr><td>1</td><td>transient #1</td><td>INTEG_BEGIN</td><td>0</td><td>0</td><td>1</td><td>0</td></tr><tr><td>2</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.1</td><td>1</td><td>0.0479760878</td></tr><tr><td>3</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.2</td><td>1</td><td>0.18005261</td></tr><tr><td>4</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.3</td><td>1</td><td>0.371666404</td></tr><tr><td>5</td><td>transient #1</td><td>IS_CINT</td><td>0</td><td>0.4</td><td>1</td><td>0.5925994</td></tr></table>

Los datos de la tabla del panel Status=Puen copiarse al portapapeles de Windows y pegarse en cualquier aplicacion que permita el trazado de graficas como, por exemple, Microsoft Excel o Matlab. En la Figura 6.10 se muestra un exemple en Excel.

Representación  
grárica de los  
resultados de la  
simulación con Excel.

![](images/3ba6b136162781ecb889a30a33ea75b9d601edb7210cfd9b723be8e64cc0d6be.jpg)  
Figura 6.10

# 6.3

# Conexión con C++

Dado que el entorno de simulación de EcosimPro traduce de lenguaje EL a lenguaje $\mathrm{C} + +$ es evidente que la integrazione con este lenguaje se lleve a cabo de forma natural. De este modo, el usuario pueda hacer una aplicacion a medida usingo toda la potencia que proportiona EcosimPro.

El detalle de los:ficheros de cabecera y librarias necessities para realizar la compilation de un:cdo g fuente que haga uso del:cdo g generado por EcosimPro aparece en el manual correspondiente (External Connections).

Se embarra Visual $C++$ 6.0 para Obtener una aplicacion executable que integre el modelo utilisé en el epigrafe anterior y vuelque los resultados de la simulacion en un:fichero, de forma que Sean accesibles al usuario. Paraarlo, una vez lanzado Visual $C++$ ,se create un nuevo proyejo con el menu File $\rightarrow$ Newy se configura el cuadro de dialogo que aparece de la forma que se muestra en la Figura 6.11.

Seguidamente, se indica que se desea un nuevo proyecto vacio (sin número incorporeal por Visual C++). Inicialmente, se va a elegir como configuración definitiva para la compilation la version Release, es decir, aquélla que no es de depuración. Paraarlo, se hace click en la entrada de menu Build → Set Active Configuration... y, en el cuadro deDSLgo que aparece, se selección Win32 - Release.

A continuación, dentro de la PSTANA FileView, se haceblick en el nombre del proyecto con el botón derecho y se seleccióna Settings... (Figura 6.12).

![](images/75b5a24e35abedad8854f41e6a8918836111c4d98022066fca7ddc99a7d66cd6.jpg)  
Figura 6.11

Configuración del nuevo proyecto en Visual C++.

![](images/d4bf9eedfb4113c14c6483e6d8c2f60a359c6a9ce5446fdc5608cd9c39ef53dc.jpg)  
Figura 6.12

Selección del cuadro de análisis de propiedades del proyecto.

En el cuadro deDSLgo de configuracion que aparece, y en la lista desplegable Settings for: se selecciona Win32 Release y, a continuacion, se entra en la pestaña $C / C + +$ .En el panel que aparece con esta pestaña, se selecciona, en la lista desplegable Category, la option Preprocessor y se introduce, en el cuadro de texto Additional include directories, la ruta de la carpeta donde semueventran los ficheros de cabecera que proportiona EcosimPro (normally, $\backslash$ Diretorio_ raiz_de_Ecosimproinclude) y la ruta de la carpetaonde semueventra el fichero de cabecera de la particnion ( $\backslash$ Diretorio_ raiz_de la_liberia $\backslash$ autocode), tal y como se muestra en la Figura 6.13.

En la misma pestaña $C / C + +$ , ahora se elige la categoria Code Generation y, en la lista desplegable Use run-time library, se escoge Multithreaded DLL (Figura 6.14). Asimismo, en la categoria Precompiled Headers de esta mesma pestaña, se selecciona Not using precompiled headers (Figura 6.15).

# Figura 6.13

Introduccion de la carpeta de:ficheros de cabecera en el proyecto Visual $\mathrm{C + + }$

![](images/df58b2adf6d62eba2b3ebfb3e7bf73909e3ae0c063f2f8bd05811cc9c18e0ef4.jpg)  
Figura 6.14

Configuración de la generación de número.

![](images/8c4f0a1ee8de27f4e773ad962ec0b994f0d1e213da887b256e8ebc4272e1e36b.jpg)  
Figura 6.15

Configuración de las cabeceras precompiladas.

![](images/e89935ff7970b07aed4531e649de4e122a826d7afd0b0d0420cf7db4e8939b3c.jpg)

A continuación, se haceblick en la pestaña Link y, en la lista desplegable Category, se selección Input. Seguidamente, en el cuadro de texto Additional Library Path se introduce la rutra de la carpeta donde seencuentran las librarias de EcosimPro (normalmente, $\backslash$ Directorio_raíz_de_Ecosimpro\lib), tal y como aparece en la Figura 6.16.

![](images/4a57502e1b11d9ce0b96ff4b24ed3a8b61d4859416984b8c7016c793a9db40a5.jpg)  
Figura 6.16

Introduccion de la carpeta de:ficheros delibreria en el proyeTo Visual C++.

Así mismo, en el cuadro de texto Object/library modules, se anade integ.lib a la lista de librerías existente. Finalmente, se pulsa el botón OK.

A continuación, se haceblick Derecho en la carpeta Source Files que cuelga del proyecto y se selección Add Files to Folder... (Figura 6.17).

![](images/2343d48378ed61ed741fd7e0dc3ede13b65fe36da533262fc0d2393056e35dbf.jpg)  
Figura 6.17

Adicón de ficheros fuente al proyecto Visual C++.

En el cuadro deDSLgo que aparece se selecciona el fichero con el codigo fuente de la particn del componente que se desea aplicar (situado en \Dircstorio_raz_de-la-libreria\ autocode').El nombre de este ficheroiene la forma Nombre_libreria,nombre_componente.nombre_particn.cpp.Para el ejemplo considerado, en la Figura 6.18 se muestra el fichero anadido en cuestion.

Finalmente, se writes el número fuente de la aplicación. Como se indica con anterioridad, se trabará de un sencillo ejemplo en el que se integre el modelo y se guarden los resultados de la simulación en un:fichero de texto. Paraarlo, se emplearan:_funciones especificas

Agregación del fichero fuente de la parteción.

![](images/d5c8996b34bb223adbac7f0283ea10ae289230a53476c18a11360b78e3ab7383.jpg)  
Figura 6.18

proporcionadas por EcosimPro que permitted controlar la integracion del modelo, asi como el acceso a sus variables, paramedros y datos. La descripción detallada de estas functionsgue de encontrarse en el manual External Connections, incluido en EcosimPro.

Para la 创建ación de un nuevo:fichero fuente se hace click en el menu File $\rightarrow$ New y, en el cuadro de dialogo que aparece, se escoge en lapellata Files la option $C + +$ Source File. Seguidamente,se le da un nombre, como se muestra en la Figura 6.19.

Creación del número fuente de la aplicación.

![](images/67a374a7cecaf804e3fc510de7d7127aa4adec176866856eab0b89b70fb7f14d.jpg)  
Figura 6.19

El número fuente de la aplicación se presenta en la Figura 6.20.

Finalmente,能做到 click en el botón Build se compila y enlaza la aplicación, obtaining an executable en la carpeta Release del proyecto Visual C++blood previamente.

Previo a suexecution,para que el motor de simulacion de EcosimPro direccion correc-. tamente,es necessario copiar dos fischeros a la carpetaonde se encuentre la aplicacion. Estos dos fischeros se ubican en la carpeta \Directorio_ratz_de-la-libreria\autocode y tienen por nombre Nombre_libreria.Nombre_componente.Nombre_particnspa y Nombre_libreria.Nombre_componente.Nombre_particn.stab.

Dado que se tratate de una aplicacion de consola, sin entorno grfico, es precisej ejectarla desde una ventilana de comandos (en Windows XP, esta ventilana se inicia ejectutando cmd). Siesto se leva a cabo, se obtiene la calidad que se muestra en la Figura 6.21 y se trabra createo un fichero llama dato.txt en la carpeta Release del projecto VC++.

include <INTEG_simula.h> #include <MDL_common.h> #include <INTEG_configuration.h> #include <INTEG_configuration_local.h> #include <CONTROL_EXAMPLES.+ex2_cl.default.h> int main(void) { //Experimentinitialization EJEMPLOS_CONTROL_Ej2_lc_default exp; //File handle for saving data FILE \*fp; //Simulation flags initialization exp.setTraceProgramme(false); exp.setWarnProgramme(false); exp.setLogProgramme(false); exp.setPprProgramme(false); initSimula(&exp); //Simulation time and communication interval exp.TIME $= 0$ exp.TSTOP $= 80$ exp.CINT $= 0.1$ //Severaldatavalues expSetValueReal("Input.Amp",1); expSetValueReal("Controller.k[1]",1); expSetValueReal("Controller.Ti[1]",10); //Creation of data files fp $=$ fopen("data.txt","w"); //Step to step integration while (exp.INTEG_STEP(！ $\equiv$ INTEG_END){ double output $=$ exp.getValueReal("Plant.s_out.signal[1]"); double input $=$ exp.getValueReal("Input.s_out.signal[1]"); double myTime $=$ exp.getValueReal("TIME"); printf("Output:%lf myTime:%lf\n",output,myTime); fprintf(fp，%lf\t%lf\t%lf\n"，myTime，input，output); } //Closing file fclose(fp); return 0;

```scss
$Salida: 0.836750
$Salida: 0.831089
$Salida: 0.831428
$Salida: 0.831766
$Salida: 0.832104
$Salida: 0.832441
$Salida: 0.832777
$Salida: 0.833112
$Salida: 0.833447
$Salida: 0.833781
$Salida: 0.834114
$Salida: 0.834447
$Salida: 0.834779
$Salida: 0.835111
$Salida: 0.835441
$Salida: 0.835772
$Salida: 0.836101
$Salida: 0.836430
$Salida: 0.836758
$Salida: 0.837985
$Salida: 0.837412
$Salida: 0.837738
$Salida: 0.838064
$Salida: 0.838388
$Salida: 0.838713 
```

Figura 6.21 Resultado de la的操作。

Los datos almacenados en el:fichero data.txt poderimortarse enalgunaotra aplicacion que permita la creacion degraficos, como Microsoft Excel o Matlab. Si seutiliza la primera de estas herramentas,sepuedobtenerlasiguienterepresentaciongrafica de la salida delsystema enlazo cerrado junto a la consigna (Figura 6.22).

Representación gráfica del resultado de la simulación en Microsoft Excel.

![](images/ed88d07470e7ee04d4451251a253cb32d230fd955438c6efcb1acfe965efd4fa.jpg)  
Figura 6.22

6.4

# Conexión con Microsoft Excel

EcosimPro proportionsa dos manners differs de interactuar con Microsoft Excel: using VBA (Visual Basic for Applications) oemploiando una barra de herramientos especificamente disenada para la connexion con esta aplicacion (SimulationAddIn Toolbar). La prima de las alternativas es equivalente al uso de la funcionalidad de EcosimPro desde Microsoft Visual Basic, por lo que se tratara en el epigrafie?sigue. Asi,pues, en este apartado se describirá elempleo de la barra de herramientosmentionada,usoando para ello elejemplo que se ha venido considerando en epigrafes precedentes.

En primer lugar, es necessarioañadir la barra de herramrientas a Excel. Paraarlo, es necessario registrar un par de componentes (iax.dll y exceladdin.dll) mediante una herramipta proportionada por EcosimPro (ExcelRegister.exe). En el manual External Connections de la herramipta pueda encontrarse el procedimiento detallado paraellar a cabo este y el resto de pasos que se desarrollan posteriormente. Si todo el proceso Tiene exito, al executar Excel deben aparecer la nuova barra de herramrientas disponible para su uso, como se indica en la Figura 6.23.

A continuación, se abre el experimento que se deseesimilar, para lo que se hace click en el botón Open Experiment (Figura 6.24) y se selección, en el cuadro de dialogo que aparece, la libreria DLL del experimento considerado.

![](images/0dfdcc47937cebef4f5f62a3bbbfc36bca56d66ba6039224c43bbecd8c5d406b.jpg)  
Figura 6.23

Barra de herramientos de simulación en Microsoft Excel.

![](images/b27bc2fb4ea9d8b51323ae8b034ee46a9ca423ab8950f484aab3e17fcbddd8ed.jpg)  
Figura 6.24

Boton de energia del experimento.

Una vez cargado el experimento, se abre una ventsa llama Simulación Output, similar al panel inferior que se pueda encontrar en EcoMonitor (Figura 6.25).

![](images/973ee82284091e001e3dabd3d37f12c6344fd31140f528a8b525388baa2f7e24.jpg)  
Figura 6.25

Carga del experimento considerado en Excel.

A continuación, although no es imprescindible, se pueda realizar un esquema en la hora de calculo, emploando las herramrientas de dibujo que proportionscía Excel (a las que se accedeHCIendo ticn en el boton Dibujo de la barra de herrimiantas Estandar), de mannersque se visualice una representation del modelo que se va a similar. Seguidamente, se asignar an una series de celdas a variables y datos del modelo, de forma que poderan modificarse parámetros del mesmo entre simulaciones y observar los values instantaneos de las calidas que se descen considerar. Para ello, se hace uso del boton Assign Variable to Selected Cell de la barra de herrimiantas SimulationAddIn. El resultado finaluede observarse en la Figura 6.26.

![](images/0fcb3364d226113c070eaf89dca7ffe8990665e2d30cd63ef8c472116708bae6.jpg)  
Figura 6.26

Esquema del modelo con las variables asociadas.

Finalmente, se ejecta la simulación con el botón Play Experiment de la citada barra de herramrientas. Una vez completada, aparecerán los values de cada una de las variables y datos asociados a celdas en el esquema anterior, para cada intervalo de communicator, en una hoja de calculo nuevo dentro del mesmo libro, llama, en este exemple, Report_Sheet1.

A partir de esta hora se pueda tener una representationGRAFICA de las variables que se consideren的概率as. Por exemple, si se quiere comparar la calidad del sistemas con la consigna, se pueda create una GRAFICA como la mostrada en la Figura 6.27.

Gráfica en Excel con los resultados de la simulación.

![](images/233f89cb989d12e49ce47819894dff3273661939a8b61a15ba93204161d3c5c7.jpg)  
Figura 6.27

6.5

# Conexión con Microsoft Visual Basic

En primer lugar, indicar que el procedimiento de connexion con Visual Basic indicado en este epilogue (y que viene Completely detallado en el manual External Connections de EcosimPro) es valido para cualquier aplicacion que soporte VBA (Visual Basic for Applications), como pueda ser Microsoft Excel. De este modo, precisamente para la ultima aplicacion indicada, supone un procedimiento alternatively para utiliser la funcionalidad de EcosimPro a la barra de Herramentas SimulationAddIn.

Para la aplicación que se desea create se va a considerar el mesmo ejempo Used en epi-grafes anteriores y descririto con detalle en el Capitulo 4. Dispensa de una interfaz sencilla que permitira visualizar el estado de la simulacion, executarla, pausarla y detenerla. Asimismo, se做不到an en cuadros de dato los values instantaneos de las variables de interes, que también secribesbirán en un fichero.

Para la connexion con Visual Basic esnecessary,primeramente,que se encuentre registrado el componente ActiveX iax.dll. Paraarlo,se abre una planta de comandos (en

Windows XP/2000, mediante el commando cmd) y se desplaza el directorio actual al \Dircstorio_raiz_de_EcosimPro\bin con el commando cd. Finalmente, se ejecta regsvr32 iax.dll y, si no ha habido ningún problema, aparecerá un cuadro de dialogo indicando que el componente se ha registrado con exito.

A continuación, una vez executado Visual Basic, se haceblick en la entrada de menu Proyecto $\rightarrow$ Referencias...y, en cuadro de dialogo que aparece, se seleccióna Interfaz ActiveX EcosimPro en la ventana como la de la Figura 6.28.

![](images/0251434692400045f813cfeb86963f18285488694787e20fce709607c7bc643a.jpg)  
Figura 6.28

Adiccion del ActiveX de EcosimPro al proyecto Visual Basic.

Tambien va a ser besoino anadir un componente adicional a la paleta de Visual Basic, concretamente el control Rich Textbox. Paraarlo, se haceblick en el menu Proyecto $\rightarrow$ Componentes...y, en el cuadro de dialogo que aparece, se selecciona Microsoft Rich Textbox Control 6.0 (SP4) como se indica en la Figura 6.29.

![](images/2f1bd343c5b17f56cca1b7ffc0e7e068d05b11b8b9721485b65d611dc0f51d33.jpg)  
Figura 6.29

Adiccón del control Rich Textbox al proyecto Visual Basic.

A continuación, se construye la interfaz GRAPHICA de la aplicación, de forma que queda como en la Figura 6.30.

Figura 6.30

Interfaz graphical de la aplicacion desarrollada.

![](images/2b00b77fd945726545b5277a12763db1312ca5d3c9bb094d36cf33f765552a61.jpg)  
Figura 6.31

El control de texto de mayores dimensiones de la figura anterior es de tipo Rich Textbox, cuando que el resto son TextBoxes está.

Para codificar la aplicación, el método más vincillo peut ser la 创建ion de una vez que encapsule toda la funcionalidad que proporción EcosimPro, es decir, que incorpore en sus métodos lllamadas a las functiones especialñas diseñadas para el control de la simulación. De este modo, la incorporación de este modulo de clase a cualquier aplicación, la capacité para interactuar con EcosimPro. El número correspondiente de dicho modulo se extrae de la información suministrada en el manual External Connections de EcosimPro.

El número de este modulo de clase (llamado Class1) se divide en una série de unidades, que se describes a continuación:

1. Declaración de un的对象o experimento y de la ventana principal de la aplicación (Figura 6.31).Esta porción de número solo declares un的对象o experimento de EcosimPro (llamado Experim, en este caso), un的对象o formulario del tipo de la ventana principal de la aplicación y un Manipulador de:ficheros. Posteriormente, se crean efectivamente las instancia correspondentes de todos objetos.

Códio de la   
declaración del objeto   
experimento y de la   
ventana principal.

Option Explicit

Public WithEvents Experim As iax.smViews  
Public frm As Form1  
Public nfich As Integer

2. Función Class_Initialize() (Figura 6.32). En esta función se crean las instancias del experimento y de la ventsa principal de la aplicación. Se create también el fichero en el que se valearán los datos y se carga la libreria DLL del experimento considerado. Finalmente, se inicializan los cuadros de texto de la aplicación.

```vba
Private Sub Class_Initialize()
Set Experim = New smViews
Set frm = New Form1
frm.Visible = True
Dim hExperiment As Long
nfich = FreeFile
Open "d:\data.txt" For Output As #nfich
Dim DLLFile As String
DLLFile = "c:\ecosimpro\MYLIBRARIES\CNTROL_EXAMPLES\experiments\+ex2_cl.default\exp1\+ex2_cl.default.exp1.d11"
hExperiment = Experim.SMLoadD11(DLLFile, frm.state_output.hWnd, frm.hWnd)
If (hExperiment = 0) Then
    MsgBox "Error to open file: " + DLLFile
    Exit Sub
End If
frm.txtSetPoint.Text = Experim.SMGetVarValue("Input.s_out.signal[1]") 
frm.txtOutput.Text = Experim.SMGetVarValue("Plant.s_out.signal[1]") 
```

3. Función Class_Terminate() (Figura 6.33). Se ocupa dedescending de la memoria el formulario principal y de cerrar el experimento y el fichero de datos.

```vba
Private Sub Class_Terminate()
Unload frm
Set frm = Nothing
Experim.SMCloseExp
Set Experim = Nothing
Close #nfich
End Sub 
```

4. Función Play() (Figura 6.34). Ejecuta la simulación.

```txt
Public Function Play() As Boolean  
Experim.SMSetGeneralStatus RUN_  
Play = True  
End Function 
```

# Figura 6.32

Códio de la función Class_Initialize().

# Figura 6.33

Códio de la función Class_Terminate().

# Figura 6.34

Códio de la función Play().

5. Función $P a u s e()$ (Figura 6.35). Pausa la simulación.

# Figura 6.35

Códio de la función $P a u s e()$

```txt
Public Function Pause() As Boolean  
Experim.SMSetGeneralStatus PAUSE_Pause = True  
End Function 
```

6. Función StopAll() (Figura 6.36). Detiene por completeo la simulación.

# Figura 6.36

Códio de la función StopAll().

```txt
Public Function StopAll() As Boolean  
Experim.SMSSetGeneralStatus STOP_  
StopAll = True  
End Function 
```

7. Función de evento Experim_IntegEnd() (Figura 6.37). EcosimPro llama a esta función cuando finaliza la simulación. En este caso se usa, principalmente, para encontrar en el control Rich Textbox y paraunar una planta de mensaje indicando que ha terminado la integración.

# Figura 6.37

Códio de la función Experim_IntegEnd().

```txt
Private Sub Experim_IntegEnd()
    frm.state_output.Text = frm.state_output.Text & "Integration End" & vbNewLine
    MsgBox "Integration Finished"
End Sub 
```

8. Función de evento Experim_Refres_Veils() (Figura 6.38). EcosimPro llama a esta función cada vez que se alcanza un instante de communicator. En este caso, tan solo llama a la funciona WriteData, que se describe seguidamente.

# Figura 6.38

Códio de la función Experim_ Refres Views().

```txt
Private Sub Experim_RefreshViews()
WriteData
End Sub 
```

9. Función WriteData() (Figura 6.39). En esta funciona se recuperan los values actuales del tiempo, de la consigna y de la calidad del sistemas, colocándose posteriormente en los cuadros de,texto correspondientes. Finalmente,se writesen esos价值观es en el fichero de datos.

# Figura 6.39

Códio de la función EscribeDates().

```vba
Public Sub WriteData()
Dim time As Double
frm.txtSetPoint.Text = Experim.SMGetVarValue("Input.s_out.signal[1])
frm.txtOutput.Text = Experim.SMGetVarValue("Plant.s_out.signal[1])
time = Experim.SMGetTime()
Print #nfich, time & Chr$(9) & frm.txtSetPoint.Text & Chr$(9) &
frm.txtOutput.Text
End Sub 
```

En la aplicación también se ha Creation un modulo de número, que servira de punto de entrada para su的操作. El número de este modulo (llamado Module1) se muestra en la Figura 6.40.

```vba
Public StartingPoint As Class1  
Sub Main()  
Set StartingPoint = New Class1  
End Sub 
```

Figura 6.40

Códio del modulo Module1.

Finally, se我院 en la Figura 6.41 el dato mas importante correspondiente al unico formulario de la aplicacion (la ventana principal, llama Form1). Este dato está constituido, principalmente, por las functions asociadas a los eventos de action de cada uno de los botones y al cierre de la ventana.

Private Sub Form_Unload(Cancel As Integer) Set StartingPoint $=$ Nothing End Sub Private Sub cmdPausar_Click() StartingPoint.Pause End Sub Private Sub cmdSimular_Click() StartingPoint.Play End Sub Private Sub cmdParar_Click() StartingPoint_STOPAll End Sub

Figura 6.41

Códio del formulario Form1.

A continuación, hay que configurar el punto de entrada para la之作 de la aplicación, que debe ser la función Main del modulo Module1. Paraarlo, en el panel de proyecto, se haceblicke en el本身就是 y se selecciona Properties of Project 1... como en la Figura 6.42.

![](images/20eaa821084f82e8abce5446b18c1ecb7f28e5520bbf894a2240f3b23ca89798.jpg)  
Figura 6.42

Selección de las propiedades del proyecto.

En el cuadro deDSLgo que aparece, Abrir la pestana General y seleccionar, en la lista desplegable Initial Object,la option Sub Main, como en la Figura 6.43.

Finalmente, y al igual que sucedía con las simulaciones desde Excel, es besoinario copiar a la carpeta donde se ha creamo el proyezo Visual Basic los getters .stab y .spa que se encapsran en la carpeta autocode de la librería.

Selección de funciona main como punto de entrada.

![](images/140d1969f978319edd58e66d576e2fcce11123847775176833a0e1939bab1c49.jpg)  
Figura 6.43

Si se ejecta la aplicacion creada, se presenta la ventsa de la Figura 6.44, en la que se observa la energia del experimento. Al hacerblick en el boton Simular, se integra el modelo hasta el final del tiempo de simulacion (Figura 6.45).

Aplicacion   
desarrollada enVisual   
Basic.

![](images/b731e0e7c1012ce5aa85183d9e67ef4c0607b89636fb805c8e1c4db16ef64a52.jpg)  
Figura 6.44

Si se explorara la carpeta C:\se habra createo un nuevo:fichero data.txt que pueda serimportado aequalquierotraplicacionquepermitalacreaciondegraficoscomo,porejemplo,MicrosoftExcel(noobstante,logicamente,finallyse podrianhaberincluidograficosenla aplicacionVisualBasic).LaFigura6.46muesra la comparaciondelaconsignaconlasalida delsystema emploando estaultimaaplicacion.

![](images/63764141d2ac5c1d421b483f54f187c114f71a1400e312e8b0ef15e53f1999b3.jpg)  
Figura 6.45

Fin de la integración con la aplicación desarrollada.

![](images/a3c2d77e4c2e76594db2efab61a30f454e0c798be075ecced3cabaa64ccc2eca.jpg)  
Figura 6.46

Gracias de resultados en Excel a partir del:fichero de datos obtenido.

![](images/921d1d73e4b8ef999d043fc6ab7155800c4518cf23d2cb9cdf79c10e5254c287.jpg)

# Conexión con Matlab/Simulink

Al igual que sucedia con Visual Basic, EcosimPro proportiona una librería de sistemas para interactuar con Matlab y Simulink (llamada eco ToolBox). Los únicos requisitos de partir son que exista la DLL ya compilation del experimento que se DEA similar y que la version de Matlab que se emplee sea posterior a la R13 con el Service Pack 1 instalado.

Para tener acceso desde Matlab a la libreria Mentionada, hay que indicar en el PATH la ruta a la carpeta donde se encontrarlos ficheros .m de la libreria. Este proceso de

instalación aparece detallado en el manual External Connections de EcosimPro, como la descripción completa de todas las unidades que están incluidas en ella.

Haciendo uso de la toolbox proportionada, se va a deserollar un sencillo:fichero .m que simulará el modelo del ejempo considerado a lo largo de todo el capítulo y que representará los resultados obtenidos,empleando las capacities gratuites disponibles en Matlab. El número de este:fichero se describe a continuación.

En la Figura 6.47 aparece la prima parte del número, correspondiente a la inicialización de la interfaz con EcosimPro (llamada a la función ecoLoadEcosimPro) y a la entrega del experimento que seOTA (llamada a la funciona ecoLoadExperiment).En ambos casos se han habilitado mecanismos de actuación si se producen errors.

Figura 6.47

Códio fuente de iniciañación y cargadel experimento.

```matlab
1 Simple example about using EcosimPro from Matlab   
2 clear all;   
3 close all;   
4   
5 EcosimPro is loaded   
6 if (ecoLoadEcosimPro() == 0) disp('Error loading EcosimPro'); return;   
9 end;   
10   
% Loads experiment   
11 mypath = 'C:\ecosimpro\USER_LIBS\EXAMPLES_CONTROL\experiments\+ej2_1c.default\exp1\+ej2_1c.default.exp1.dll';   
13 if (ecoLoadExperiment(mypath,ECSIMPRO_PATH) == 0) disp('Error loading experiment'); ecoUnload; return;   
17 end; 
```

Una vez que el experimento se ha cargado correctamente se pueda realizar labores de modificacion de datos y variables del modelo, asi como de configuracion de la simulacion, antes de que esta se execute. A modo de exemple, se han incluedo的一些as tareas en la porcion de codigoo que se muestra en la Figura 6.48.

Figura 6.48

Códio fuente de remodelación de variables del modelo y de configuración de la simulación.

19 $\%$ Disables simulation tracing   
20 ecoSetting(1,0);   
21   
22 $\%$ Configures simulation   
23 mytime $= 0$ .   
24 tstop $= 80$ .   
25 ecoSetTIME (mytime);   
26 ecoSetTSTOP(tstop);   
27 ecoSetCINT(0.1);   
28   
29 $\%$ Sets some data values of the model   
30 ecoSetValue('Input.Amp',1);   
31 ecoSetValue('Controller.k[1] ',10);   
32 ecoSetValue('Controller.Ti[1] ',10);

Con la función ecoSetting se configura una série de propiedades de la simulación. Concretamente, con la llama indicada en la Figura 6.48, se pretende que no se muestren los mensajes indicativos de la execución de cada paso de integrazione en la ventana de comandos de Matlab. Las functions ecoSetTIME, ecoSetTstop y ecoSetCINT establishen el instante de tiempo inicial, el tiempo de simulación y el intervalo de communicator, Respectivamente. Finalmente, la funciona ecoSetValue permite modifier el valor de las variables que se specifiesquen.

Seguidamente, se muestra el número correspondiente a la simulación del modelo (Figu-ra 6.49). Con el的对象 de disponible de los values de las variables que se deseen en todos los intervalos de communicator, la integración se realiza bajo un paaso. De esta forma, se pueda recuperar los values mentionados, de wayra que se vayan disponiendo en un vector.

34 %Executes the integration step by step   
35 t(1) $= 0$ 36 i $= 2$ 37 while (mytime < tstop)   
38 ecoINTEG_CINT;   
39 if (ecoGetTIME $\equiv$ t(i-1))   
40 break;   
41 end;   
42 t(i) $=$ ecoGetTIME;   
43 ref(i) $=$ eco增值Value('Input.s_out.signal[1]');   
44 output(i) $=$ eco增值Value('Plant.s_out.signal[1]');   
45 mytime $=$ t(i);   
46 i $= \mathrm{i} + 1$ 47 end;

Figura 6.49

Códio fuente correspondiente a la simulación del Modelo.

La función ecoINTEG_CINT hace posible la integrazione bajo a bajo, deteniendola en cada intervalo de comunication.A continuacion, con las functions ecoGetTIME y ecoGetValue se recuperan los values instantaneos del tiempo de simulacion y de las variables indicadas, respectivamente, almacenando dichos valeurs en vectores indexados con la variable i.Tal y como es fácilmente observable del numero indicado, todo el proceso se repite hasta que se alcanza el tiempo establecido para el final de la simulacion.

Porultimate, en la Figura 6.50 se presenta el número你需要 para la representation graphical de los resultados, que se ejectca una vez que la simulacion se ha completado.

```matlab
49 % Shows result plots  
50 plot(t, ref, t, output);  
51  
52 % Unloads EcosimPro interface  
53 ecoUnload; 
```

Figura 6.50

Códio fuente para la representation gráfica de resultados y descarga de la interfaz de EcosimPro.

Selecka la function plot de Matlab para la representation grfica conjunta de la evolu tion temporal de la referencia y de la calidad del systema en loz cerrado. Puede observarse también que la ultima linea de codigo corresponde a la descarga de la interfaz de EcosimPro, que se leva a cabo mediante la llamada a la functiOn ecoUnload.

Si se ejecta el fichero .m descririto, se obtiene como resultado lasuma ventana graphical (Figura 6.51).

Empleando la mesma libreria de sistemas que componen la interfaz de EcosimPro con Matlab, se puedaimilar modelos employando Simulink. Para ello, se utilizes una S-Function, llama ecosimModel, suministrada con la herramienta, que se pueda encontrar en el modelo ecoSimulink.mdl colocado en la carpeta \EcosimPro_installPath\interface toolboxes\ecosimpro (Figura 6.52).

Figura 6.51

Resultado de la simulación Employmenta la interfaz con Matlab.

![](images/877f2461eb4d825a0dcffcf005d45a0f8b04125300ef6cf7336d3f65accd0fa6.jpg)  
Figura 6.52

S-Function  
ecosimModel.

![](images/d7bee3dc4d90c1d0839269faaeff9acfeaa50ebd99b3351c47d361cfad8597a5.jpg)

Para usar un componente de EcosimPro no hay más que insertar dicho bloque S-Function en una nuevo ventsa de modelos y modifier sus propiedades. Concretamente, el Modelo diseñado, llama smlnk.mdl, permitirá similar el componente que se ha venido uso durante todo el capítulo. El diagrama de bloques construido se muestra en la Figura 6.53.

Modelo smlxk.mdl de ejemplo de connexion de EcosimPro con Simulink.

![](images/6de651189a085d2b54b1585a70a423e8de97b226ff0b78116036bf5fbc7e28c9.jpg)  
Figura 6.53

Puede observarse que se pretende Obtener la Representacion grfica de la consigna y la salute del modelo simultaneamente. Como se ver a continuacion,la una entrada introducida corresponde a la amplitud del escalon de entrada,@m间隙 que la unica salute existente es la senal de salute delazo cerrado de control.

Para acceder a la configuracion del componente de EcosimPro, se hace dobleblick en el bloque S-Function. Los parametros introducidos se muestran en la Figura 6.54.

![](images/92409c3bd4aab8886835848755b019df8c224d00517e59e6c210dd68311d1ec7.jpg)  
Figura 6.54

Parametros de configuracion del componente de EcosimPro.

En el campo Model file se introduce la ruta completa de la DLL del experimento que sedea similar, cuando que en Install directory se escribesca la ruta de instalacion de EcosimPro. Puede observarse de los Campos Input variables y Output variables que el bloque S-Function solo va a tener una entrada y una calidad (tal y como habiamos indicado previamente). En este caso, lo unico que se suministra como entrada es la amplitud del escalon (Amp) representado por la instancia Entrada del componente AnalogSource, introducida en el diagrama de objetivos del componente Ex2_1c (ver Capitulo 4 para mas detalles). Por otherwise, se aprecia claramente que, como calidad, se ha considerado unicamente la calidad delsystema. Finalmente, se establiece 0,1 como intervalo de communicacion (para mas detalles, consultar el manual External Connections de EcosimPro).

Una vez validada esta configuración, se haceblick en el botón Start Simulation de la ventana del modelo. Finalizada la integración, haciendo dobleblick en elbloque Scope, se pueda observar lasignificant Representación graphical:

![](images/31a543df2eb0aed9849d32ffba3fc613fedfd2a5c677f2252e1f6e90b6f76439.jpg)  
Figura 6.55

Simulación en Simulink del componente Ex2_1c.

![](images/fc47d7f95062f62bce3982959322d67fced8035e0ff8b674d119ceac38dbee90.jpg)

# Glosario

BLT: Block Lower Triangularisation.

DAE: Differential Algebraic Equations (en español EDA).

EDA: Ecuaciones Diferenciales Algebraicas (en ingles DAE).

EDif: Ecuaciones en diferencias.

EDO: Ecuaciones Diferenciales Ordinarias (en ingles ODE).

EDP: Ecuaciones en Derivadas Parciales (en ingles PDE).

EA: Ecuaciones algebraicas.   
EL: EcosimPro Language.   
LU: Lower (L) Triangular matrix multiplicado por Upper (U) Triangular matrix.

MOO: Modelado Orientado a Objetos.

ODE: Ordinary Differential Equations (en español EDO).

PDE: Partial Differential Equations (en español EDP).

![](images/05a44c43b1e9af5df2163e0e7961181b592c22bc37fc993475be42c61904b7ab.jpg)

# Referencias

[L. Petzold 1996] K. E. Brennan, S. L. Campbell, L. R. Petzold. "Numerical Solution of initial-value problems in Differential-Algebraic Equations". SIAM. 1996.   
[Panta1998] C. Pantelides, "The Consistent Initialization of Differential-Algebraic Systems", SIAM J. Sci. and Stat. Comput. Volume 9, Issue 2, pp. 213-231 (March 1988).

![](images/d0fa8b7ed6d84260890b89bdcec69057e8c965281717547ad63cbe2ae50f66e3.jpg)

# Índice

# A

Abstracción, 13, 15, 92

AFTER,58

Agregacion, 13, 15, 17, 23, 118

Algorimto de Pantelides, 199, 200, 201

Algoritmo del maximo transversal, 189

Alias, 181, 182

Aplicaciones DECK, 227

Arrays, 60, 63, 123

Asignacion de calidad, 27, 184, 186

# B

Barra de herramentas SimulationAddIn, 239, 240

Barra de ), 22, 37, 44

BODY,29,38,39,40,46,60,157,224

BOUNDS,29,34,150,168

Bucle FOR, 40, 43, 46, 63

# C

Calculation, 69, 73

Causalidad, 11, 20, 24, 183, 187, 188, 191, 194

Central hidroelectrica, 15

Clase, 13, 14, 67, 82, 84, 92, 109, 110, 143, 175, 176, 178, 181, 242

Classes de equivalencia, 175

Clasificacion de variables, 186

Code View, 23, 118

Códio generado, 139, 232

Compilar, 24, 25, 37, 44, 65, 144

COMPONENT,23,24,75,85,86,92,95

Componente abstracto, 13, 92

Componente AnalogSource, 122, 149, 251

Componente Capacitor, 178

Componente Cntrl.PI,129

Componente Inductor, 93

Componente Relay, 143

Componente Resistor, 176

Components, 12, 13, 14, 15, 19, 20, 21, 22, 23, 27, 36, 37, 60, 61, 76, 79, 80, 81, 82, 84, 85, 87, 88, 89, 90, 91, 92, 94, 95, 97, 98, 99, 102, 103, 104, 109, 110, 111, 115, 117, 118, 119, 120, 121, 122, 127, 135, 136, 137, 146, 147, 152, 153, 156, 157, 159, 160, 163, 164, 165, 167, 168, 169, 173, 175, 176, 177, 178, 180, 190, 191, 228, 238

Componentes conexas, 190, 191

Condensador, 81, 87

Conexión con C++, 232

Conexión con Matlab, 247

Conexión con Microsoft Visual Basic, 240

CONNECT,96,99,173,175

CONTINUOUS, 24, 48, 53, 61, 64, 67, 75, 76, 85, 86, 135, 143, 176

CONTROL_EXAMPLES, 117, 120, 127, 134, 136

CurrentConstant, 163, 165

# D

DAE,8,11,21,200,203

DASSL,180,219,225,226

DATA,24,36,48,75,85,86,180,209

Data_Var, 179, 180

DECK, 227, 228, 229, 230, 231

DECLS,24,36,38,60,85,86

Default Partition, 27

DEFAULT_LIB,22,23,25

Derivadas, 8, 67, 178, 179, 180, 184, 200, 201, 204, 209, 217

Derivative, 119, 179, 180, 193

DISCRETE,40,48,57,61,65,143

Dominio de validez, 2, 7, 15

Draw connector, 123, 124, 127

DYNAMIC, 48, 209

# E

EcoSetting, 248

EcoToolBox, 247

Ecuacion de residuo, 196, 209

Ecuaciones virtuales, 14

EDif, 9

EditWatch,32,131

EDP, 8

EL,23,24,27,53,69,72,120,122,124,141,143 173,232

ELECTRICAL_EXAMPLES,165,168

ELSEIF,67

Encapsulation, 11, 13, 14

END COMPONENT, 23, 24

ENDSEQUENTIAL,76

ENDWHEN,41

ENUM,67,127,133,136,138,149,153,157,160 161

ENUMERATE,67

EQUAL, 82, 84, 97, 109, 175, 178

Estados, 44, 46, 47, 115, 134, 135, 178, 200

Estudio paramétrico, 73

Evento de estado, 40, 41, 42, 43, 57

Eventos, 10, 13, 19, 20, 34, 41, 47, 48, 53, 65, 67, 211, 212, 213, 245

EXPAND,63,64,215

EXPAND_BLOCK,63

Experimento,1,2,4,13,24,28,29,30,33,34,38,39 40,41,43,45,46,47,49,54,55,56,67,68,69,71 72,73,74,96,125,126,127,128,129,130,131 133,137,139,143,144,145,150,154,155,157 161,162,166,167,168,169,170,191,194,195 209,211,215,219,224,228,229,231,238,239 242,243,246,247,248,251

Expécitas, 179

# F

Files, 26, 35, 124, 175, 235, 236

Fuente de tension, 74, 89, 92, 93, 94, 95, 97, 101

Fuerza, 35, 52, 53, 54, 107, 108, 109, 110, 111, 114, 147, 149, 150, 183, 200

FUNCTION, 60

# G

Grafo bipartito, 184

# H

Herencia, 13, 14, 79, 91, 116

Herencia multiple, 14

# 1

Iconos,97,98,99,102,103,104,113

Identificacion, 7

IF,67,75,76

IMETHOD,219,224,226

IN,84,85,87,88,90,91,92,97,111,175,178

$\mathbf{I}$ ndice de un Sistema, 200

Induccion,81,87

INIT,29,38,39,44,143,155

Instanciación, 11, 13

Interfaces, 14, 17, 82, 119, 146

IS_A,92,176

Items, 25

# L

Lazosalgebraicos,12,20,155,193

Lazos Lineales, 193

Libreria, 35

Librería CONTROL, 118, 124, 127, 134, 136

Librería ELECTRICAL, 165, 168, 173

Libreria MECHANICAL, 148

LU, 214, 218, 225

# M

Masa, 35, 36, 52, 107, 108, 109, 110, 111, 112, 113, 114, 147, 150, 183, 200, 205

MATH-TYPE,209,212

Matlab, 231, 238, 247, 248, 249, 250

Matriz BLT, 189, 191, 204

Matriz de incidencia, 187, 188, 189, 201, 203, 204

Maximo transversal, 189

MECHANICAL_EXAMPLES,117,148

Métrode integrazione,70,74,219,220,224

Método de Newton, 196, 216, 217, 218, 225

Métodos numéricos, 173, 180, 213

Modelado, 1, 7, 11, 13

Modelo,2,5,7,8,9,10,11,12,13,14,15,19,23,24 26,27,28,30,33,34,35,40,44,46,47,48,51,52 53,54,57,65,67,68,70,74,75,76,120,121,122 124,125,126,130,131,134,136,139,146,148 150,154,156,160,162,163,165,167,168,169 177，180，183，191，198，203，205，209，212，213 227，228，232，235，239，246，248，249，250，251

Modelos de suscesos, 10

Modelos de tiempo continuo, 8

Modelos de tiempo discrete, 9

MOO,1,11,12,13,14,15,19,20,79,91

# N

NewExperiment,28,37,44

New Plot, 31, 38, 44, 45, 150, 162, 170

Newton-Raphson, 216

# 0

Objectos,1,11,13

ODE,8,21

OnePort,110,111,112,175,176,178,179

OUT,60,84,124,178

# P

Parametrizacion, 11, 14

Parámetros, 5, 8, 13, 14, 20, 60, 75, 76, 85, 86, 87, 88, 90, 91, 92, 95, 105, 111, 122, 123, 127, 129, 133, 136, 138, 143, 145, 150, 152, 153, 156, 157, 173, 178, 179, 209, 236, 239, 251

Particán, 12, 27, 28, 29, 37, 41, 44, 48, 54, 65, 67, 69, 75, 96, 125, 127, 129, 130, 133, 137, 139, 143, 144, 145, 150, 154, 157, 161, 166, 169, 179, 191, 194, 195, 197, 198, 208, 209, 212, 224, 228, 233, 235, 236

Pendulo, 205, 206

Play, 28, 32, 39, 44, 128, 129, 131, 155, 231, 239, 243

Plot, 48, 54, 63, 249

Polimorfismo, 14

$\mathrm{P r i n t f()}$ ,216

Puertos, 13, 14, 15, 20, 80, 82, 85, 92, 97, 100, 103, 105, 109, 110, 111, 119, 123, 124, 134, 146, 154, 159, 162, 175, 176, 178

# R

ReadTable1D,56

Reports, 33, 34

RESET, 39, 46

Residuos, 72, 196, 197

Resistencia, 24, 44, 74, 76, 81, 85, 86, 87, 92, 95, 170, 176

RETURN, 60

Reutilizacion, 11, 13, 14, 15, 79

RK4,219,224

Rozamiento viscoso, 108

# S

Schematic View, 23, 102, 118

SEQUENTIAL, 76

Simulación, 2, 3, 5, 11, 12, 13, 14, 19, 20, 21, 23, 24, 27, 28, 29, 30, 32, 33, 34, 35, 37, 38, 40, 41, 44, 46, 47, 49, 50, 51, 52, 54, 55, 61, 63, 67, 75, 80, 85, 94, 97, 106, 113, 114, 118, 120, 123, 126, 127, 129, 130, 131, 133, 134, 137, 139, 141, 143, 144, 145, 146, 150, 151, 155, 156, 157, 158, 159, 162, 166, 169, 170, 171, 173, 180, 183, 187, 188, 205, 209, 212, 213, 216, 219, 224, 226, 227, 228, 229, 231, 232, 235, 236, 238, 239, 240, 242, 243, 244, 246, 248, 249, 250

Similar, 1, 9, 38, 41, 44, 46, 54, 55, 60, 69, 72, 94, 96, 102, 113, 115, 120, 122, 128, 134, 138, 144, 147, 150, 152, 164, 167, 194, 211, 224, 238, 239, 247, 249, 250, 251

Simulate in Monitor, 30, 48, 128

Simulation View, 23, 37, 44, 118

SimulationAddIn,238

Simulink, 247, 249, 250, 251

Singularidad, 204, 206

Singularidades, 19

Sistema,1,2,3,4,5,7,9,12,13,14,15,19 21,23,24,43,44,45,46,47,52,53,54,55 56,58,65,66,67,68,80,107,109,111 114,120,125,126,127,128,130,131,132 133,134,135,137,138,144,145,147,150 152,153,156,160,166,173,178,181,182 183，184，185，187，193，194，195，196，197 198，200，201，202，203，204，205，206，207 209，211，214，215，217，218，219，224，225 227，228，238，240，244，246

Source File, 23, 35, 44, 83, 84, 236

State_Space_System,134,136

STEADY,67,216

STEADY_NOK,67

STOP, 41

SUM,82,83,84,109,175,178,215

# T

T_ActuatorForce, 147, 149

T_FixedPosition, 147

T_Spring,147,148

T_SpringDamper, 148

T_Stop,147,148

TABLE_1D,53,56,153,157

Tearing, 155, 196, 197, 198, 199

Terminales, 81, 82, 84, 85, 86, 87, 88, 89, 90, 91, 92, 100, 107, 108, 109

TF_1stOrder, 119

TF_2ndOrder,119,127

THERMAL_EXAMPLES,160

Tierra, 81, 91, 102, 179

TIME,29,40,42,55,58,65,80,184,186 187,201,213,224

TOPOLOGY, 76, 95, 135, 173

Transfer_Function_System, 135, 136

TransferFunction,119,121,144,145

TSTOP,29,38,42,46,130,133,157,224

Turbina, 17

TwoPins, 92, 93

Type, 75, 76

# U

UNITS, 54, 82

USE,95,106,107

# V

Validate, 28

Variable de tearing, 196

Variables algebraicas, 71, 73, 180, 200, 209

Version.el,36,107

Vistas, 23

Visual Basic, 238, 240, 241, 246, 247

Visual $\mathrm{C + + }$ ,232,233,234,235,236

VoltageConstant, 163, 165, 176

VoltageSignal, 163, 168, 169

# W

Watchvariables,32,50

WHEN,41,57,61,65

Workspace, 21, 35, 44, 116, 165

WRITE,216

# Z

ZeroPole, 119, 138

ZONE,53,54,67

![](images/0d7a65cf7499d11dd6656ee5fa6ac9f4808b44af7a3cd8740b0483b75f9eea28.jpg)

La simulación de sistemas dinámicos se ha convertido en una herramánta muy potente para el Diseño de produits en multitud de areas de la ciencia. EcosimPro es una herramánta de modelado y simulación para sistemas multidisciplinares basados en ecuaciones algebraico-diferencias y eventos discretos. Permite modelar sistemas de control, fluidos, tírmicos; mecánicos, etc.

Este libro Tiene un doble enfoque:

- Profesional, ya que supone una introduccion al modelado dinamico con EcosimPro para entornos industriales,   
- Docente, puede ser uso como material de apoyo para las asignatas relacionadas con Modelado y Simulación.

El libro muestra como realizar modelos de forma gráfica basándose en librerías que se distribuyen con la herramienta y a crear fácilmente新模式 componentes con un lenguaje orientado a objetos y acausal. Se incluyen ejemplos explicativos de los algorithmos realizados por la herramienta internamente para tener un Modelo matematico robusto y ejemplos de los resolvedores que se usan en la simulación.

Elultimate capitulo muestra como conectar los modelos desarrollados con EcosimPro conOthers entornos comoExcel, $\mathbb{C} + +$ ,etc.y poder simular desdelos mismos.

EcosimPro está sido realizada por numerousas entreprises ycentros de investigacion,destacando su eleccion como herramienta oficial de la ESA (Agencia Espacial Europea) para la simulacion de sistemas de propulsion espacial y sistemas de control ambiental en naves tripuladas.

El lector pueda descargarse de www.ecosimpro.com/download.php los ejemplos de este libro y una version gratuite de EcosimPro para practicar.

Prentice Hall es un sello editorial de

![](images/fb7f69f17f481f3800b323a2b8f94a6bcedc78a7564bde37c2277e54b6761a0f.jpg)

www.pearsoneducacion.com

![](images/48bff96b8c329627f8da6d3a946f02fa7881b9fa200f8f5dab3a900593ad1d79.jpg)