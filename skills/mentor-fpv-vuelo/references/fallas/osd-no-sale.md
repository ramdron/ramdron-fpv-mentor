# No me salen los datos en las gafas

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** En analógico, el video tiene que pasar por la controladora, y el formato debe ser PAL o NTSC, no HD. En digital, falta activar VTX (MSP + Displayport) en el puerto de tu unidad de video, o encender el OSD en las gafas.

Esos datos encimados se llaman **OSD**. ¿No ves ni la cámara? Eso es otra falla: [no tengo video en las gafas](sin-video.md).

## Primero, para los dos

- En la pestaña **Configuración** de Betaflight, revisa que **OSD** esté activado.
- En la pestaña **OSD**, revisa que los datos que quieres estén marcados en el perfil activo.
- ¿Desaparecieron al actualizar? El firmware se cargó sin esa parte. Cárgalo otra vez con la opción de OSD: **analógico** u **HD**, según tu video. Haz antes tu [respaldo](../trucos/respaldo-diff.md).

## Si tu video es analógico

1. **El cable.** La cámara va al pad **Vin** de la controladora, y del pad **Vout** sale al VTX. Si la cámara va directo al VTX, no hay datos.
2. **El formato.** En la pestaña OSD, pon **Video Format** en Auto, PAL o NTSC. Si quedó en HD, no se ve.
3. **Letras V o símbolos raros.** Faltan las letras en el chip. Quita las hélices, conecta la batería, abre **Font Manager** y pulsa **Upload Font**.

Algunas controladoras hechas solo para video digital no traen el chip del OSD analógico. Revísalo en la página de tu placa.

## Si tu video es digital

1. **Los cables.** El TX de la unidad de video va al RX de la controladora, y el RX al TX. Van cruzados.
2. **El puerto.** En la pestaña **Puertos**, elige **VTX (MSP + Displayport)** en ese UART. En Betaflight 2026.12, elige el puerto y el protocolo en la pestaña **OSD**; ya no hace falta configurar el VTX para ver los datos.
3. **El formato.** En la pestaña OSD, pon **Video Format** en **HD**.
4. **Las gafas.** En las DJI FPV originales activa **Custom OSD**. En las Goggles 2, pon **Canvas Mode** en **HD OSD**.

## Si salen cortados

Acerca los datos al centro en la pestaña OSD y ve moviéndolos hacia la orilla. Lo que ves en la computadora no siempre coincide con tus gafas. En Walksnail también puedes mover **OSD Position** en el menú de las gafas.

## Ojo con esto

- El VTX se calienta rápido en la mesa. Haz pruebas cortas y ponle un ventilador.
- Nunca lo enciendas sin antena.

Fuentes: Betaflight, [pestaña OSD](https://betaflight.com/docs/wiki/app/osd-tab) y [solución de problemas](https://betaflight.com/docs/wiki/getting-started/troubleshooting); Oscar Liang, [cómo configurar el OSD](https://oscarliang.com/betaflight-osd/).

---
Fuente: https://ramdron.com/ayuda/osd-no-sale/
