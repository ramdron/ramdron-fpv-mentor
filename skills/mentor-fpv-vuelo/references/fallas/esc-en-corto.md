# No sé si mi ESC se quemó

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Sin batería, pon el multímetro en continuidad. Toca el positivo y cada cable del motor, y luego el negativo y cada cable. Si se queda pitando en alguno, lo más probable es que ese ESC esté dañado.

**Todo se hace con la batería desconectada.** Si salió humo, no la vuelvas a conectar para probar: [qué hacer si salió humo](salio-humo.md).

## 1. Míralo de cerca

Busca en el ESC chips con **hoyos, manchas negras o abultados**. Compara la esquina del motor que falla con las otras tres.

## 2. Mide la entrada de la batería

Pon el multímetro en **continuidad**, el modo que pita. Toca el **+** y el **−** del conector.

- **Pita un instante y se calla:** normal. Es el capacitor cargándose.
- **Se queda pitando:** hay un corto. No conectes la batería.

## 3. Mide cada motor

Cada motor tiene tres puntos de soldadura en el ESC. En los cuatro motores:

1. Pon una punta en el **+** de la batería y toca con la otra cada uno de los tres puntos.
2. Pon la punta en el **−** y repite.

**Si alguno se queda pitando, ese lado del ESC está dañado.** Lo más común es un MOSFET, el chip que mueve la corriente del motor.

Son seis medidas por motor. Con el motor soldado, los tres puntos están unidos por dentro del motor, así que pueden pitar los tres aunque falle uno. Para saber cuál es, desuelda ese motor y mide otra vez.

## La medida que engaña

**Entre un punto del motor y otro sí pita, y es normal.** El embobinado tiene muy poca resistencia. No tires un ESC por eso.

Para esos puntos usa otra prueba: **gira el motor con la mano**. Si gira libre, está bien. Si se frena de inmediato, busca soldadura o mugre que una dos puntos.

## Si no pita en ningún lado

El problema puede ser otro:

- Motores que no giran: [mis motores no giran](motores-no-giran.md).
- Tornillos largos que tocan el embobinado: [cómo revisarlos](tornillo-barrido.md).
- La computadora no lee los ESC: [no lee mi ESC](no-lee-esc.md).

## ¿Se puede reparar?

Cambiar un MOSFET se puede, pero no siempre funciona, porque el calor también daña las pistas de la placa. Si tu ESC es 4 en 1, lo común es **cambiar la placa completa** y guardar la vieja para refacciones.

## Ojo con esto

- Que nada pite **no garantiza** que el ESC esté bien. Descarta los cortos, no todas las fallas.
- Para la primera conexión después de reparar, usa un **smoke stopper** y no pongas hélices.

Fuentes: Oscar Liang, [cómo probar un ESC](https://oscarliang.com/test-esc/), [puntos del motor en corto](https://oscarliang.com/check-esc-motor-pads-short/) y [cómo usar el multímetro](https://oscarliang.com/multimeter-fpv/).

---
Fuente: https://ramdron.com/ayuda/esc-en-corto/
