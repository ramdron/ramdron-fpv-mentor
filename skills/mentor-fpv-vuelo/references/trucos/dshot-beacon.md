# DShot Beacon: encuentra tu dron perdido

**En corto:** Tu dron no trae bocina, pero sus motores pueden pitar como alarma. Cómo activar DShot Beacon en Betaflight para encontrarlo en el pasto alto.

## Qué problema resuelve

Chocaste en el pasto alto y tu dron desapareció. No trae bocina, pero sí trae motores: con DShot Beacon, los motores vibran y pitan como alarma para que sigas el sonido.

## Qué necesitas

- Que tus ESC usen **DShot** (Bluejay, AM32, BLHeli_S o BLHeli_32). Con PWM, Oneshot o Multishot no funciona.
- El dron **sin hélices**, conectado por USB a Betaflight Configurator.

## Cómo activarlo

1. En la pestaña **Configuración**, busca la sección **DShot Beacon**.
2. Marca **RX_LOST**: el dron pita solito cuando pierde la señal de tu radio.
3. Marca **RX_SET**: pita cuando tú lo pides, con un switch. Con las dos cubres cualquier caso.
4. El tono va del 1 al 5. Casi no se nota la diferencia, puedes dejarlo en 1.
5. Pulsa **Guardar**.
6. En la pestaña **Modos**, agrega **BEEPER** a un switch libre de tu control y guarda.

Los nombres de las pestañas pueden cambiar un poco según tu versión de Betaflight.

## Ojo con esto

- Solo suena **desarmado**. Si está armado, se calla.
- Necesita la **batería conectada**: el pitido lo hacen los ESC, y por USB no tienen energía.
- Con el Configurator conectado, **RX_LOST no pita**. No pienses que no sirve: pruébalo con el USB desconectado.

## La prueba

1. Desconecta el USB y conecta la batería, sin hélices.
2. Sube el switch de BEEPER: debe pitar.
3. Bájalo y apaga tu radio. Espera unos segundos: debe volver a pitar.

Si escuchaste los dos, ya quedó.

## El plan B

Si la batería se botó en el choque, no hay beacon. Para eso existe el **buzzer de dron perdido**, que trae su propia pila y pita aunque el dron se quede sin batería. Lo ideal es tener los dos. Además, en lugares con ruido un buzzer se oye mucho más que los motores.

Fuentes: [Oscar Liang sobre DShot Beacon](https://oscarliang.com/dshot-beacon/) y el código de Betaflight ([beeper.c](https://github.com/betaflight/betaflight/blob/master/src/main/io/beeper.c)).

---
Fuente: https://ramdron.com/trucos/dshot-beacon/
