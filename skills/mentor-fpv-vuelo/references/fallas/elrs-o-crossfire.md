# No sé si comprar ELRS o Crossfire

**En corto:** Para empezar, ELRS de 2.4 GHz: cuesta menos y lo traen muchas marcas. Crossfire es confiable y tiene sentido si ya tienes equipo TBS. Revisa que el dron venga con el receptor de tu radio.

## Las diferencias que sí importan

| | ELRS | Crossfire |
|---|---|---|
| **Quién lo hace** | Código abierto, más de 50 fabricantes | TBS |
| **Costo** | Más bajo | Más alto |
| **Banda** | 2.4 GHz o 900 MHz | 868 / 915 MHz |
| **Paquetes por segundo** | Hasta 1000 en 2.4 GHz | Hasta 150 |
| **Al configurarlo** | Hay que cuidar versión y frase de enlace | Más sencillo, todo de una marca |
| **Señal cifrada** | No | Sí |

El alcance es parecido. Para volar cerca o a media distancia, cualquiera te sobra.

## ¿2.4 GHz o 900 MHz?

**2.4 GHz.** Es la que ExpressLRS recomienda a los nuevos: la más usada, rápida y con mucho alcance. La de 900 atraviesa un poco mejor los obstáculos y ayuda donde hay demasiado Wi-Fi, pero no la necesitas para empezar.

## Antes de comprar el dron

1. Mira qué trae **tu radio** por dentro. Debe decir ELRS 2.4 GHz, Crossfire u otro.
2. En la página del dron, busca la opción de **receptor** (Receiver o RX).
3. Escoge **la misma**. Si tu radio es ELRS 2.4, la opción se llama **ELRS 2.4G**.
4. Si dice **PNP**, viene sin receptor: se compra y se suelda aparte.

## Ya tengo una radio de otro sistema

Si tiene una bahía para módulos atrás, puedes ponerle uno ELRS o Crossfire del tamaño correcto. No tienes que cambiar de radio.

## Si no enlazan

En ELRS deben coincidir cuatro cosas: la **banda**, la **versión mayor** (3 con 3, 4 con 4), la **frase de enlace** y el **dominio** de tu región. Los pasos están en [mi control no enlaza](no-enlaza.md).

## Ojo con esto

- En Betaflight, los dos usan el protocolo **CRSF**. Eso es entre el receptor y la controladora: **no** significa que un receptor ELRS sirva con una radio Crossfire.
- Que la señal no vaya cifrada casi no cambia nada en un vuelo recreativo. Usa una frase de enlace que solo tú conozcas.
- Nunca prendas el módulo de la radio sin su antena.

Fuentes: ExpressLRS, [preguntas frecuentes](https://www.expresslrs.org/faq/); Oscar Liang, [qué es ExpressLRS](https://oscarliang.com/expresslrs/) y [cómo configurarlo](https://oscarliang.com/setup-expresslrs-2-4ghz/).

---
Fuente: https://ramdron.com/ayuda/elrs-o-crossfire/
