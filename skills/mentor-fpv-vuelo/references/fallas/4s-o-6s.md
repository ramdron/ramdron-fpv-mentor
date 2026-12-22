# No sé si comprar 4S o 6S

**En corto:** De 3 pulgadas para abajo, casi siempre 4S o menos. En 5 pulgadas, 6S. En 3.5 pulgadas sirven los dos: elige según las baterías que ya tienes. Nunca conectes 6S sin revisar que todo el dron lo aguante.

## Qué cambia

La S es el número de celdas en serie. Más celdas, más voltaje:

| Batería | Llena, en reposo |
|---|---|
| **4S** | 16.8 V |
| **6S** | 25.2 V |

Para la misma potencia, con más voltaje pasa menos corriente. Para sacar 1000 watts, una 4S entrega unos 60 A y una 6S, unos 40 A. Por eso con 6S el voltaje **se cae menos** al acelerar y el dron se siente más parejo hasta el final.

Lo que **no** cambia solo por ser 6S: el tiempo de vuelo. No es automáticamente mayor.

## Según el tamaño de tu dron

| Hélice | Qué conviene |
|---|---|
| **2.5 pulgadas o menos** | 4S o menos. La 6S casi no aporta |
| **3 pulgadas** | 4S en la mayoría |
| **3.5 pulgadas** | Cualquiera de las dos |
| **5 pulgadas** | 6S, por la menor caída de voltaje. 4S también vuela bien |
| **7 pulgadas** | 6S |

## Para 3.5 pulgadas

- **¿Ya tienes baterías y cargador de 4S?** Quédate en 4S.
- **¿Tienes un 5 pulgadas 6S?** No des por hecho que sus baterías le quedan. Muchas pesan demasiado para un 3.5. Revisa el tamaño que pide el fabricante.
- **¿Empiezas de cero?** Escoge primero el dron y compra la batería que recomienda.

El motor cambia con el voltaje. Para 3.5 pulgadas en freestyle, Oscar Liang lista de 3500 a 4000 KV en 4S, y de 2500 a 3000 KV en 6S.

## ¿Puedo ponerle 6S a mi dron 4S?

**Solo si todo lo aguanta:** ESC, controladora, transmisor de video y lo que vaya directo a la batería. Si uno no soporta 6S, se quema al conectar.

Aunque la electrónica aguante, unos motores de 4S giran de más con 6S y se calientan mucho. Betaflight puede limitar la salida (**Motor Output Limit**, cerca de 66 %), pero no protege la electrónica del voltaje. Para empezar, no te lo recomiendo.

**¿Y 4S en un dron de 6S?** Muchos prenden, pero vuelan flojos. Betaflight no puede agregar el voltaje que falta. Confirma el mínimo en la hoja de tu dron.

## Ojo con esto

- Revisa que tu **cargador** llegue a esas celdas y con cuántos watts: [qué cargador comprar](elegir-cargador.md).
- Las dos pueden usar el mismo conector. **Que entre no significa que sirva.** Lee la etiqueta.
- Cambiar de celdas también cambia el KV que te toca: [qué motor escoger](elegir-motor.md).

Fuentes: Oscar Liang, [6S en drones FPV](https://oscarliang.com/6s-mini-quad-racing-drone/), [4S y 6S con los mismos motores](https://oscarliang.com/4s-6s-lipo-same-motors/) y [tabla de motores, hélices y baterías](https://oscarliang.com/table-prop-motor-lipo-weight/).

---
Fuente: https://ramdron.com/ayuda/4s-o-6s/
