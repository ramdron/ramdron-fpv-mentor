# Mi radio dice Switch Warning

**En corto:** Un switch no está en la posición de arranque. Muévelo como te indica la pantalla y el aviso se va. Si te pide una posición que no quieres, cámbiala en los ajustes del modelo.

## Qué te está diciendo

Al cargar un modelo, EdgeTX revisa que los switches estén en su posición segura. La más importante es la del **armado**. Si lo dejaste activado, te avisa antes de que conectes el dron.

1. Mira qué switch marca la pantalla: **SA**, **SB**, **SC**…
2. Muévelo a la posición que te pide.
3. ¿Dice **Throttle**? Baja el acelerador hasta el fondo.

## Si te pide una posición equivocada

Cambia lo que la radio espera:

1. Entra a los ajustes del modelo, a la página **Setup**.
2. Busca **Pre-start Checks**. En las de pantalla en blanco y negro, el renglón es **S-Warning**.
3. Pon todos los switches **como quieres que estén al encender**, con el armado apagado.
4. Con esa parte seleccionada, **deja presionado Enter**. La radio copia las posiciones de ese momento.

También puedes elegir uno por uno. Con cada toque cambia de posición, hasta llegar a no revisarlo.

Repítelo en cada modelo, porque **cada uno tiene los suyos**.

## Si empezó al actualizar a EdgeTX 2.12

Hay una falla reportada de la **2.12.0 a la 2.12.4**. Al abrir un modelo viejo, la radio lee mal las posiciones guardadas y pide cosas imposibles, como dejar en medio un botón que no tiene medio.

Se arregla con los mismos pasos: fija otra vez las posiciones y quita el aviso del botón. Después revisa si ya hay una versión más nueva.

## ¿Lo puedo quitar?

Se puede, pero **deja siempre el del switch de armado y el del acelerador**. Quita solo los de switches que no importan, como el del buzzer.

## Ojo con esto

- **No te acostumbres a saltarte el aviso.** El día que sea el switch de armado, te va a evitar un accidente.
- Enciende siempre la radio **antes** de conectar la batería del dron.
- ¿La radio está bien, pero el dron no arma? Es otra cosa: [mi dron no arma](no-arma.md).

Fuentes: EdgeTX, [revisiones al encender, pantalla a color](https://manual.edgetx.org/color-radios/model-settings/model-setup/preflight-checks), [pantalla en blanco y negro](https://manual.edgetx.org/bw-radios/model-select/setup) y [reporte de la 2.12](https://github.com/EdgeTX/edgetx/issues/7901).

---
Fuente: https://ramdron.com/ayuda/switch-warning/
