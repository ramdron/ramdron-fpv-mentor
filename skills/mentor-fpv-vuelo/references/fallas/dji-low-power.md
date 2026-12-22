# Mi DJI se queda en Low Power Mode

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** La O3 y la O4 suben a toda su potencia cuando la controladora les avisa que el dron está armado. Si ese aviso no llega, se quedan en baja. Revisa los cables RX y TX, y el puerto MSP en Betaflight.

## Primero: ¿ves los datos de Betaflight en las gafas?

| Qué ves | Qué quiere decir |
|---|---|
| **No salen** voltaje ni otros datos | No hay comunicación. Sigue los pasos de abajo |
| **Sí salen**, y el letrero se quita al armar | Todo bien: así ahorra calor en el suelo |

Los datos y el aviso de armado van por los mismos cables. Por eso, al arreglar uno se arregla el otro.

## Cómo arreglarlo

1. **El conector de 6 cables.** Entre la controladora y la unidad deben estar **RX** y **TX**. Compara el orden con el diagrama de tu controladora: a veces no coincide aunque el conector entre.
2. **El puerto.** En la pestaña **Puertos**, el UART de la unidad debe tener activado **MSP** y, en **Peripherals**, **VTX (MSP + DisplayPort)**. En Betaflight 2026.12, elige el puerto y el protocolo en la pestaña **OSD**.
3. **El formato.** En la pestaña **OSD**, elige **HD**.
4. **¿Más fácil?** En **Presets**, busca **osd for dji**, elige el número de tu UART y aplícalo. Para Betaflight 2026.12 no existe ese preset: usa el paso 2.
5. **¿Usas ExpressLRS u otro receptor?** El cable **SBUS** del conector no te hace falta. Quítalo para que no estorbe.

¿Los datos siguen sin salir? Está paso a paso en [no me salen los datos en las gafas](osd-no-sale.md).

## Cómo comprobarlo

Sin hélices y con un ventilador apuntando al dron, arma unos segundos. El letrero **Low Power Mode** debe desaparecer.

## Ojo con esto

- **No apagues Low Power Mode para resolverlo.** Te protege del calor en el suelo, y aunque lo apagues sigue faltando el aviso.
- No actives MSP en el mismo puerto que usa tu receptor: te quedas sin control.

Fuentes: Oscar Liang, [DJI O4 Pro paso a paso](https://oscarliang.com/how-to-setup-dji-o4-pro/) y [DJI O3](https://oscarliang.com/dji-o3-air-unit-fpv-goggles-2/); Betaflight, [pestaña Puertos](https://betaflight.com/docs/wiki/app/ports-tab).

---
Fuente: https://ramdron.com/ayuda/dji-low-power/
