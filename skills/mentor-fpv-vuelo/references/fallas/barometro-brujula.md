# Betaflight no detecta mi barómetro o mi brújula

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Primero actívalo en Configuración y prueba con la batería puesta y sin hélices. Si sigue apagado después de actualizar, carga otra vez el firmware incluyendo ese sensor. Si es una brújula externa, revisa SDA y SCL.

El **barómetro** mide la altura y casi siempre viene en la controladora. La **brújula** o magnetómetro (**Mag**) dice hacia dónde apunta el dron, y suele venir en el GPS.

## Revisa esto primero

1. **¿Está activado?** En **Configuración**, enciende **Barómetro** o **Magnetómetro** y guarda.
2. **¿Tiene corriente?** Algunos solo prenden con la batería. Quita las hélices, conéctala y mira el ícono de arriba.
3. **Pregúntale a la placa.** En la CLI escribe `status`. Ahí sale qué sensores encontró.

## Si dejó de funcionar al actualizar

Desde Betaflight **4.5**, el firmware solo lleva los controladores que le pides.

| Sensor | Qué hacer al cargar el firmware |
|---|---|
| **Barómetro de la placa** | Elige el modelo exacto de tu controladora. Ya debe venir incluido |
| **Barómetro externo** | En **Custom Defines** escribe `BARO` y el tuyo, por ejemplo `BARO BARO_DPS310` |
| **Brújula** | Agrega el **magnetómetro** en la lista de opciones, y también el GPS |

Antes, saca un [respaldo](../trucos/respaldo-diff.md).

## Si es una brújula o un barómetro externo

1. **SDA con SDA y SCL con SCL.** No se cruzan, al contrario de los cables del GPS.
2. **Que prenda junto con la controladora.** Betaflight solo la busca al arrancar.
3. **Prueba el otro bus.** En la CLI, para la brújula `set mag_i2c_device = 2`, y para el barómetro `set baro_i2c_device = 2`. Luego `save`. Si no cambia nada, regresa al valor que tenía.

## Ya aparece, ¿funciona bien?

- **Barómetro:** en la pestaña **Sensores**, sube el dron un metro. La altura debe cambiar más o menos un metro.
- **Brújula:** compárala con la de tu celular hacia el norte, sur, este y oeste.

¿La altura salta mucho? Al barómetro le pega el aire. Un pedacito de **esponja suave** encima ayuda. Si le cayó barniz, puede estar tapado: [proteger del agua](proteger-del-agua.md).

## Ojo con esto

- **Una brújula mal puesta es peor que no tenerla.** Puede mandar el dron hacia otro lado. No la actives para [GPS Rescue](../trucos/gps-rescue.md) hasta comprobar dirección, calibración y declinación.
- Primero haz que GPS Rescue funcione **sin** brújula. Desde Betaflight 2026.12, si está activada y calibrada, se usa. Para apagarla, escribe en la CLI `set mag_hardware = NONE` y luego `save`.
- Aléjala de los motores, del metal y de los cables gruesos.

Fuentes: Betaflight, [barómetro](https://betaflight.com/docs/wiki/guides/current/Barometer) y [magnetómetro](https://betaflight.com/docs/wiki/guides/current/Magnetometer); Oscar Liang, [configurar la brújula](https://oscarliang.com/setup-calibrate-compass-betaflight/).

---
Fuente: https://ramdron.com/ayuda/barometro-brujula/
