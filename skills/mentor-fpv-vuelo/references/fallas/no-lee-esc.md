# ESC Configurator no lee mis ESC

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Cierra Betaflight, abre la página en Chrome o Edge, y conecta el USB y también la batería, sin hélices. Si tu ESC es BLHeli_32, esa página no lo lee y necesitas BLHeliSuite32.

## Revisa en este orden

1. **Quita las hélices.** Vas a conectar la batería.
2. **Cierra Betaflight.** Solo un programa a la vez puede usar el puerto.
3. **Usa Chrome o Edge** en la computadora. En Firefox y Safari no funciona.
4. **Conecta el USB y luego la batería.** El USB prende la controladora, pero no los ESC. Debes oír los tonos de arranque.
5. Entra a **esc-configurator.com**, pulsa **Connect**, elige el puerto y luego **Read Settings**.

## ¿Tu ESC es compatible?

| Firmware del ESC | Con qué se abre |
|---|---|
| **BLHeli_S** y **Bluejay** | ESC Configurator |
| **AM32** | ESC Configurator |
| **BLHeli_32** | **BLHeliSuite32**, un programa de Windows |

Si no sabes cuál tienes, busca el modelo exacto de tu ESC en la página del fabricante.

## Si lee unos y otros no

- **Falta uno.** Revisa el cable entre la controladora y el ESC. Con placas separadas, revisa la señal y la tierra de ese motor.
- **¿Ese motor tampoco gira?** Puede ser el ESC: [los motores no giran](motores-no-giran.md).
- **Dice «unknown».** Desconecta todo y vuelve a intentarlo.

## Ojo con esto

- **Si no reconoce tu ESC, no adivines el modelo para actualizarlo.** Con el firmware equivocado puede quedar inservible.
- No desconectes nada mientras se actualiza. Usa una batería cargada.
- Pon un ventilador al transmisor de video mientras tanto.

Fuentes: [ESC Configurator](https://github.com/stylesuxx/esc-configurator); Oscar Liang, [conectar y actualizar un ESC BLHeli_S](https://oscarliang.com/connect-flash-blheli-s-esc/) y [Bluejay](https://oscarliang.com/bluejay-blheli-s/).

---
Fuente: https://ramdron.com/ayuda/no-lee-esc/
