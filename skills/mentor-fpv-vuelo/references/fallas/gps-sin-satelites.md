# Mi GPS no encuentra satélites

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Sácalo a cielo abierto y espera unos minutos, sobre todo la primera vez. Si con el video apagado encuentra satélites y con el video prendido no, el GPS está demasiado cerca del VTX o de su antena.

## Primero: mira el ícono del GPS en Betaflight

| Ícono | Qué quiere decir | Dónde buscar |
|---|---|---|
| **Gris** | El dron no se comunica con el GPS | Cables y configuración |
| **Rojo** | Sí se comunica, pero no tiene satélites | Lugar, posición e interferencia |

## Si está en gris

1. **Cables cruzados.** El TX del GPS va al RX de la controladora, y el RX al TX.
2. **Puerto.** En la pestaña **Puertos**, elige **GPS** en **Sensor Input**, a **57600**. En Betaflight 2026.12, elige el puerto en la pestaña **GPS**.
3. **Pestaña GPS.** Actívalo con protocolo **UBLOX** y configuración automática.
4. **Corriente.** Algunas controladoras no le dan corriente al GPS solo con USB. El pad **4V5** sí prende con USB.
5. **¿Se desactiva solo al guardar?** El firmware se cargó sin GPS. Cárgalo otra vez con esa opción.

## Si está en rojo

1. **Cielo abierto.** Bajo techo casi nunca agarra. Tampoco junto a paredes altas.
2. **Paciencia la primera vez.** En un lugar nuevo tarda varios minutos.
3. **Cara al cielo.** El cuadrito de cerámica va hacia arriba, sin batería, cables ni carbono encima.
4. **Lejos del video.** El VTX y su antena tapan la señal, que es muy débil. En una prueba de Oscar Liang con una DJI O4, el GPS pegado a las antenas se quedó en 8 satélites. Al moverlo al frente del dron llegó a 29.

**La prueba para confirmarlo:** aliméntalo solo por USB, con el VTX apagado. Si así agarra rápido y con la batería no, muévelo hacia el frente o más arriba.

## Ojo con esto

- Si usas [GPS Rescue](../trucos/gps-rescue.md): **espera 10 satélites o más antes de armar.** De fábrica, Betaflight te deja armar con 8, pero entre más tengas, más seguro es el regreso. Con menos, el punto de regreso puede quedar mal.
- Si esperas con la batería puesta, pon el VTX en potencia baja: quieto se calienta rápido.

Fuentes: Betaflight, [GPS](https://betaflight.com/docs/wiki/guides/current/Gps) y [GPS Rescue](https://betaflight.com/docs/wiki/guides/current/GPS-Rescue); Oscar Liang, [prueba del Explorer LR4 con O4](https://oscarliang.com/flywoo-explorer-lr4-o4-wide/).

---
Fuente: https://ramdron.com/ayuda/gps-sin-satelites/
