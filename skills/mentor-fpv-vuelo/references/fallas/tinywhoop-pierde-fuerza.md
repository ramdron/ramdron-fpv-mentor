# Mi Tinywhoop pierde fuerza a medio vuelo

**En corto:** Al acelerar, el voltaje de una batería 1S se cae mucho. Se cae más con un conector PH2.0, con baterías viejas o si cargas una LiHV solo a 4.20 V. Con conector BT2.0 o A30 y baterías LiHV buenas se nota la diferencia.

## Revisa en este orden

1. **Compara baterías.** Si con una vuela bien y con otra no, esa batería ya está gastada.
2. **Mira la etiqueta.** Si dice **LiHV** o **4.35 V** y la cargas en 4.20 V, no pasa nada malo, pero vuelas con cerca del 90 % de su capacidad.
3. **Mira el conector.** El **PH2.0** es el que más voltaje pierde. Si está flojo o negro, peor.
4. **Quita adaptadores.** Cada conector de más le resta fuerza.
5. **Revisa el aviso.** El de un dron grande, 3.5 V en vuelo, suena muy pronto en un 1S, porque su voltaje se hunde más al acelerar.

## Cuál conector conviene

| Conector | Cómo le va |
|---|---|
| **PH2.0** | El de siempre. Pierde más voltaje al acelerar |
| **BT2.0** | Pierde menos. Muy común en Tinywhoops nuevos |
| **A30** | También pierde poco. Sus baterías entran en un dron con BT2.0, pero al revés entran muy forzadas |

Cambiarlo es soldar dos cables. **Fíjate en el positivo y el negativo**, y mide con el multímetro antes de conectar una batería.

## Cuándo aterrizar con 1S

Lo que cuenta es el voltaje **en reposo**, no el que ves al acelerar. Aterriza, espera unos 10 minutos y mide la batería:

- **Entre 3.5 y 3.6 V en reposo:** aterrizaste a tiempo.
- **Menos de 3.5 V en reposo:** la próxima vez aterriza antes.

En el aire es normal ver cerca de 3.2 V al dar gas. Si vas empezando, aterriza antes de llegar ahí. Ya con esa medida, ajusta el aviso: [batería baja, tu dron te avisa solito](../trucos/bateria-baja.md).

## Ojo con esto

- **Nunca cargues una LiPo normal en modo LiHV (4.35 V).** Puede inflarse o incendiarse. Si la etiqueta no lo dice, cárgala a 4.20 V.
- No la bajes hasta 3.0 V en reposo: se acaba en pocos vuelos.

Fuentes: Oscar Liang, [prueba de conectores 1S](https://oscarliang.com/micro-battery-connectors-testing/), [conector A30](https://oscarliang.com/a30-battery-connector/) y [baterías LiHV](https://oscarliang.com/lihv-battery/); Betaflight, [Batería](https://betaflight.com/docs/wiki/guides/current/Battery).

---
Fuente: https://ramdron.com/ayuda/tinywhoop-pierde-fuerza/
