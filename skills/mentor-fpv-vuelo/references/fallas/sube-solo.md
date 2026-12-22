# Mi dron sube solo o no quiere bajar

**En corto:** Primero revisa que el gas baje hasta 1000 en la pestaña Receptor. Si baja bien, los motores giran demasiado rápido en reposo, o Airmode está brincando al tocar el suelo.

## Si pasa en la mesa, sin hélices

Es **normal**. Sin hélices el dron no puede corregir su posición, así que acelera los motores cada vez más. No es una falla.

## 1. El gas no baja por completo

En la pestaña **Receptor**, baja el gas hasta el tope. Debe marcar cerca de **1000**. Si se queda arriba, revisa los trims y la calibración: [mis sticks no llegan a 1000 y 2000](sticks-no-llegan.md).

## 2. Los motores giran muy rápido en reposo

Con el gas abajo los motores no se apagan: siguen girando despacio. Si ese mínimo está muy alto, un dron ligero flota.

- **Sin Dynamic Idle:** en la pestaña **Motores**, el valor de fábrica es **5.5 %**. Si el tuyo está más alto, bájalo poco a poco.
- **Con Dynamic Idle:** en un dron de 5 pulgadas lo normal es entre 30 y 40. Si está arriba, bájalo.

## 3. Brinca al aterrizar

Es [Airmode](../trucos/airmode.md): sigue corrigiendo con el gas abajo, y al tocar el suelo chueco acelera de más.

- **Desarma en cuanto toque el suelo.** Con eso basta casi siempre.
- También puedes poner Airmode en un switch y apagarlo para aterrizar.

## Ojo con esto

- En casa, conecta la batería **sin hélices**.
- No bajes el reposo de golpe. Si un motor se detiene en el aire, el dron se cae.
- Si se va hacia arriba y no te responde, **desarma**. Es mejor un golpe que perderlo.

Fuentes: Betaflight, [preguntas frecuentes](https://betaflight.com/docs/wiki/guides/current/FAQ) y [Dynamic Idle](https://betaflight.com/docs/wiki/guides/current/Dynamic-Idle); Oscar Liang, [cómo funciona Airmode](https://oscarliang.com/betaflight-airmode/).

---
Fuente: https://ramdron.com/ayuda/sube-solo/
