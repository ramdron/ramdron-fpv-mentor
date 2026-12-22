# Se rompió el puerto USB de mi controladora

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Si todavía vuela, no la tires. Con un adaptador USB a UART, barato, puedes entrar a Betaflight por un puerto libre de la controladora que tenga MSP activado.

## Primero: ¿sí es el puerto?

Prueba con otro cable que pase datos y otro puerto de la computadora. Si el conector está completo y firme, empieza por aquí: [la computadora no reconoce mi dron](pc-no-lo-reconoce.md).

## Entrar a Betaflight sin el USB

Necesitas un adaptador **USB a UART** (busca **FTDI** o **CP2102**) y soldar cuatro cables a un puerto libre de la controladora.

| Adaptador | Controladora |
|---|---|
| TX | **RX** |
| RX | **TX** |
| 5V | 5V |
| GND | GND |

1. **Sin batería**, suelda los cables. TX y RX van **cruzados**.
2. Usa un puerto donde no haya nada más conectado: ni receptor, ni GPS, ni video.
3. Conecta el adaptador a la computadora y elige su puerto en Betaflight.

Muchas controladoras nuevas traen **MSP** activado en el **UART1**, y por ahí se entra directo. Si no responde, prueba otro puerto libre.

## Si ningún puerto responde

Betaflight tiene una guía para cargar un firmware de rescate por **UART1** o **UART3**, con el botón BOOT y STM32CubeProgrammer. **Borra toda tu configuración** y es para alguien con práctica. Está en las fuentes de abajo.

Si no tienes con qué hacerlo o la placa tiene más daños, cambiar la controladora sale mejor.

## Para que no te pase otra vez

- Sostén el conector con los dedos al meter y sacar el cable, y nunca jales del cable.
- Un cable USB **en ángulo** o un adaptador magnético que pase datos le quitan esfuerzo al puerto.
- **Activa MSP en un puerto libre desde ahora**, mientras el USB sirve. Si un día se rompe, ya tienes por dónde entrar. En Betaflight 2026.12 se hace en la CLI: si tu puerto libre es el 3, escribe `set msp_1_uart = UART3` y luego `save`.

## Ojo con esto

- Revisa que el conector roto no deje pedacitos de metal tocando la placa: pueden hacer un corto.
- No conectes el adaptador y la batería al mismo tiempo si el cable de 5 V está puesto.

Fuentes: Betaflight, [rescate con USB roto](https://betaflight.com/docs/wiki/guides/current/Broken-USB-Rescue); Oscar Liang, [conectar una controladora con el USB roto](https://oscarliang.com/connect-fc-broken-usb/).

---
Fuente: https://ramdron.com/ayuda/usb-roto/
