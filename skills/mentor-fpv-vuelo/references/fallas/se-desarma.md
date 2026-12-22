# Mi dron se desarma solo en el aire

**En corto:** Fíjate qué hizo al caer. Si pitó y salió FAILSAFE, perdió la señal del control. Si se apagó todo de golpe (también el video), se fue la corriente. Si pasó al mover un switch, revisa el rango de ARM en la pestaña Modos.

¿Los motores siguen girando pero el dron se cae o da tumbos? Eso no es desarme: es un motor que pierde el paso o una hélice suelta. Revisa [mi dron vibra o se calientan los motores](vibra.md).

## Primero: qué pasó justo al caer

| Lo que viste | Qué fue | Dónde buscar |
|---|---|---|
| Salió **FAILSAFE** o **RXLOSS** en las gafas, o pitó al caer | Perdió la señal del control | Enlace, antena del receptor, alcance |
| Se fue **el video también**, todo se apagó | Se cortó la corriente o la controladora se reinició | Conector, soldaduras, batería |
| Pasó **al mover un switch** (modos, beeper, tortuga) | El rango de ARM choca con otro switch | Pestaña Modos |
| Pasó al **dar un acelerón fuerte** con la batería ya baja | El voltaje se cayó y la controladora se reinició | Batería, capacitor |
| Se apagó justo **al despegar** y salió **RUNAWAY** | La protección contra arranques sin control | Hélices, sentido de motores, alineación de la placa |

¿No sabes qué letrero salió? Búscalo en [¿Qué significa este letrero?](../letreros.md).

## Si fue la señal (failsafe)

1. **Antena del receptor.** Que esté sana, bien conectada y fuera del frame, no pegada a la fibra de carbono ni a la batería.
2. **Alcance.** Vuelve a volar más cerca y sin cosas en medio. Si en tu radio tienes telemetría, pon un aviso de calidad de enlace (LQ o RSSI) para saber cuándo regresar.
3. **Receptor bien alimentado.** Si se reinicia con los acelerones, también pierde la señal: revisa su soldadura de 5 V y tierra.
4. **Configura qué hace al perder señal**, para que no se caiga como piedra si fue un instante: [Failsafe: qué hace tu dron si pierdes la señal](../trucos/failsafe.md).

## Si fue el switch de armado

- En la pestaña **Modos**, revisa que el rango de **ARM** no se encime con el de otro switch y que la barrita amarilla quede **bien adentro** del rango, no en la orilla.
- En la pestaña **Receptor**, mueve el switch de armado: el canal debe ir derecho de un valor al otro, sin brincos.
- Si usas un switch de 3 posiciones para armar, cámbialo a uno de 2: es fácil dejarlo a medias.

## Si fue la corriente

1. **Conector de la batería.** Muévelo con el dron conectado (sin hélices): si parpadea el video o se reinicia, está flojo o tiene una soldadura fría. Cámbialo o vuelve a soldar.
2. **Capacitor** en las terminales de la batería del ESC. Ayuda a que los picos de voltaje no reinicien la controladora.
3. **Batería.** Una LiPo vieja o inflada se cae de voltaje en cuanto le pides fuerza. Si pasa siempre con la misma, retírala: [mi batería se infló](bateria-inflada.md).
4. **No la exprimas.** Aterriza cuando salga LAND NOW: [batería baja, tu dron te avisa solito](../trucos/bateria-baja.md).

## Cómo saber el motivo exacto

- Al desarmar, Betaflight guarda el motivo. Si grabaste con la **Blackbox**, ábrela en la pestaña **Blackbox** de la app de Betaflight: el evento de desarme dice por qué fue.
- Si se reinició la controladora, en la grabación de las gafas verás que el OSD desaparece y vuelve a empezar.

## Ojo con esto

- Después de una caída así, revisa hélices, brazos y motores antes de volver a volar.
- No le quites protecciones (como la de RUNAWAY) para «arreglarlo»: están para que el dron no se lance solo.

---
Fuente: https://ramdron.com/ayuda/se-desarma/
