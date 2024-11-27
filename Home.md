# Bitácora de la materia Mecatrónica 2327003

## CV

* **Nombre**: Daniel C
* **Estudios**: Ingeniería en Mecatrónica 
* **Escuela**: Tecnológico de Monterrey

![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/TEC_logo.png)

### Horario
|       |    L    |    M    |    X    |    J    |
|-------|---------|---------|---------|---------|
|  9-11 |         | 2327008 |         | 2327008 |
|  11-1 | 2327003 | 2043005 | 2043005 | 2327003 |
|  1-3  | 2327033 |         | 2327033 |         |
|  3-5  | 2001003 |         | 2001003 |         |

## Bitácora

### 11/09/2024
El día de hoy vimos en gran escala como se van a manejar los proyectos, desde la conexión y uso de GitHub y VSCode, así como el uso de la wiki de GitHub
Es curioso ya que al utilizar Windows y no tener tanta experiencia en GitHub siento que estoy en cierta desventaja. 
Pero al tener bases fuertes, con un par de videos de configuración y un poco de práctica noto un avance grande.

Igual por mi parte descargue las plataformas de Arduino IDE y SolidWorks. Como tengo una nueva laptop, puedo aprovechar la instalación de softwares para reorganizar mi computadora y descargar estos 2 programas que van a ser muy útiles para diseño de partes, y pata el control, ya que tengo un Arduino UNO. 

![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/Arduino.png)
![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/SolidWorks.png)

### 16/09/2024

#### SVG

Los mapas de bits, anteriormente cada pixel representa una serie de bits almacenados que representan el color. Al hacer zoom a la pantalla, se ven los bits, con todo y suavización. 

.raw, .bin te salen tamaños y archivos gigantes, se usan en cámaras.
En un fichero comprimido se utiliza, .jpg, .gif, .png una imagen comprimida. 

Gráficos vectoriales: hacer zoom sin ver pixeles, se hacen con un procesado independiente de el hardware de la pantalla. 
Usando el centro x,y radio y grosor, se hacen cálculos matemáticos, todo se parametriza, pero hay lentitud. Solo se almacenan los parámetros.
El formato vectorial es SVG: Scalable Vector Graphing. Es un formato de texto, 

Parámetros importantes: height y width para la página + xmlns como "nombre"

* Rectángulo: width, height, x, y, fill
* Rectángulo Redondeado: width, height, x, y, fill, rx
* Circulo: cx, cy, r, fill
* Elipse: cx, cy, rx, ry, fill
* Línea: x1, x2, y1, y2, stroke
* Triangulo y polygonos: points, stroke, fill
* Polylines: points, fill stroke 
* ETC.

#### Inkscape

Dibujo 2D, se guarda en SVG, utilizado más de forma "artística" que con diseño directamente. Descargar 1.3.2
Podemos pintar cosas con figuras básicas; rectángulos y círculos. 

##### Ejemplo de dibujo:

![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L3/DibujoPrueba1_inkscape.svg)

### 18/09/2024

El formato suele dar igual por ser vectorial. Por defecto el A4. Si calcas te puede salir súper bien.

##### Reto 2: Cadena de eslabones

![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L4/Reto2_Cadena_de_eslabones.svg)

##### Reto 3: Cadena de eslabones redondeados y sin relleno
 
![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L4/Reto3_Cadena_de_eslabones_redondado_Srelleno.svg)

##### Reto 4: Objetos con círculos y sus variantes 

![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L4/Reto4_Circulos_y_variantes.svg)

##### Reto 5: Figuras geométricas

![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L4/Reto5_Figuras_Geom%C3%A9tricas.svg)

##### Reto 6: Objetos con curvas

![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L4/Reto6_Objetos%20_con_curvas.svg)

### 23/09/2024

#### Extras:
Hoy vimos muchas herramientas más de inkscape, desde snap, diferentes capas, como utilizar los nodos en letras, y como hacer objetos, así como degradados, a continuación mis notas de la clase: 

![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L5/Notas.svg)

