# No sé dónde va el capacitor

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Va soldado en los mismos pads donde entra la batería al ESC, con las patas lo más cortas que puedas. La franja clara del cuerpo marca el negativo. Al revés puede explotar.

## Para qué sirve

Los motores y el ESC hacen picos de voltaje. El capacitor los absorbe antes de que lleguen a las demás piezas. Sin él puedes ver [rayas en el video](rayas-nieve.md), más vibración o un [motor que pierde el paso](se-voltea-en-el-aire.md).

## Cuál comprar

Pide uno **electrolítico low ESR**. El voltaje debe ser bastante mayor que el de tu batería:

| Batería | Voltaje del capacitor |
|---|---|
| 2S | 16 V |
| 3S | 25 V |
| 4S | 25 o 35 V |
| 6S | 35 o 50 V |

| Tamaño del dron | Capacidad |
|---|---|
| 2 pulgadas | 220 a 330 µF |
| 3 a 4 pulgadas | 330 a 470 µF |
| 5 pulgadas | 680 a 1000 µF |
| 6 a 7 pulgadas | 1000 a 2200 µF |

Si no estás seguro del voltaje, elige el mayor que te quepa.

## Cómo soldarlo

1. **Sin batería.** Busca los pads **+** y **-** donde entra el cable del XT60 al ESC.
2. **Identifica las patas.** La **larga** es el positivo. La del lado de la **franja clara** es el negativo.
3. **Corta las patas** a lo justo y ponles termo, para que no toquen el carbono.
4. **Suéldalas** en los mismos pads, junto al cable de la batería.
5. **Sujétalo** con un cincho o cinta. Un capacitor suelto rompe sus patas en el primer choque.

¿No cabe ahí? Usa un cable grueso muy corto. En el XT60 también sirve, pero menos.

## Ojo con esto

- **Al revés puede explotar.** Revisa la franja dos veces antes de conectar.
- Al soldarlo, mide que no haya corto. Un pitido corto que se calla es normal: se está cargando.
- **Cámbialo si está hinchado**, golpeado o con una pata floja.

Fuentes: Oscar Liang, [capacitores en drones](https://oscarliang.com/capacitors-mini-quad/) y [cómo usar el multímetro](https://oscarliang.com/multimeter-fpv/).

---
Fuente: https://ramdron.com/ayuda/poner-capacitor/
