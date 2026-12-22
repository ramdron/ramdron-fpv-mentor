# No puedo cambiar el canal o la potencia del video

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** En la pestaña Puertos (o en VTX, desde Betaflight 2026.12), elige el protocolo de tu transmisor, SmartAudio o Tramp. Después carga la VTX Table que da el fabricante. Sin esa tabla, Betaflight no sabe qué canales ni qué potencias tiene.

Esto es para video **analógico y HDZero**. En DJI y Walksnail, el canal se cambia desde las gafas.

## Primero: qué dice Betaflight

Conecta la batería, sin hélices y con la antena puesta. Abre la pestaña **Video Transmitter**.

| Qué ves | Dónde buscar |
|---|---|
| **Device ready: False** | Cable o puerto |
| Está listo, pero **la tabla está vacía** | Falta la VTX Table |
| Cambia el canal, pero **no la potencia** | Valores equivocados en la tabla, o potencia baja al estar desarmado |

## Cómo arreglarlo

1. **El cable.** Debe haber uno de control entre el transmisor y un **TX** de la controladora. Muchos dicen SmartAudio, SA o IRC.
2. **El puerto.** En la pestaña **Puertos**, en ese UART, elige en **Peripherals** **TBS SmartAudio** o **IRC Tramp**, según tu transmisor. Guarda. En Betaflight 2026.12, elígelos en la pestaña **VTX**.
3. **La tabla.** Búscala en la página del fabricante con el modelo exacto. En **Video Transmitter**, cárgala con **Load from file** y guarda.
4. **Desconecta todo y vuelve a conectar.** Algunos cambios entran hasta que reinicia.

## Si la potencia no sube

- **En la mesa puede ser normal.** Si tienes **Low Power Disarm** o **Pit Mode**, se queda baja hasta que armas: [el video se calienta](vtx-se-calienta.md).
- **Los números de la tabla.** Cada versión de SmartAudio usa los suyos. Si cargaste la tabla de otro modelo, el letrero cambia y la potencia no.

## Ojo con esto

- **Nunca lo prendas sin antena.**
- Algunas tablas traen todos los canales. Usa solo los permitidos en tu país.
- ¿Volando con otros? Pónganse de acuerdo en el canal **antes** de conectar la batería, para no tapar el video de alguien en el aire.

Fuentes: Betaflight, [VTX](https://betaflight.com/docs/wiki/guides/current/VTX) y [pestaña Video Transmitter](https://betaflight.com/docs/wiki/app/vtx-tab); Oscar Liang, [SmartAudio, Tramp y VTX Table](https://oscarliang.com/smartaudio-tramp-vtx-control-vtxtables/).

---
Fuente: https://ramdron.com/ayuda/vtx-no-cambia-canal/