#### Booleano y Diseño 2D con Snap: 
Dibujo de un pikachu: 
![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L5/Pikachu.svg)

##### Reto 7: Piezas de tetris

![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L5/Reto7Piezas_de_tetris.svg)

##### Reto 8: Cabeza de un robot

![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L5/Reto8Cabeza_de_un_robot.svg)

##### Reto 9: Dibuja un eslabón utilizando guías y ajustes a elementos

![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L5/Reto9Dibuja_un_eslab%C3%B3n_utilizando_gu%C3%ADas_y_ajustes_a_elementos.svg)

##### Reto 10: Eslabón con medidas

![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L5/Reto10Eslab%C3%B3n_con_medidas.svg)

##### Reto 11: Cadena cinemática

![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L5/Reto11Cadena_cinem%C3%A1tica.svg)

##### Reto 12: Calcando a Peper

![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L5/Reto12Calcando_a_Peper.svg)

### 30/09/2024

Formato fuente, no hay como tal, lo más similar es, se puede utilizar freeCAD, yo utilizaré SolidWorks, bibiloteca OCC entre solidos (C++)
Para el diseño 3D se va a utilizar SolidWorks, tengo desde antes una licencia, así como un certificado, por lo que me resultará más fácil. 

Pieza de mecano: 
Enlace: https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/La/Pieza%20de%20mecano.SLDPRT
![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L6/Pieza_de_mecano_JPG.png)

PortaUSB:
Enlace: https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L6/PortaUSB.SLDPRT
![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L6/PortaUSB_JPG.png)

### 02/10/2024

Se utilizo más la herramienta de dibujo 3D

Ejemplos de dibujos: 

#### Soporte de Celular
Enlace: https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L7/SoporteCelular.SLDPRT 
![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L7/SoporteCelularFoto.png)

#### Peón
Enlace: https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L7/PiezaAjedrez.SLDPRT
![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L7/PiezaAjedrezFoto.png)

#### Tope con Tornillo y Tuerca
Enlace: https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L7/TopeConTornilloYTuerca.SLDPRT
![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L7/TopeConTornilloYTuercaFoto.png)

### 07/10/2024

Tenemos objectos primitivos y objetos simples con el uso de la extrusión de un croquis. La forma básica es con la geometría constructiva combinada con operaciones booleanas, difícil modificación. Planos van en una hoja, se suelen usar Hojas A4 para piezas de ingeniería. En la sección de planos hay que tener en cuenta la escala que debería de tener, ya que piezas muy pequeñas no se podrían ver bien. También tener en cuenta la redundancia de la información.

Ejercicios de dibujos:

#### Ex-009 
Enlace: https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L8/EX-009.SLDPRT
Plano: https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L8/EX-009_dibujo.SLDDRW
Foto: ![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L8/EX-009_foto.png)

#### Ex-010
Enlace: https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L8/EX-010_simetria.SLDPRT
Plano: https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L8/EX-010_simetria_dibujo.SLDDRW
Foto: ![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L8/EX-010_foto.png)

### 09/10/2024

Ensambles y vista extorsionada. 

#### Ejemplo de Mesa de IKEA
Mesa Base: https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L9/Mesa_base.SLDPRT
Mesa Pata: https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L9/Mesa_pata.SLDPRT 
Ensamblaje: https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L9/Ensamblaje_mesa.SLDASM
Plano: https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L9/plano_mesa.SLDDRW
Imágenes: ![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L9/Foto_plano_mesa.png)

#### Ejemplo de vista extorsionada, grúa mecatrónica:
![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L9/Vista%20explosionada%20de%20gr%C3%BAa_page-0001.jpg)

#### Mesa de IKEA, ejercicio
Piezas: https://github.com/cebaldan5/Mecatronica-2024-2025/tree/main/L9/IKEA
Ensamblaje: https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L9/IKEA/ensamble_mesa.SLDASM
Plano: https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L9/IKEA/ensamble_mesa.SLDDRW
Imagen: ![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L9/IKEA/Imagen_mesa_IKEA.png)

### 14/10/2024

