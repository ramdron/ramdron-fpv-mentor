# Rates: ¿tu dron gira como loco?

**En corto:** No está loco, son tus rates. Qué hace cada uno de los tres números de Betaflight, con cuáles empezar y cómo cambiarlos sin echar a perder el vuelo.

## Qué problema resuelve

Mueves el stick tantito y el dron ya dio media vuelta. O le metes todo y el flip sale bien flojito. Casi nunca es el dron: son tus **rates**.

Los rates dicen **cuánto gira tu dron por cada pedacito de stick**, en **grados por segundo** (°/s).

## Dónde están

En Betaflight Configurator, pestaña **PID Tuning**, sección de rates. Desde Betaflight 4.3 el tipo que viene de fábrica es **Actual**, y te da tres números. Recién instalado trae:

| Centro | Máximo | Expo |
|---|---|---|
| 70 | 670 | 0.00 |

Con esos valores, a medio stick gira unos 185 °/s y al fondo 670 °/s: suave al centro y de repente rapidísimo al final. De ahí sale la sensación de «lento y luego loco» de un dron recién armado.

## Los tres números

1. **Centro.** Lo que gira con el stick casi quieto. Muy alto, y cualquier temblor de tu dedo se vuelve un brinco.
2. **Máximo.** Lo que gira con el stick hasta el fondo. Muy bajo, y tus flips salen en cámara lenta.
3. **Expo.** Dobla la curva: suavecito en el centro y lo fuerte lo guarda para el final. No cambia ni el centro ni el máximo.

## ¿Te salen RC Rate y Super Rate?

Es el tipo **Betaflight**, el de antes: **RC Rate**, **Super Rate** y **RC Expo**. Ahí cualquiera de los tres mueve toda la curva, el centro y el máximo a la vez. En **Actual**, cada número hace una sola cosa, por eso es más fácil de ajustar.

## ¿Con cuáles empiezo?

No son valores oficiales: son **puntos de partida** para ajustar a tu gusto.

| | Centro | Máximo | Expo |
|---|---|---|---|
| Primeros vuelos en Acro | 100 | 550 | 0.30 |
| Freestyle | 200 | 850 | 0.50 |

Como referencia, Betaflight menciona máximos de unos 550–650 °/s para carreras y de 850–1200 °/s para freestyle.

## Cómo cambiarlos

1. Conecta el dron por USB **sin hélices** y abre Betaflight Configurator.
2. Ve a la pestaña **PID Tuning** y busca la sección de rates.
3. Revisa que el tipo diga **Actual**.
4. Escribe tu centro, tu máximo y tu expo en roll y pitch (y en yaw si quieres el mismo giro).
5. Pulsa **Guardar**.

En la misma pestaña, la vista previa de rates te enseña cómo queda la curva antes de volar.

## La regla de oro

- Cambia **un número a la vez**.
- Poquito a poquito: más o menos **10 %** por cambio.
- Vuela **una batería completa** antes de juzgar.

Ojo: esto se siente en **Acro**. En **Angle**, el stick pide un ángulo, no un giro. Si no conoces los modos, mira [Modos de vuelo](modos-de-vuelo.md).

## Repaso

- Los rates convierten el stick en grados por segundo.
- **Actual** trae tres números: centro, máximo y expo. De fábrica: 70 · 670 · 0.00.
- Centro alto = nervioso. Máximo bajo = flips lentos. Expo = curva suave al centro.
- Empieza con un punto de partida y cambia un número a la vez.

Los nombres pueden cambiar un poco según la versión de Betaflight Configurator.

---
Fuente: https://ramdron.com/trucos/rates/
