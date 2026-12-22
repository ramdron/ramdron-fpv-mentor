# La computadora no reconoce mi dron

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Prueba con otro cable USB. Muchos solo sirven para cargar y no pasan datos, por eso prenden las luces y nada más. Si con otro cable sigue igual, cierra los programas que usan el puerto y revisa los drivers de Windows.

## Revisa en este orden

1. **Otro cable.** Usa uno que ya hayas usado para pasar archivos de un celular a la computadora.
2. **El puerto correcto.** En drones con video digital hay dos USB: el de la controladora y el de la unidad de video. Betaflight necesita el de la controladora.
3. **Directo a la computadora.** Sin hub ni extensiones.
4. **Cierra otros programas.** Los de impresión 3D (como Cura), INAV y los configuradores de ESC se quedan con el puerto aunque estén minimizados.
5. **Dale permiso al navegador.** Si usas Betaflight en Chrome o Edge, la primera vez pulsa la flecha debajo del logo y elige **I can't find my USB device**.

## Si Windows no lo instala bien

1. Cierra Betaflight.
2. Abre **ImpulseRC Driver Fixer** y conecta el dron. El programa instala el driver que falta.
3. Si tu controladora tiene un chip **AT32**, ese programa no sirve: necesita el driver de Artery, el fabricante del chip.

## Si quieres actualizar y no entra en modo DFU

El modo DFU es el que permite cargar un firmware nuevo. Hay dos formas de entrar:

- Si Betaflight todavía conecta, escribe `bl` en la pestaña **CLI**.
- Si no conecta, mantén apretado el botón **BOOT** de la controladora mientras enchufas el USB, y suéltalo.

En Windows, si aparece como **STM32 BOOTLOADER** pero Betaflight no lo ve, falta el driver de ese modo. Se cambia con el programa **Zadig**: activa **List All Devices**, elige **STM32 BOOTLOADER** y pon el driver **WinUSB**.

¿Sigue sin entrar? Un receptor o un GPS soldado al UART1 puede estorbar. Desconecta sus cables de datos y prueba otra vez.

## Ojo con esto

- En Zadig, revisa dos veces qué elegiste. Si le cambias el driver a tu mouse o tu teclado, dejan de funcionar.
- El botón BOOT es delicado. No hagas palanca con metal: puedes arrancarlo o hacer un corto.

Fuentes: Betaflight, [cargar firmware por USB](https://betaflight.com/docs/wiki/guides/current/USB-Flashing) y [solución de problemas](https://betaflight.com/docs/wiki/getting-started/troubleshooting); Oscar Liang, [problemas de conexión y drivers](https://oscarliang.com/fc-driver-issues-flash-firmware/).

---
Fuente: https://ramdron.com/ayuda/pc-no-lo-reconoce/