Método de inspiración, y bio inspiración. En el caso de una garra, se puede tomar inspiración de animales con pinzas ej. escarabajos, langostas, cocodrilos, cangrejos, etc. Lo más sencillo, dos dedos, con un solo movimiento, mecánica pasiva.
Foto, calcado, articulaciones, diseño sencillo de círculos y rectángulos, diseño en CAD, ensamblaje. 

#### Garra simple pasiva
Piezas: https://github.com/cebaldan5/Mecatronica-2024-2025/tree/main/L10

### 16/10/2024

Hoy vimos el proceso de desarrollo de una pinza simétrica pasiva, la cual utiliza engranes para su funcionamiento.

Pinza simple simétrica pasiva:
Ensamble: https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L11/Ensamble-barra-sim%C3%A9trica.FCStd

Imagen: ![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L11/Foto%20de%20ensamble.png)

Actualmente tengo problemas con poner limites de colisión en los ensambles, y para poder hacer dibujos en ensambles.

### 21/10/2024

Pinza de hardware. "Todo o nada"

Para estas pinzas el dibujo debe de marcar un solo grado de libertad
Utilizar pinzas con paralelogramos, permite que la pinza siempre se mantenga en vertical, 6 piezas contra 2 piezas

Pinzas con paralelogramo: https://github.com/cebaldan5/Mecatronica-2024-2025/tree/main/L12 

