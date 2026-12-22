# Mi dron tiembla al bajar

**En corto:** Está cayendo en el aire revuelto que dejan sus propias hélices. Baja avanzando un poco, no derechito. Si tiembla mucho, revisa hélices y tornillos antes de tocar los PIDs.

¿Tiembla todo el tiempo, no solo al bajar? Entonces es [vibración](vibra.md). ¿Solo en cierto punto del gas? [Tiembla a medio acelerador](tiembla-medio-acelerador.md).

## 1. Cambia cómo bajas

Es gratis y es lo que más ayuda. Baja **en diagonal, avanzando**, y abre un poco las vueltas. Si así ya no tiembla, tu dron está bien.

## 2. Revisa lo mecánico

- Pon hélices nuevas. Una hélice golpeada lo empeora mucho.
- Aprieta los tornillos de los brazos y de los motores.
- Revisa que la controladora esté sobre sus gomas y que ningún cable la empuje.

## 3. Activa el filtro RPM

En la pestaña **Motores**, activa **DShot bidireccional**. Tu ESC tiene que soportarlo: AM32, Bluejay o BLHeli_32. Con ese filtro el dron reacciona más rápido.

## 4. Activa Dynamic Idle

Evita que los motores bajen demasiado de vueltas cuando sueltas el gas. Necesita el DShot bidireccional. En un dron de 5 pulgadas, Betaflight sugiere entre **30 y 40** (3000 a 4000 RPM).

## 5. Al final, los PIDs

Sube un poco **Damping**, un solo cambio por vuelo. Si no quieres moverle a mano, prueba un [preset](../trucos/presets.md) para tu tamaño de dron.

## Ojo con esto

- **Toca los motores al aterrizar** después de cada cambio. Si están muy calientes, regresa el ajuste: se pueden quemar.
- No va a desaparecer por completo. Hasta un dron bien afinado tiembla un poco si cae sobre su propio aire.

Fuentes: Betaflight, [guía de ajuste](https://betaflight.com/docs/wiki/guides/current/PID-Tuning-Guide) y [Dynamic Idle](https://betaflight.com/docs/wiki/guides/current/Dynamic-Idle); Oscar Liang, [qué es el propwash](https://oscarliang.com/propwash/).

---
Fuente: https://ramdron.com/ayuda/tiembla-al-bajar/
