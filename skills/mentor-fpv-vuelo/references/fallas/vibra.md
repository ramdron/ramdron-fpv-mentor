# Mi dron vibra o se calientan los motores

**En corto:** Casi siempre es una hélice dañada, un tornillo flojo o un motor golpeado. Si todo eso está bien, el ruido viene de la configuración. El filtro RPM y un preset para tu tamaño de dron lo arreglan en la mayoría de los casos.

## Primero: la prueba de los 30 segundos

Vuela tranquilo unos 30 segundos, aterriza, **desconecta la batería** y toca los motores.

| Cómo están | Qué significa |
|---|---|
| Fríos o tibios | Normal. |
| Calientes, pero aguantas el dedo | Revisa con calma; puede ser un día caluroso o un vuelo fuerte. |
| **Queman, no aguantas el dedo** | No vuelvas a volar hasta encontrar la causa: así se queman motores y ESC. |
| **Solo uno** está más caliente | El problema está en ese motor, en su hélice o en su ESC. |

## Revisa en este orden

1. **Hélices.** Una punta doblada, una astilla o una grieta casi invisible causa vibración. Cámbialas todas por nuevas y prueba otra vez: es lo más barato y lo que más falla.
2. **Hélices bien puestas.** Que cada una vaya en el motor y el sentido correcto, y bien apretada.
3. **Tornillos.** Brazos, tapa del frame, tornillos de los motores y el stack. Un frame flojo vibra todo. Ojo: el tornillo del motor no debe ser tan largo que toque el bobinado.
4. **Motores** (*sin hélices* y sin batería). Gíralos con el dedo: deben sentirse suaves. Si raspan, se traban o tienen juego, tienen arena, un rodamiento malo o el eje doblado.
5. **Gomitas del stack y de la cámara.** Si la FC está apretada directo al frame, o la cámara está floja, la vibración llega al giroscopio o al video.
6. **Cables.** Que ningún cable roce una hélice ni golpee el frame.

## Si el dron está bien y sigue vibrando: la configuración

- **Activa el filtro RPM.** Necesita DShot bidireccional: en Betaflight, pestaña **Motores**, activa **Bidirectional DShot**. Si después sale el letrero **DSHOT_TELEM** (o RPMFILTER), tus ESC no lo soportan o tienen que actualizar su firmware: [¿Qué significa este letrero?](../letreros.md).
- **Carga un preset para tu tamaño de dron.** Los PID muy altos, sobre todo la **D**, hacen que los motores se calienten: corrigen hasta el ruido y nunca descansan. Un preset probado es el punto de partida seguro: [Presets: tu dron vuela mejor en 2 clics](../trucos/presets.md).
- **¿Cambiaste algo y empezó?** Si moviste filtros o PID y desde ahí se calientan, regresa a tu respaldo: [respaldo con diff all](../trucos/respaldo-diff.md).
- **Para ver el ruido de verdad**, graba el vuelo con la **Blackbox** y ábrelo en la pestaña **Blackbox** de la app de Betaflight.

## Ojo con esto

- Una hélice nueva también puede venir mal: si cambias una y empeora, prueba otra del paquete.
- Después de un choque, revisa los motores aunque el dron «se vea bien». Un eje tantito doblado basta.
- Si un motor huele a quemado o el barniz del bobinado se ve oscuro, cámbialo.

---
Fuente: https://ramdron.com/ayuda/vibra/