Imagen ![](https://github.com/cebaldan5/Mecatronica-2024-2025/blob/main/L12/Garra-paralelogramo-imagen.png)

### 23/10/2024 

99% los problemas vienen desde la conexión y los cables. El mejor amigo de esto, dentro de los multímetros es la continuidad. Recordando proyectos pasados, esta herramienta nos ayudo a determinar si ciertas soldaduras se habían realizado de manera correcta. Cálculos sencillos: encender un LED. Ley de Ohm (v=ri). GND (-), Resistencia R (〰), Voltaje, de donde viene y como se conecta. Elección de tensión, valor de resistencia, que LED. Voltaje de trabajo de arduino es de 5V usualmente, se puede dar 3.3V.

V=I.R⇒R=VI=5/20mA=250Ω⇒R=220Ω

El arduino al final, tiene resistencias de salida internas. Protoboard ⇒ Soldadura ⇒ PCB prototipo ⇒ PCB industrial

### 18/11/2025

Definiciones y Modelo, prototipos funcionales. Plataformas en transparencia, licencia creative common. 
"Cacharritos" cuadrúpedo 6 grados de libertad, unitree. Humanoide, daruin OP, desarrollo por dynamixe, motores por red. Conexión por buses ttl, Full duplex. 18-23 motores en una red. Potencia consumida por servos. USB entrega X energía máxima. Comunicación con identificación de números, motor 5 posición 4. Creación de rutinas. 25 V, batería ordenador y motores. algoritmo de caminado no es trivial. Estimación de centro de masa, cadenas cinemáticas. 

Todo lo que tienes que considerar

Motores inteligentes: firewall

Mecatrónica y robótica no son lo mismo. Mecatrónicos = todólogos.

Descripción Udrone,
problema: hambre en el mundo, problemas de cosecha, lugares con cosecha bajo el agua, algas, generar alimento. 
Someterse a Ley del mar. Oferta de restaurante solo comida del mar. 
Diseño patentado inicial 

Robots iniciales: Girona 500 (muy viejo), OceanOne (falta hidraulica), ROV (te)

2015 robusto, 1/2 implementación industrial, 500,000. 
Integración de diferentes elementos, modulares. ES279818B2

planteación desde 0. 
Arquitectura de control, 

Metodología en ingeniería y científica. Investigación a nivel doctorado, y para desarrollo ingenieril. 

Modelado: cuerpo rigido, 
modelado de un dron. 
variaciones de angulos no son las mismas 
programar calculo de autopiloto. 

n1=[x,y,z]

si el robot esta totalmente hacia abajo a arriba, cos(0) usar representación que no tenga singularidades.
lo que se hace es usar quaterniones, en lugar de matrices. Suma de 4 ángulos para la representación de un ángulo. Magnitud y ángulo. combinación de posiciones y ángulos. no x,y, ang, ang. Los quaterniones no tienen singularidades. 

Conocer la fuerza y la inercia. 
 
Mx° + Hx2 = tau, no lineal, toda la teoría no funciona. Contemplar sentido de desplazamiento, oposición de fuerzas por arrastre. 

Aerodinámicas diferentes en cada eje. Aproximación de figura. Masa añadida por estas sumergido en el agua, por mayor viscosidad. coeficiente de fricción.

efectos gravitacionales y flotación se miden con el respecto, con el inercial, no es valido sobre le cuerpo del robot. vector 3x1, congruencia de sistemas. Thrsuter Allocation matrix. 

b tao matriz de impulsores. sentido de giro de los motores. conservación de momento angular, esta induciendo un momentum al cuerpo rígido. La inducción del momento angular sea nula para poder controlar el Yaw. Vista frente Dron, (desequilibrio minimo, pero inefeiciente). re orientación, inclinación de thrusters, por el hecho de estar inclinado DJI matrix 100, propellers en 0 y 2,5°. Todo esto y no hemos diseñado el robot. 6 meses para saber variables "minimas". Requisitos de diseño detallados. 

### 20/11/2024

Mecánica, electrónica, control y programación. El control esta implícito. 
Utilizar software para industriales, el diseño mecánico detallado, hecho en autodesk inventor, fusion 360°. Licencias de emprendedores 3 años. 
Contemplar elongaciones de mangueras hidráulicas. Optimizar hasta tener la menor cantidad de errores posibles. Análisis dinámico del robot (sym escape). 
Trabajo en windows y en ubuntu. Pyvalet. Atlas se mueve predefinidos aprendidos a través de imitación y los que no, se realiza con refuerzos. Tratar la autonomía como un problema lejano. 

Centro de flotación > centro de masa. Material con menor densidad, no hay actuador de vejiga natatoria. 

Material: isotérmico, isobárico, propiedad en la cual el material modifica sus características bajo el agua: hidroscopia. (variación de masa y volumen) 
ABS, no usar al fundir, pero es higroscópico. 

Autopiloto, Sonar CHIRP, thrusters, inferir

### 25/11/2024

Diseño CAD permite ver configuraciones del robot. 
Manipulación, sistema hidráulico

Proceso:

Problema: Transferencia de potencia, de estanco a acuático. Criterios de estanqueidad IP, PWM > circuito hidráulico > poder

Testbench y validación, no funcionó tan bien en agua, quedaron burbujas en el sistema hidráulico. 

Dimensiones del brazo, alimentación de la pieza. asumes peso del robot, flotabilidad, pares de fricción y puedes dimensionar la fuerza del sistema. Relación optima entre potencia y trabajo. Al estar bajo el agua no se puede hacer análisis estático

Motores para diferentes movimientos, interés del torque, diseño electrónico inicial con Arduino. Fabricación y montaje 

pruebas con perturbaciones y trayectorias de estado. 

Controlador 1, retroalimentación de aceleración PD, responder con cambios suaves y con error mínimo, logra control preciso de cambios suaves en ángulos, pero acumulaba error. 

Controlador 2, linealización, menos perturbación pero en trayectoria no responde muy bien.

Controlador 3, de modo deslizante, garantiza error casi 0, pero no eran buenos para seguimiento de trayectoria.

Controlador 4, control geométrico, se formula el control por la obtención de proyección de orientación del robot, 

### 27/11/2024

LabVIEW, referente de instrumentación, SpaceX, interfaz grafica de QT. OpenLAB alternativa libre

OpenCV: visión artificial

mat = constructor de la clase mat, programación orientada a objetos, todo aparece con +, significa que son elementos públicos. 

donde va el software ¿? idealmente el servidor en donde va más información, usualmente en el robot

Luz como onda, ahora no particula. onda electromagnetica sin medio. En teoría da igual el medio. El agua es traicionaera, no te deja ver, se pierden las ondas electromagneticas después de 1 metro. Ponerle un cable, señales físicas. 


