# Mi buzzer no suena

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Primero pruébalo con la batería puesta, porque muchos drones lo callan cuando solo está el USB. Si sigue mudo, revisa que el modo BEEPER esté en un switch, que los cables no estén al revés y que el buzzer sea activo de 5 V.

## Primero: la prueba de un minuto

Conecta el USB **y también la batería**. En la pestaña **CLI** de Betaflight escribe:

```
play_sound
```

| Qué pasa | Dónde está el problema |
|---|---|
| Suena bien | El buzzer sirve. Falta configurar el switch |
| Hace un clic y ya | Es un buzzer **pasivo**: necesitas uno activo |
| Nada | Cables, polaridad o buzzer dañado |

## Si suena en la prueba, pero no con tu switch

1. En la pestaña **Modos**, asigna **BEEPER** a un switch.
2. Revisa que **BEEPER MUTE** no esté activo en esa misma posición: lo calla.
3. En **Configuración**, sección **Beeper**, deja prendido **RX_SET**. Es el aviso que usa el switch.
4. Guarda y prueba otra vez.

## Si no suena nada

1. **Polaridad.** El positivo del buzzer va a **BZ+** y el negativo a **BZ-**. Al revés no suena.
2. **Soldaduras.** Un pad de buzzer es chico y la soldadura fría es común.
3. **Tipo de buzzer.** Pide uno **activo de 5 V**: trae adentro lo que genera el tono. El pasivo no sirve aquí.
4. **¿Es de los que traen su propia batería?** Lleva un tercer cable y puede estar descargado. Déjalo conectado un buen rato: un ViFly Finder 2 tarda hasta 90 minutos.

## Si tu dron no trae buzzer

Los motores pueden pitar en su lugar. Se activa así: [DShot Beacon](../trucos/dshot-beacon.md). No lo dejes sonando mucho tiempo, porque calienta los motores.

¿Sí pita, pero no sabes por qué? Eso es otra página: [mi dron pita](pita.md).

Fuentes: Betaflight, [Buzzer](https://betaflight.com/docs/wiki/guides/current/Buzzer) y [Configuración](https://betaflight.com/docs/wiki/app/configuration-tab); Oscar Liang, [buzzers para drones](https://oscarliang.com/beeper-fpv-drone/) y [ViFly Finder 2](https://oscarliang.com/vifly-finder-2-buzzer/).

---
Fuente: https://ramdron.com/ayuda/buzzer-no-suena/
