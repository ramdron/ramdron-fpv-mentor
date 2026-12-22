# Mis sticks no llegan a 1000 y 2000

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Centra los trims y calibra los sticks de tu radio moviéndolos en cruz, no en círculos. Si todavía se quedan cortos, ajusta Min y Max en la pantalla Outputs de EdgeTX.

Se nota porque el dron no arma, le falta fuerza al máximo o gira despacito él solo.

## 1. Centra los trims

Los trims son los botoncitos junto a los sticks. Con un toque accidental se mueve el centro. Púlsalos hasta que tu radio avise que están al centro.

## 2. Calibra los sticks

En radios con EdgeTX:

1. Entra a **Radio Settings > Hardware > Calibration**.
2. Mueve cada stick **de lado a lado y de arriba abajo**. No hagas círculos: el manual de EdgeTX pide que no.
3. Llega a los topes con presión normal, sin apretar.

## 3. Ajusta los extremos

Conecta el dron a Betaflight, abre la pestaña **Receptor** y ten a la vista los números.

1. En tu radio entra a **Model Settings > Outputs**.
2. En roll, pitch y yaw ajusta el centro hasta leer **1500**. El acelerador no lo necesita.
3. Ajusta **Min** y **Max** de cada canal hasta leer cerca de **1000** y **2000**. Entre 988 y 1000 abajo, y entre 2000 y 2012 arriba, está bien.
4. Si no te alcanza, activa **Extended Limits**.

## 4. Si nada de eso funciona

Si ya calibraste y los números siguen brincando o cortos, el mecanismo del stick puede estar gastado.

## Ojo con esto

- Lo que cambias en **Outputs** afecta a todos los drones que usen ese mismo modelo en tu radio.
- Al terminar, confirma que con el gas abajo marque menos de **1050**. Si no, el dron [no arma](no-arma.md).

Fuentes: manual de EdgeTX, [calibración](https://manual.edgetx.org/color-radios/radio-settings/hardware) y [Outputs](https://manual.edgetx.org/color-radios/model-settings/inputs-mixes-and-outputs/outputs); Oscar Liang, [extremos y centro en EdgeTX](https://oscarliang.com/adjust-tx-channel-mid-end-point/).

---
Fuente: https://ramdron.com/ayuda/sticks-no-llegan/
