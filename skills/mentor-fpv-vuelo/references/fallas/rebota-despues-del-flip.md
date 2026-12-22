# Mi dron rebota al terminar un flip

**En corto:** Primero revisa hélices, tornillos y peso. Si está sano y el rebote es lento, en la pestaña de PID baja el Cutoff de I Term Relax de 15 a 10. Cambia una cosa a la vez.

## Primero lo mecánico

Una hélice doblada o un tornillo flojo se siente parecido, y no se arregla con ajustes.

- Pon hélices nuevas.
- Aprieta motores, brazos y cámara.
- Sujeta bien la batería. Si se mueve al girar, el dron rebota.

## ¿Qué rebote tienes?

| Cómo se siente | Qué suele ser |
|---|---|
| **Uno solo, lento**, en contra del giro | Se acumuló el **I** durante el giro |
| **Rápido**, y los motores suenan doble: «fuuf, fuuf» | Falta **D**, o sobra **P** |

Escucha los motores. Muchas veces el rebote se oye mejor de lo que se ve.

## Rebote lento: I Term Relax

1. Guarda antes un respaldo: [cómo hacerlo](../trucos/respaldo-diff.md).
2. En Betaflight, abre la pestaña de **PID** y confirma que **I Term Relax** esté activado, en modo **Setpoint**.
3. Baja **Cutoff** de **15 a 10**. 
4. Vuela y haz el mismo flip. Si todavía rebota, prueba 7 y luego 5.
5. Quédate con **el número más alto que funcione**. Entre más bajo, menos precisas son las curvas cerradas.

Con **Stick Response** muy bajo también rebota lento. Como referencia de Cutoff: 30 a 40 para carreras, 15 para freestyle, 10 o menos para drones grandes y pesados.

## Rebote rápido: Damping

Sube el control **Damping** **un paso** y prueba. Es el que mueve la D.

Después de un vuelo corto, **toca los motores**. Si queman, regrésalo: demasiada D los calienta y también puede empeorar el rebote.

## Si es un dron pesado

Un cinewhoop, un 7 pulgadas o uno cargado de más no tiene fuerza para frenar un giro rápido. Una pista: **necesita más del 25 % de acelerador** para mantenerse quieto en el aire.

- Quítale peso.
- Prueba hélices más chicas o ligeras, que el motor pueda frenar.
- Baja un poco la velocidad de giro en los [rates](../trucos/rates.md).

¿Prefieres no mover números? Hay [presets](../trucos/presets.md) para tu tipo de dron.

## Ojo con esto

- **Un cambio a la vez**, y prueba alto, lejos de gente y con batería llena.
- Si tiembla también al bajar, mira [tiembla al bajar](tiembla-al-bajar.md). Si vibra todo el tiempo, [vibra](vibra.md).
- No copies los PID de otro dron. El peso y las hélices cambian todo.

Fuentes: Betaflight, [guía de ajuste PID](https://betaflight.com/docs/wiki/guides/current/PID-Tuning-Guide), [pestaña PID](https://betaflight.com/docs/wiki/app/pid-tuning-tab) y [notas de ajuste 4.2](https://betaflight.com/docs/wiki/tuning/4-2-Tuning-Notes); Oscar Liang, [cómo ajustar un dron](https://oscarliang.com/fpv-drone-tuning/).

---
Fuente: https://ramdron.com/ayuda/rebota-despues-del-flip/
