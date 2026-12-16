# Mi dron pita y no sé por qué

**En corto:** Los tonos al conectar la batería son normales: los hace el ESC. Un pitido cada pocos segundos en el suelo es que el ESC no recibe señal o el dron está esperando. Un pitido sin parar casi siempre es que no hay señal del control, que la batería está baja o que activaste el beeper para encontrarlo.

Los pitidos salen de dos lugares: del **buzzer** (una bocinita en la controladora, si tu dron la tiene) o de los **motores**, que el ESC usa como bocina. Pon la oreja cerca para saber de dónde sale.

**¿Tu Tinywhoop no trae buzzer?** Es común en los más chicos. Los pitidos que oyes salen de los motores, y puede que no te avise cuando la batería está baja: guíate por el voltaje en las gafas. Para encontrarlo si se cae, activa el [DShot Beacon](../trucos/dshot-beacon.md).

## Qué quiere decir cada pitido

| Cuándo pita | Qué quiere decir | Qué hacer |
|---|---|---|
| **Al conectar la batería**, una melodía corta | El ESC arrancó bien. Es normal. | Nada. Si faltan los últimos tonos, revisa [los motores no giran](motores-no-giran.md). |
| **Cada pocos segundos**, con el dron quieto en el suelo | El ESC no recibe señal de la controladora, o lleva un rato sin armarse | Si después de unos minutos sin volar empieza a pitar, es normal. Si pita desde el inicio, revisa el cable entre controladora y ESC. |
| **Sin parar**, y no responde a los sticks | No le llega la señal del control (RXLOSS) | Prende tu radio primero y revisa el enlace: [mi control no enlaza](no-enlaza.md). |
| **Sin parar** y fuerte, cuando tú lo activaste | Es el beeper o el DShot Beacon para encontrarlo | Bájale al switch. Así se usa: [DShot Beacon](../trucos/dshot-beacon.md). |
| **Rápido e intermitente** al volar o al conectar | Batería baja | Aterriza y cambia de batería: [batería baja](../trucos/bateria-baja.md). |
| **Unos pitidos al conectar el USB o la batería** | La controladora está calibrando el giroscopio | Déjalo quieto unos segundos. |
| **Un pitido al armar o desarmar** | Confirmación | Normal. |

## Si el pitido te molesta

En Betaflight, pestaña **Configuración**, sección **Beeper**, puedes elegir en qué casos suena. Deja activos por lo menos **RX_LOST** y **RX_LOST_LANDING** (sin señal y failsafe) y **BAT_LOW** y **BAT_CRIT_LOW** (batería baja): son los que te salvan el dron. Los nombres pueden cambiar un poco según la versión de Betaflight Configurator.

## Ojo con esto

- **Si pita y huele a quemado**, desconecta la batería de inmediato.
- Un ESC que **pita y se calienta** sin armar puede tener un corto: desconecta y revisa soldaduras.
- No le quites el buzzer al dron: si cae en el pasto, es lo que te ayuda a encontrarlo.

---
Fuente: https://ramdron.com/ayuda/pita/
