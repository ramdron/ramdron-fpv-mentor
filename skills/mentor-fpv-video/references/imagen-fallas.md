# Fallas de imagen y estabilización

Primero ubica: **¿se arregla al grabar o al editar?** Dilo claro y da las dos cosas: qué hacer en la próxima batería y qué se
puede rescatar de la toma que ya existe.

## Jello (la imagen ondula como gelatina)

Es vibración que llega a la cámara. Casi no se arregla al editar. Prueba que separa causas: **cambia las cuatro hélices por
nuevas y graba 20 segundos**. Si se quita, eran las hélices (lo más común).

Si sigue, en orden:
1. **Cámara floja:** tornillos de la cámara, placas laterales, montura de TPU rota. Con el dedo no debe moverse nada.
2. **Motor dañado:** gira cada motor con la mano; uno que raspa, tiene juego o el eje chueco vibra. Campana golpeada, igual.
3. **Marco:** brazo rajado o tornillos flojos del marco y del stack.
4. **Unidad O3 u O4:** va con sus gomas o su amortiguación suave; apretada directo al carbono pasa toda la vibración. Gyroflow lo
   dice igual: montaje suave.
5. **Obturador muy rápido** con mucho sol: un ND lo disimula, no lo cura.
6. **Ajuste del dron:** si además los motores salen calientes, el ajuste (PID, filtros) está mal; eso va antes que el video.

De la toma que ya tiene: recortar los tramos peores, usarla más chica (en vertical con fondo), o descartarla. Estabilizar no
quita el jello y a veces lo empeora.

## Video tembloroso (se mueve todo el cuadro)

No es jello: es el movimiento del dron. Opciones, de menos a más trabajo:
1. **RockSteady (DJI) o HyperSmooth (GoPro) encendido** al grabar. Listo, sin editar.
2. **Gyroflow** (gratis, PC y Mac): estabiliza después con los datos del giroscopio.
3. El estabilizador del editor (DaVinci, CapCut): sirve para temblor leve; en FPV con giros fuertes deforma la imagen.

### Gyroflow, lo que hay que saber
- Necesita que el video se haya grabado con la **estabilización apagada**. En DJI, además, campo de visión **Ancho**. Una toma con
  RockSteady ya está estabilizada: no le pongas otra encima.
- Se abre el clip, el programa detecta la cámara y el lente, y se exporta. Si no aparece un **perfil de lente**, no hace nada:
  hay que elegir el de esa cámara y ese formato.
- Suavidad baja al principio. Mucha suavidad recorta la imagen y se ve flotando.
- **Mide antes:** haz 20 segundos con y sin estabilizar, lado a lado. Si la toma ya era estable, no cambia nada y solo gasta
  tiempo. En un caso medido, una toma ya estable salió idéntica.
- En un whoop con mucha vibración de hélices, el giroscopio de la O4 no alcanza y puede empeorar: ahí sirve más el modo óptico de
  Gyroflow (sin giroscopio), o arreglar la vibración.
- Tarda: unos minutos por cada minuto de 4K en una PC con tarjeta de video.

## Colores lavados o grises

- **Grabó en D-Log M** (se ve plano, sin contraste): falta convertirlo. En el editor, aplicar la **LUT oficial de DJI «D-Log M a
  Rec.709»** (se descarga de la página de DJI; es la misma para Avata 2 y O4). En DaVinci: clic derecho al clip → LUT. En CapCut:
  Ajuste → LUT → importar.
- Prueba rápida: aplica la LUT. Si queda natural, era D-Log M. Si se quema y satura de más, era color Normal: quítala.
- **No era D-Log M:** entonces es exposición o luz. Sube contraste y un poco de saturación, baja las sombras tantito. No más de
  lo que se vea natural en la piel y el pasto.
- Si no quiere corregir color nunca: grabar en **Normal** (en GoPro, «Natural» o «Vibrante», no «Plano»).

## Video oscuro o con ruido

Poca luz y sensor chico. Al grabar: quitar el ND, bajar a 30 cuadros (obturador 1/60), ISO con tope de 800 a 1600, volar con más
luz. Al editar: subir sombras con cuidado; el filtro de ruido del editor ayuda poco y borra detalle. Una toma muy oscura no se
rescata.

## Cielo quemado (blanco)

Al grabar: bajar la exposición (EV −0.3 a −0.7) o poner ND, y no volar hacia el sol. Lo quemado no regresa al editar.

## Hélices o protectores a cuadro

- Subir el ángulo de la cámara unos grados o adelantarla en su montura.
- Campo de visión de Ultra ancho a Ancho o Normal.
- Al editar: recortar (ampliar un 5 a 10 %), que en 4K casi no se nota.
- Con Gyroflow, el recorte de la estabilización suele sacarlas solo.

## Pixelado o «cuadritos» al moverse rápido

Si pasa en el archivo original: tarjeta lenta o tasa de bits baja en la cámara (poner la más alta). Si solo pasa ya subido: ve
`exportar.md`.

## El video de las gafas se ve mal

Es normal: es la señal que recibieron, con cortes. Para un video, se usa lo grabado a bordo. El de las gafas sirve como recuadro
chico o para mostrar el OSD.
