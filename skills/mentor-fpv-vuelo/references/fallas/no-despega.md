# Mi dron no despega

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Si los cuatro motores giran y no se voltea, revisa en este orden: hélices puestas al revés o de cabeza, que el acelerador llegue a 2000 en la pestaña Receptor, que no haya un límite de acelerador en Betaflight, y que la batería y el peso sean los correctos para tu dron.

¿Ni siquiera giran los motores? Eso es otra página: [los motores no giran](motores-no-giran.md). ¿Se voltea en cuanto acelera? Revisa [se voltea al despegar](se-voltea.md).

## Primero: qué hace exactamente

| Lo que ves | Qué suele ser |
|---|---|
| Los motores suben de vueltas, hace mucho viento hacia **arriba** y no se mueve | Hélices de cabeza o en el motor equivocado |
| Se **arrastra** o da saltitos, pero no se levanta | Peso de más, batería débil o hélices muy chicas |
| Despega con trabajo y **nunca sube más** aunque le des todo | El acelerador no llega al máximo o hay un límite en Betaflight |
| Arma, los motores giran despacio y **no hace caso a los sticks** | Puede ser una falla de Betaflight con ExpressLRS: [cómo saberlo](#no-hace-caso-a-los-sticks) |
| Antes volaba bien y **de repente** ya no | Batería gastada o una hélice o motor dañado en el último choque |

## 1. Las hélices

Con el dron de frente:

- **Cada hélice en su motor.** Los de un lado giran hacia un sentido y los del otro al revés. Si cambias dos hélices de lugar, empujan aire hacia arriba y el dron se pega al piso o se voltea.
- **La cara correcta hacia arriba.** La parte con letras y el borde curvo van hacia arriba. Una hélice de cabeza empuja casi nada.
- **Bien apretadas.** Si la tuerca está floja, el motor gira pero la hélice resbala.
- **Sanas.** Una punta rota o doblada pierde mucho empuje.

Compara con el dibujo de tu frame o con la pestaña **Motores** de Betaflight, que muestra hacia dónde gira cada motor. Nunca acerques la mano a un dron armado para «sentir el aire».

## 2. Que el acelerador llegue al máximo

1. Conecta el dron a Betaflight **sin hélices** y abre la pestaña **Receptor**.
2. Sube el acelerador de tu radio hasta arriba. La barra de **Throttle** debe llegar a **2000** (o muy cerca). Abajo debe marcar unos **1000**.
3. Si se queda en 1800 o menos, el dron nunca va a tener toda su fuerza. Ajusta los límites del canal en tu radio o calibra los sticks.

## 3. Límites en Betaflight

- En la pestaña de **PIDs y Rates** (el nombre cambia según la versión), revisa que no tengas un **límite de acelerador** (Throttle Limit) en algún porcentaje bajo, ni un **límite de salida de motores** (Motor Output Limit) por debajo del 100 %.
- En esa misma pestaña, revisa que el **Throttle MID** y el **Throttle EXPO** no estén muy cambiados. Si no sabes qué traen, déjalos en los valores de fábrica. [Para qué sirven](controlar-la-altura.md).
- Si pusiste un **preset** para otro tamaño de dron, puede traer límites que no son para el tuyo: [presets](../trucos/presets.md).

## No hace caso a los sticks

Si usas **ExpressLRS con telemetría 1:4** y Betaflight **2025.12 a 2026.12.1**, hay una falla conocida: el dron arma, los motores se quedan girando despacio y no responde. Se arregla con la [2026.12.2](https://github.com/betaflight/betaflight/releases/tag/2026.12.2) o una más nueva ([detalle del arreglo](https://github.com/betaflight/betaflight/pull/16157)).

La telemetría se ve en el menú **ExpressLRS** de tu radio, en **Telem Ratio**. Antes de actualizar, guarda tu [respaldo](../trucos/respaldo-diff.md).

¿No es tu caso? Revisa que los sticks se muevan en la pestaña Receptor: [mi control no enlaza](no-enlaza.md).

## 4. Peso y batería

- **Batería correcta.** Un dron hecho para 4S no despega bien con 3S, y un whoop no levanta una batería demasiado grande.
- **Batería llena y sana.** Si el voltaje cae mucho en cuanto aceleras, no entrega la fuerza. Pruébala con otra: [mi batería dura muy poco](bateria-dura-poco.md).
- **Peso extra.** Cámara de acción, soportes, GPS y protectores suman. Quítale lo extra y prueba otra vez.

## 5. Si antes volaba bien

- Revisa hélices y motores después del último choque. Gira cada motor con la mano (sin batería): debe girar suave, sin raspar.
- Si un motor está más caliente que los otros después de intentar despegar, revisa ese: [mi dron vibra o se calientan los motores](vibra.md).

## Ojo con esto

- **Las pruebas en Betaflight se hacen siempre sin hélices.** Pon las hélices solo para volar, en un lugar abierto y lejos de gente.
- No subas los límites de golpe en un whoop o un dron chico: prueba en un lugar abierto, porque con toda la fuerza puede salir disparado.

---
Fuente: https://ramdron.com/ayuda/no-despega/
