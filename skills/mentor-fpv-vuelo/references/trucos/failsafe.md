# Failsafe: qué hace tu dron si pierdes la señal

**En corto:** Cómo funciona el failsafe de Betaflight en dos etapas, cómo elegir Drop o GPS Rescue y la prueba sin hélices que casi nadie hace.

## Qué problema resuelve

Si se corta la señal del radio, el dron ya no recibe tus comandos. El failsafe decide qué hace en ese momento: esperar a que vuelva la señal, apagarse o regresar a casa. Si está mal configurado, el dron puede seguir volando solo con el último gas que le diste.

## Cómo funciona: dos etapas

1. **Etapa 1.** En cuanto deja de recibir datos, Betaflight pone los sticks al centro y el gas en cero, y espera. Esa espera es el **guard time**: en Betaflight 4.5 son **1,5 segundos** (en 4.4 era 1 segundo).
2. Si la señal regresa en ese tiempo, recuperas el control y no pasa nada.
3. **Etapa 2.** Si no regresa, entra el procedimiento que elijas: Drop, Land o GPS Rescue.

## Error 1: el receptor

Todo esto solo funciona si el receptor **deja de mandar datos** al perder la señal. Si el receptor tiene su propio failsafe con valores fijos, Betaflight cree que todo va bien y nunca se entera.

- **ELRS y CRSF:** ya viene bien, al perder el enlace el receptor se calla. Confírmalo en tu receptor.
- **Receptores SBUS o PPM:** busca en su manual la opción sin pulsos («no pulses» o «hold off»).

## Cómo configurarlo

1. Conecta el dron por USB **sin hélices** y abre Betaflight Configurator.
2. Abre la pestaña **Failsafe** (activa el modo experto si no la ves).
3. En **Failsafe procedure** (etapa 2) elige una opción:
   - **Drop:** apaga los motores y el dron cae. Es la de fábrica y la más segura cerca de gente.
   - **Land:** baja con un gas fijo. Betaflight mismo no la recomienda.
   - **GPS Rescue:** si tu dron trae GPS, regresa a casa solo y aterriza.
4. Si tu dron no tiene GPS, déjalo en **Drop**.
5. Pulsa **Guardar**.

Los nombres de las opciones pueden cambiar un poco según la versión de Betaflight Configurator o de la App.

## Error 2: GPS Rescue sin satélites

**Espera 10 satélites o más antes de armar.** De fábrica, Betaflight te deja armar con 8, pero entre más tengas, más seguro es el regreso. Míralo en el OSD. Sin satélites no hay punto de casa y el dron no sabe a dónde regresar. Pruébalo primero con un switch, cerca y sobre pasto. Más detalles en [GPS Rescue](gps-rescue.md).

## Error 3: no probarlo

1. **Sin hélices**, conecta la batería y arma.
2. Sube tantito el gas y **apaga el módulo del radio**. No el radio completo, solo el módulo TX.
3. En el OSD verás **RXLOSS** y después **!FS!**. Los motores se paran y el dron se desarma.
4. Prende el módulo otra vez. Para volver a armar, primero baja el switch de armado.

Si viste todo eso, tu failsafe funciona.

## Repaso

- Receptor que se calla al perder la señal.
- Etapa 2 bien elegida: Drop sin GPS, GPS Rescue con GPS.
- 10 satélites o más antes de armar si usas GPS Rescue.
- La prueba sin hélices, hecha.

Fuentes: documentación de Betaflight sobre [Failsafe](https://betaflight.com/docs/wiki/guides/current/Failsafe) y [GPS Rescue](https://betaflight.com/docs/wiki/guides/current/GPS-Rescue).

---
Fuente: https://ramdron.com/trucos/failsafe/
