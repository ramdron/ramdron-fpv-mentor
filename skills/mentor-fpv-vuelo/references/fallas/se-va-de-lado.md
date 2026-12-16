# Mi dron se va de lado

**En corto:** En Acro es normal que siga de largo: ese modo no se nivela solo. En Angle u Horizon, casi siempre es el acelerómetro sin calibrar o calibrado chueco, los sticks que no regresan al centro o la batería cargada hacia un lado.

¿Se voltea en cuanto lo despegas? Eso es otra falla: [se voltea al despegar](se-voltea.md).

## Primero: ¿en qué modo vuelas?

| Modo | ¿Debería quedarse quieto? |
|---|---|
| **Acro** | No. Mantiene la inclinación que le dejaste y sigue de largo. Es normal. |
| **Angle u Horizon** | Se nivela solo, pero **no** se queda en su lugar: el viento y el impulso lo mueven. Si se va siempre al mismo lado sin viento, algo está mal. |
| **Position Hold** (con GPS) | Sí, se queda en su lugar. Si se va, revisa el GPS: [Position Hold](../trucos/position-hold.md). |

Si no sabes cuál traes, aquí están los tres: [modos Angle, Horizon y Acro](../trucos/modos-de-vuelo.md).

## Si se va siempre al mismo lado (Angle u Horizon)

Revisa en este orden. Las pruebas con el dron conectado a la computadora se hacen **sin hélices**.

1. **Calibra el acelerómetro.** Pon el dron en una superficie **bien plana** (usa un nivel si tienes), conéctalo a Betaflight y en la pestaña **Configuración** (Setup) pulsa **Calibrar acelerómetro**. No lo muevas hasta que termine. Si lo calibraste sobre algo chueco, va a volar chueco.
2. **Revisa los sticks.** En la pestaña **Receptor**, con los sticks sueltos, Roll, Pitch y Yaw deben marcar **1500** o muy cerca. Si marcan 1480 o 1520, ajusta el subtrim del canal en tu radio (no los trims de los botones) o calibra los sticks de la radio.
3. **Revisa el modelo 3D.** En la pestaña Configuración, inclina el dron con la mano: el modelo debe moverse igual. Si se mueve al revés o girado, la controladora está montada girada y hay que corregir la **alineación de la placa** en la pestaña de configuración.
4. **Centra la batería.** Una batería corrida hacia adelante o a un lado hace que el dron tire hacia allá. Ponla al centro, donde se equilibra.
5. **Ajuste fino.** Si después de calibrar todavía se va poquito, en la CLI puedes compensarlo con `set acc_trim_roll` y `set acc_trim_pitch` (valores pequeños, de 5 en 5), y luego `save`. Prueba, ajusta y vuelve a probar.

## Si gira solito (yaw)

- **Hélices:** revisa que no estén dañadas y que cada una vaya en su motor y sentido correcto.
- **Un motor flojo o dañado:** el dron compensa con los demás y empieza a girar. Toca los motores después de volar: si uno está más caliente, revisa ese. Más en [mi dron vibra o se calientan los motores](vibra.md).
- **Motores torcidos en el brazo:** si un brazo está doblado después de un choque, el motor empuja chueco y el dron gira. Cambia el brazo.
- **Yaw en la radio:** igual que arriba, revisa en la pestaña Receptor que el Yaw suelto marque 1500.

## Ojo con esto

- **El viento cuenta.** Con aire, cualquier dron se va. Prueba en un día sin viento antes de cambiar ajustes.
- **No compenses con los trims de la radio.** Sacan el stick suelto de 1500 y en Acro el dron se va a ir girando todo el tiempo. Los trims solo sirven para regresarlo a 1500.
- Calibra el acelerómetro otra vez si cambiaste la controladora de lugar o después de un choque fuerte.

---
Fuente: https://ramdron.com/ayuda/se-va-de-lado/
