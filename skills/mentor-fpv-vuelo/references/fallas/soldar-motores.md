# No sé cómo soldar mis motores al ESC

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Pon estaño al pad y al cable por separado, júntalos con flux y no los muevas hasta que enfríen. Los tres cables pueden ir en cualquier orden: el sentido de giro se cambia después.

## ¿Cómo son tus pads?

| Pad | Cómo va el cable |
|---|---|
| **Plano**, un cuadrito | Acostado encima |
| **Con muesca** en la orilla, en forma de C | Acostado encima o metido en la muesca. Las dos sirven |
| **Conector chiquito** (JST) | Se enchufa, sin soldar |

## Paso a paso

1. **Presenta todo antes de cortar.** Deja un poquito de cable de más.
2. **Pela unos 2 mm**, lo que mida el pad.
3. **Pon flux y estaño al pad**, hasta formar una gotita redonda.
4. **Pon estaño a la punta del cable.**
5. **Junta los dos** y calienta hasta que se derritan juntos.
6. Retira el cautín y **detén el cable quieto** unos segundos.
7. Jala suave. Si se ven los hilos del cable, le faltó estaño.

En la muesca, primero llénala de estaño, luego mete el cable y calienta los dos.

Oscar Liang usa **450 °C** en cables de motor, y rápido. Es mucho calor: si no se derrite en unos segundos, retírate y deja enfriar. ¿No pega? [Mi soldadura no pega](soldadura-no-pega.md).

## ¿Importa el orden de los tres cables?

No. Si un motor queda girando al revés, cambias dos cables o lo inviertes en la configuración: [se voltea al despegar](se-voltea.md).

## Tinywhoop: ¿conector o soldado?

| | Conector | Soldado |
|---|---|---|
| Cambiar un motor | Rápido, hasta en el campo | Necesitas cautín |
| Contacto | Se puede aflojar | Más firme |
| Peso | Un poco más | Un poco menos |

**Si ya trae conectores y funcionan, déjalos.** Suéldalos solo si un motor falla y al mover su conector revive. En un dron de 5 pulgadas van soldados, porque los cables son muy gruesos para esos conectores.

No encontré mediciones de cuánta fuerza se pierde en el conector. Esa parte es opinión de foros.

## Antes de la batería

1. Busca **estaño que una dos pads** y bolitas sueltas.
2. Mide que no haya corto entre **+** y **−**: [cómo hacerlo](esc-en-corto.md).
3. Fija los cables al brazo con cinta de tela, lejos de las hélices.
4. Conecta la primera vez con un **smoke stopper**.

## Ojo con esto

- Tapa con cinta la parte de la placa que no vas a soldar. El estaño salpica.
- Trabaja con ventilación y lávate las manos al terminar.

Fuentes: Oscar Liang, [armar un dron](https://oscarliang.com/how-to-build-fpv-drone/), [guía para soldar](https://oscarliang.com/soldering-guide/) y [ESC](https://oscarliang.com/esc/); foro IntoFPV, [pads en forma de C](https://intofpv.com/t-how-to-solder-motors-to-g55m-esc) y [pads con muesca](https://intofpv.com/t-method-to-solder-this-kind-of-esc-4-in-1-instead-flat-pad-there-is-rectangle-pad).

---
Fuente: https://ramdron.com/ayuda/soldar-motores/
