# Glosario FPV

## Lo básico

- **FPV**: First Person View, vista en primera persona. Vuelas viendo en unas gafas lo que ve la cámara del dron.
- **Quad**: Cuadricóptero: un dron de cuatro motores. Casi todos los drones FPV lo son.
- **Freestyle**: Volar haciendo trucos y acrobacias, sin circuito.
- **Racing**: Carreras de drones en un circuito con puertas (gates).
- **Cinewhoop**: Dron con protectores en las hélices, pensado para grabar video cerca de personas y en interiores.
- **Tinywhoop**: Dron diminuto con protectores, ideal para aprender dentro de casa porque aguanta muchos choques.
- **Long range**: Vuelo de larga distancia, normalmente con drones de 7 pulgadas, GPS y baterías grandes.
- **Pulgadas (5", 3", 7")**: El tamaño de la hélice, que define el tamaño del dron. El de 5 pulgadas es el estándar de freestyle.
- **BNF, PNP y RTF**: BNF trae todo menos el control; PNP no trae receptor; RTF trae dron, control y gafas listos para volar.
- **Simulador**: Programa para practicar con tu control conectado por USB. Chocar ahí no cuesta nada.
- **Toothpick**: Dron ligero y sin protectores, de 2 a 3.5 pulgadas. Es rápido, silencioso y aguanta bien las caídas por su poco peso.
- **Sub-250**: Dron que pesa menos de 250 gramos listo para volar. En muchos países tiene reglas más sencillas.
- **LOS (línea de vista)**: Volar viendo el dron directamente, sin gafas.

## Las piezas del dron

- **Frame**: El marco o chasis, casi siempre de fibra de carbono. Es lo que recibe los golpes.
- **Motor brushless**: Motor sin escobillas. Se nombra con cuatro números (por ejemplo 2207) que indican el tamaño del estator.
- **KV**: Revoluciones por minuto del motor por cada volt, sin carga. Más KV gira más rápido; se elige según la batería.
- **ESC**: Electronic Speed Controller. Recibe la orden de la controladora y le da a cada motor la potencia exacta.
- **4 en 1**: Una sola placa con los cuatro ESC. Va debajo de la controladora, formando la «torre» (stack).
- **FC (controladora de vuelo)**: El cerebro del dron. Lee los sensores y tus sticks y decide qué hace cada motor.
- **AIO**: All In One: controladora y ESC en la misma placa. Común en drones pequeños.
- **Giroscopio**: Sensor de la controladora que mide cuánto gira el dron. Sin él no puede estabilizarse.
- **Hélices (props)**: Se nombran por tamaño y paso (por ejemplo 5x4.3x3). Hay unas para cada sentido de giro.
- **Capacitor**: Se suelda en la entrada de la batería para absorber picos de voltaje y limpiar el ruido del video.
- **Smoke stopper**: Protección que se conecta entre la batería y el dron al probar una reparación: corta la corriente si hay un corto.
- **XT60 / XT30**: Los conectores de batería más comunes. XT60 en drones de 5 pulgadas; XT30 en los pequeños.
- **UART**: Puerto de la controladora donde se conecta el receptor, el video digital o el GPS. Cada aparato ocupa uno.
- **Buzzer (zumbador)**: Bocina pequeña que pita para dar avisos y para encontrar el dron cuando cae.
- **GPS**: Módulo que le dice al dron dónde está. Hace falta para GPS Rescue y Position Hold.

## Baterías

- **LiPo**: Batería de polímero de litio. Da mucha corriente, pero hay que cuidarla: se daña si se descarga de más o se golpea.
- **S (4S, 6S)**: Número de celdas en serie. Cada celda da 3.7 V nominales: una 6S es de 22.2 V.
- **mAh**: La capacidad de la batería. Más mAh es más tiempo de vuelo, pero también más peso.
- **C (tasa de descarga)**: Qué tanta corriente puede entregar la batería respecto a su capacidad.
- **Voltaje de almacenamiento**: Unos 3.8 V por celda en reposo. Así se guarda una LiPo si no vas a volar en varios días.
- **Cargador balanceador**: Cargador que iguala el voltaje de todas las celdas. Es el único tipo que debes usar con LiPo.
- **Sag**: La caída de voltaje al acelerar a fondo. Entre más vieja la batería, más sag.
- **Li-Ion**: Batería de celdas cilíndricas. Da menos corriente que una LiPo pero dura más: se usa en long range.
- **LiHV**: LiPo de alto voltaje: se carga a 4.35 V por celda en lugar de 4.2 V. Necesita un cargador con ese modo.
- **Resistencia interna**: Qué tanto se opone la batería a entregar corriente. Sube con el uso; si una celda marca mucho más que las otras, la batería ya está cansada.
- **Voltaje mínimo**: El punto en que debes aterrizar: alrededor de 3.5 V por celda en vuelo. Si al medirla en reposo queda debajo de ahí, volaste de más.

## Control y radio

- **Radio / control (TX)**: El control que tienes en las manos. Manda tus movimientos al dron.
- **Receptor (RX)**: La plaquita en el dron que escucha a tu control.
- **ELRS (ExpressLRS)**: Sistema de radio de código abierto, barato y de mucho alcance. Es el más usado hoy.
- **Crossfire**: Sistema de radio de TBS en 900 MHz, muy usado en long range.
- **Bind (enlazar)**: Emparejar tu control con el receptor. En ELRS se hace con una frase de enlace.
- **Gimbals / sticks**: Las dos palancas del control. Los de efecto Hall son más precisos y duran más.
- **Modo 2**: La configuración más común: acelerador y giro (yaw) a la izquierda; pitch y roll a la derecha.
- **Throttle, yaw, pitch y roll**: Acelerador, giro sobre su eje, inclinación al frente o atrás e inclinación a los lados.
- **EdgeTX**: El sistema que usan casi todos los controles actuales, como los de RadioMaster.
- **Failsafe**: Lo que hace el dron cuando pierde la señal del control: caer, o regresar si tiene GPS Rescue.
- **RSSI y LQ**: Indicadores de la fuerza y la calidad del enlace con tu control. Si bajan mucho, regrésate.

## Video

- **Gafas (goggles)**: La pantalla que te pones para ver la cámara del dron en vivo.
- **VTX**: Transmisor de video del dron. Nunca lo enciendas sin antena.
- **Analógico**: Video barato y con casi cero retraso. La imagen se llena de nieve poco a poco al perder señal.
- **Digital (DJI, Walksnail, HDZero)**: Video en alta definición. Se ve mucho mejor, pero cuesta más y cada sistema solo funciona con sus propias gafas.
- **Latencia**: El retraso entre lo que pasa y lo que ves en las gafas. Mientras menos, mejor.
- **OSD**: On Screen Display: los datos que ves encima de la imagen, como batería, tiempo y avisos.
- **mW (potencia)**: La potencia del transmisor de video. Más potencia alcanza más lejos, pero calienta más.
- **Pit mode**: Modo de potencia mínima del VTX, para no interferir a otros pilotos mientras estás en tierra.
- **Canal y banda**: La frecuencia en la que transmite el VTX. Gafas y dron deben estar en la misma.
- **Antenas RHCP / LHCP**: Polarización circular derecha o izquierda. Las del dron y las de las gafas deben ser del mismo tipo.
- **DJI O3 y O4**: Las unidades de video digital de DJI que van en el dron. Transmiten a las gafas y también graban el vuelo.
- **Gyroflow**: Programa libre que estabiliza el video usando los datos del giroscopio de la cámara.
- **Filtro ND**: «Lentes oscuros» para la cámara. Deja pasar menos luz para que el video se vea con movimiento suave y no entrecortado.
- **D-Log M**: Perfil de color plano de DJI. El video sale grisáceo para que puedas darle color después en edición.

## Betaflight y modos de vuelo

- **Betaflight**: El programa (firmware) que corre en la controladora de casi todos los drones FPV.
- **Betaflight Configurator**: La aplicación de computadora con la que configuras el dron por USB.
- **CLI**: La línea de comandos de Betaflight, para ajustes avanzados y para respaldar tu configuración.
- **Armar / desarmar**: Activar o apagar los motores con un switch. Desarmado, el dron no puede arrancar.
- **Acro**: Modo manual: el dron no se nivela solo y mantiene la inclinación que le des. Es el modo del FPV.
- **Angle**: Modo que nivela el dron solo al soltar los sticks y limita la inclinación. Útil para empezar.
- **Horizon**: Como Angle, pero permite dar la vuelta completa si llevas el stick al tope.
- **Airmode**: Mantiene el control del dron aunque bajes el acelerador a cero en pleno vuelo.
- **Modo tortuga**: Voltea el dron cuando queda boca abajo después de un choque.
- **GPS Rescue**: Regresa el dron hacia ti cuando pierde la señal. Necesita GPS.
- **Position Hold**: Mantiene el dron en su lugar con GPS aunque sueltes los sticks.
- **DShot**: El protocolo digital con el que la controladora le habla a los ESC.
- **DShot Beacon**: Hace pitar los motores para encontrar el dron cuando cae en el pasto.
- **PID**: Los tres valores con los que Betaflight corrige el vuelo. Ajustarlos se llama «tunear».
- **Rates**: Qué tan rápido gira el dron según cuánto mueves el stick.
- **Presets**: Configuraciones ya hechas (de PID, radio, video) que se cargan desde Betaflight Configurator.
- **Blackbox**: La grabación de datos del vuelo, para analizar vibraciones y afinar el dron.
- **Prop wash**: Vibración que aparece al bajar sobre tu propio aire turbulento, sobre todo al salir de un giro.
- **Bluejay y AM32**: Firmware libre para los ESC. Bluejay es para los ESC de 8 bits (BLHeli_S); AM32, para los de 32 bits.
- **DShot bidireccional**: El ESC le regresa a la controladora las revoluciones de cada motor. Hace falta para el filtro RPM.
- **Filtro RPM**: Filtro que quita la vibración de los motores usando sus revoluciones reales. El dron vuela más limpio y los motores se calientan menos.
- **Filtros**: Limpian el ruido del giroscopio antes de que llegue a los motores. De más, el dron responde tarde; de menos, los motores se calientan.
- **Feedforward**: Hace que el dron reaccione en cuanto mueves el stick, sin esperar a que haya error que corregir.
- **Diff**: Comando del CLI que muestra solo lo que cambiaste de la configuración. Es la forma de respaldarla.

## Trucos de vuelo

- **Roll**: Vuelta completa hacia un lado, sobre el eje que va de la cola a la nariz.
- **Flip**: Vuelta completa hacia adelante o hacia atrás.
- **Power loop**: Círculo vertical grande: subes, pasas invertido por arriba de un objeto y bajas del otro lado.
- **Split-S**: Medio roll hasta quedar invertido y luego medio giro hacia abajo. Sirve para cambiar de dirección perdiendo altura.
- **Dive**: Clavado: bajar casi en vertical pegado a un edificio, un árbol o una pared.
- **Órbita**: Dar la vuelta alrededor de un objeto sin dejar de apuntarle con la cámara.

## Taller

- **Estañar**: Poner una capa de soldadura en el cable y en el pad antes de unirlos. Así la soldadura queda firme a la primera.
- **Flux**: Pasta o líquido que ayuda a que la soldadura fluya y pegue bien.
- **Continuidad**: Prueba con el multímetro que pita si dos puntos están unidos. Se usa para buscar cortos antes de conectar la batería.
- **Flashear**: Instalar o actualizar el firmware de la controladora, los ESC, el receptor o el control.
- **Modo DFU**: Modo en el que la controladora espera firmware nuevo por USB. Se entra con el botón «boot» o desde Betaflight.

---
Fuente: https://ramdron.com/glosario/
