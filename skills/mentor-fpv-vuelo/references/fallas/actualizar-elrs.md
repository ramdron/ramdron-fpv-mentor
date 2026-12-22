# Actualicé mi receptor ExpressLRS y ya no responde

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Casi nunca está muerto. Los receptores con chip ESP traen un modo de rescate que no se borra. Se entra con el botón o los pads BOOT y se vuelve a cargar el firmware del modelo exacto.

## Para actualizar sin problemas

1. **El modelo exacto.** Elige tu receptor por marca y nombre. Uno «parecido» es la forma más común de dejarlo sin responder.
2. **La misma versión principal en los dos.** Control y receptor en 3.x, o los dos en 4.x. Algunos receptores viejos, con chip STM32, no pasan de 3.x.
3. **Corriente segura.** Usa una batería cargada, pon un ventilador al video y no desconectes nada hasta que termine.
4. **¿Vienes de 2.x por Wi-Fi?** Pasa primero por la **2.5.2**. Si no, sale «Not Enough Space».

**Por Wi-Fi:** prende el dron con el control apagado y espera un minuto, hasta que la luz parpadee rápido. Conéctate a la red **ExpressLRS RX** (contraseña `expresslrs`), abre `10.0.0.1` y sube el archivo tal como lo bajaste, sin descomprimir.

## Si la luz quedó fija: cómo revivirlo

Se hace a través de la controladora, con ExpressLRS Configurator.

1. En Betaflight, apaga **Telemetría**, guarda y **cierra Betaflight**.
2. El receptor debe estar **apagado con el USB** y prender solo con la batería. Si prende con el USB, desconecta por ahora su cable de 5 V.
3. Mantén presionado el botón **BOOT** del receptor. Si no tiene botón, une sus dos pads **BOOT**.
4. En ExpressLRS Configurator elige tu receptor y el método **BetaflightPassthrough**, y dale a cargar.
5. Cuando salga **PASSTHROUGH DONE**, dale corriente: conecta la batería. La luz queda fija mientras carga.
6. Al terminar, desconecta todo y **suelta el BOOT o quita el puente**. Prende otra vez: la luz debe parpadear.

¿No funcionó? Queda cargarlo directo con un adaptador USB a UART (FTDI), también con BOOT presionado.

## Ojo con esto

- **Si dejas el puente en BOOT**, la luz seguirá fija y vas a creer que falló.
- Si el error habla del puerto, hay otro programa usándolo: Betaflight abierto o uno de impresión 3D, como Cura.
- ¿Solo no enlaza, pero la luz parpadea? No necesitas esto: [mi control no enlaza](no-enlaza.md).

Fuentes: ExpressLRS, [cómo revivir un receptor](https://www.expresslrs.org/quick-start/unbricking/) y [cómo actualizar](https://www.expresslrs.org/quick-start/receivers/updating/); Oscar Liang, [rescate con FTDI](https://oscarliang.com/flash-expresslrs-receivers-uart/).

---
Fuente: https://ramdron.com/ayuda/actualizar-elrs/
