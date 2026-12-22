# Se levantó un pad de mi controladora

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Si era un pad de señal, usa otro libre y díselo a Betaflight. Si era de corriente, busca otro punto con el mismo voltaje en la placa. Raspar la pista es la última opción.

## Primero: ¿qué pad era?

Búscalo en el diagrama de tu controladora.

| Qué era | Qué hacer |
|---|---|
| **TX o RX** (receptor, GPS, video) | Usa otro UART libre |
| **5 V, 9 V o tierra** | Suelda en otro pad igual: casi siempre hay varios |
| **Señal de un motor** | Usa una salida libre y reasígnala |
| **Cámara o video analógico** | No se puede reasignar. Toca reparar la pista |
| **Batería, en el ESC** | No vueles. Cambia la placa o llévala con alguien que repare |

## El caso más fácil: otro UART

1. Suelda los cables al UART libre: TX con RX, y RX con TX.
2. En la pestaña **Puertos**, pon en el nuevo lo que tenías en el viejo. En Betaflight 2026.12, cámbialo en la pestaña de esa pieza: Receptor, GPS, OSD o VTX.
3. Apaga el viejo y guarda.

## Si era la señal de un motor

Betaflight puede usar otra salida, si tu placa tiene libre alguna como **M5** o **M6**. Se hace en la CLI con el comando `resource`.

Guarda antes un [respaldo](../trucos/respaldo-diff.md) y sigue la guía de Oscar Liang, en las fuentes: el nombre de cada salida cambia según tu placa. Después comprueba, **sin hélices**, que cada motor responda en su lugar.

## La última opción: raspar la pista

Se raspa con mucho cuidado el barniz de la línea de cobre que llegaba al pad, se le pone flux y se suelda un cable muy delgado. Puede fallar con la vibración, así que no confíes un vuelo largo a esa reparación.

## Para que no te pase otra vez

- **No jales el cable** si el estaño no está líquido del todo.
- Entra con la punta bien caliente, suelda rápido y sal. Muchos segundos a baja temperatura despegan el cobre.
- **Sujeta los cables** al frame para que no jalen de la soldadura.

## Ojo con esto

- Antes de conectar la batería, mide que no haya corto y usa un smoke stopper: [salió humo](salio-humo.md).

Fuentes: Oscar Liang, [reparar pads arrancados](https://oscarliang.com/repair-ripped-off-solder-pads/) y [reasignar salidas en Betaflight](https://oscarliang.com/betaflight-resource-remapping/).

---
Fuente: https://ramdron.com/ayuda/pad-arrancado/
