# Salió humo o conecté la batería al revés

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Desconecta y no lo vuelvas a conectar para ver si prende. Mide con un multímetro si hay corto en el conector de la batería, encuentra la pieza dañada y haz la siguiente prueba con un smoke stopper.

## 1. Busca a ojo y con la nariz

- **Capacitor** hinchado, abierto o manchado. Es lo primero que truena si la batería entró al revés.
- **Chips** con burbujas, hollín o un hoyito.
- **Soldaduras** que se tocan entre sí, o una bolita de estaño suelta.
- **Tornillos de motor** muy largos, que tocan el alambre de adentro.

## 2. Mide si hay corto

Con el dron **sin batería**, pon el multímetro en continuidad y toca el positivo y el negativo del conector.

| Qué oyes | Qué quiere decir |
|---|---|
| Un pitido corto que se calla | Normal: se está cargando el capacitor |
| Un pitido que **no para** | Hay un corto. No conectes la batería |

## 3. Encuentra la pieza

1. Desconecta el cable entre la controladora y el ESC, y mide cada placa por separado.
2. Desconecta el VTX, el receptor, el GPS y la cámara, uno por uno, y vuelve a medir. Cuando el pitido se calle, ya sabes cuál era.
3. Gira cada motor con la mano. Si uno se siente frenado comparado con los otros, el daño está en el ESC o en ese motor.

## 4. La primera prueba, con smoke stopper

Es un aparatito que va entre la batería y el dron. Si hay un corto, limita la corriente o la corta antes de que se queme algo más.

- Úsalo **siempre** al terminar un armado o una reparación, sin hélices.
- Es solo para prender el dron en la mesa. Si aceleras los motores, se dispara.
- **No te salva de todo.** Si conectaste una pieza de 5 V a los cables de la batería, se quema igual.

Cuando prenda, mide que las salidas de **5 V** y **9 V** den lo que dicen. Después conecta la cámara, el VTX y el receptor.

## Ojo con esto

- **Revisa también la batería.** Si se calentó, se infló o se derritió su conector, no la cargues ni la uses.
- **No uses el multímetro en modo de corriente (A)** sobre la batería: haces otro corto.
- Si sale fuego de una batería, aléjate y no respires el humo.

Fuentes: Oscar Liang, [cómo usar el multímetro](https://oscarliang.com/multimeter-fpv/), [smoke stopper](https://oscarliang.com/smoke-stopper/) y [revisar cortos en el ESC](https://oscarliang.com/check-esc-motor-pads-short/).

---
Fuente: https://ramdron.com/ayuda/salio-humo/
