# Mi tira de LEDs no prende

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Revisa tres cosas: que el firmware incluya LED Strip, que el cable llegue al lado DIN de la tira y que le hayas dicho a Betaflight cuántos LEDs hay. Si parpadean o cambian de color, puede ser el voltaje.

## 1. ¿Es la tira correcta?

Debe ser **programable, de 5 V**, tipo **WS2812** o parecida. Las tiras comunes, donde todos los LEDs muestran el mismo color, no funcionan en ese pad.

## 2. ¿Está incluida en tu firmware?

En las versiones nuevas de Betaflight, **LED Strip es opcional**. Si no la elegiste al cargar el firmware, no va a prender.

1. Saca un [respaldo](../trucos/respaldo-diff.md).
2. En **Actualizar firmware**, agrega **LED Strip** en las opciones.
3. Carga el firmware y regresa tu configuración.

## 3. ¿Está activada?

En **Configuración**, dentro de otras funciones, activa **LED_STRIP** y guarda. Si **se apaga sola** al reiniciar, choca con otra función o el firmware no la incluye.

## 4. Los cables

| Tira | Controladora |
|---|---|
| **5V** | 5V |
| **GND** | GND |
| **DIN** o **DI** | Pad **LED** |

- La tira **tiene dirección**. Si soldaste en **DOUT**, no funciona. Sigue la flecha.
- Para unir otra tira, va de **DOUT** a **DIN**.
- Prueba con la batería puesta: en algunas placas el USB no alimenta los 5 V de los accesorios.

## 5. Dile cuántos LEDs hay

Este paso se olvida mucho. En la pestaña **LED Strip**:

1. Activa **Wire Ordering Mode**, el modo para ordenar los cables.
2. Marca un cuadro por cada LED, empezando por el más cercano a la controladora.
3. Apaga ese modo, elige los LEDs y ponles **color**.
4. Guarda.

¿No ves la pestaña? Activa el **modo experto**.

## Si prenden, pero mal

- **Rojo y verde cambiados:** prueba el otro orden en la CLI con `set ledstrip_grb_rgb = RGB` y luego `save`. Si estaba en RGB, usa `GRB`.
- **Parpadean o cambian solos:** la controladora manda 3.3 V y la tira espera más. Betaflight recomienda bajar la corriente de la tira a **4.7 V**, con un diodo en su cable de 5 V.
- **Solo prenden los primeros:** Betaflight maneja 32. Hay una opción de 64 en las versiones nuevas.

## Ojo con esto

- Cada LED en blanco gasta más corriente. Revisa cuánta entrega tu salida de 5 V: si la sobrecargas, puede apagar otras piezas.
- Aísla las soldaduras. **El carbono conduce electricidad.**

Fuentes: Betaflight, [tira de LEDs](https://betaflight.com/docs/wiki/guides/current/LED-Strip-Functionality) y [preguntas frecuentes](https://betaflight.com/docs/wiki/guides/current/FAQ); Oscar Liang, [configurar los LEDs](https://oscarliang.com/setup-led-betaflight/).

---
Fuente: https://ramdron.com/ayuda/leds-no-prenden/
