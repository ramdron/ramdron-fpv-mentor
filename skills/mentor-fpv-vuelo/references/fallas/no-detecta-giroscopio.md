# Betaflight no detecta mi giroscopio

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Si acabas de actualizar, lo más probable es que cargaste el firmware de otra controladora o cerraste el aviso Custom Defaults. Carga el modelo exacto y acepta ese aviso.

## Primero: ¿cuándo empezó?

| Cuándo | Qué es lo más probable |
|---|---|
| Justo **después de actualizar** | Firmware de otro modelo o sin los valores de fábrica |
| **Después de un choque**, sin tocar nada | Daño en la placa |

## Confírmalo en la CLI

Escribe estos comandos, uno por uno:

```
status
version
```

- **status** te dice si aparece el giroscopio (**GYRO**).
- **version** te dice para qué controladora es el firmware que tiene. Compáralo con el nombre de la tuya.

## Si fue después de actualizar

1. **Busca el nombre exacto** (el *target*) en la página del fabricante, en el manual o en tu respaldo anterior.
2. **Cárgalo otra vez** desde Firmware Flasher, con ese modelo y las opciones normales.
3. Al reconectar sale el aviso de **Custom Defaults**. **Acéptalo.** Ahí la placa aprende dónde está su giroscopio.
4. **Compruébalo:** el ícono debe prender, y el dibujo de la primera pestaña moverse igual que tu dron.
5. Recupera tus ajustes con tu [respaldo](../trucos/respaldo-diff.md).

## Si fue después de un choque

Carga el firmware correcto una vez, para descartar. Si sigue sin aparecer, lo más probable es que se dañó el chip o su alimentación. Cambiar el chip es trabajo de microsoldadura, y casi siempre conviene más cambiar la controladora.

## Ojo con esto

- **No pruebes modelos al tanteo.** El firmware equivocado puede dejar la placa sin responder.
- Guarda un respaldo **antes** de cada actualización: al cargar el firmware se borran tus ajustes.
- ¿Ni siquiera se conecta? [La computadora no reconoce mi dron](pc-no-lo-reconoce.md).

Fuentes: Betaflight, [solución de problemas](https://betaflight.com/docs/wiki/getting-started/troubleshooting); Oscar Liang, [cómo actualizar Betaflight](https://oscarliang.com/flash-update-betaflight/) y [la CLI explicada](https://oscarliang.com/betaflight-cli-explained/).

---
Fuente: https://ramdron.com/ayuda/no-detecta-giroscopio/
