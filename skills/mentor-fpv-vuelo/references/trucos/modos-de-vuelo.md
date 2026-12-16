# Modos de vuelo: Angle, Horizon y Acro

**En corto:** Mismo dron, mismo stick y tres vuelos distintos. Qué hace cada modo, con cuál empezar y cómo ponerlos en un switch en Betaflight.

## Qué problema resuelve

El modo de vuelo decide qué pasa cuando mueves el stick y qué pasa cuando lo sueltas. Con el mismo dron y el mismo movimiento, cada modo vuela distinto. Elegir bien el modo hace la diferencia entre tus primeros vuelos tranquilos y un dron en el suelo.

## Angle: el que se nivela

- El stick **pide un ángulo**: entre más lo inclinas, más se inclina el dron.
- Tiene un límite: **60°** de fábrica. Ni uno más.
- Al soltar el stick, el dron **se nivela solo**.
- No puede dar flips ni rolls.

Es el modo para tus primeros vuelos.

## Horizon: se nivela, pero deja voltear

- Con el stick cerca del centro, se nivela como Angle.
- Con el stick hasta el fondo, **vuela como Acro** y puede dar la vuelta completa.
- Cuando está de cabeza no se nivela, por eso te deja hacer flips.

Es el modo para tus primeros flips.

## Acro: nadie te endereza

- El stick **pide giro**, no un ángulo: mientras lo mantengas, el dron sigue girando.
- Al soltar el stick, el dron **se queda como lo dejaste**.
- Es el modo del freestyle y de las carreras.

Acro es el modo que usa Betaflight cuando no hay ningún modo de nivelado prendido. Por eso no tiene casilla propia. Ojo: **ACRO TRAINER** es otra cosa.

## ¿Con cuál empiezo?

- **Angle** para tus primeros vuelos.
- **Horizon** para tus primeros flips.
- **Acro** en el simulador desde el primer día. Ahí chocar no cuesta.

## Cómo ponerlos en un switch

1. Conecta el dron por USB **sin hélices** y abre Betaflight Configurator.
2. Prende el control y ve a la pestaña **Modes** (Modos).
3. En **ANGLE**, pulsa **Add Range** (Agregar rango).
4. Elige el canal de tu switch (por ejemplo **AUX 2**). Con **AUTO**, mueve el switch y Betaflight lo detecta.
5. Mueve el switch: la marquita te dice dónde cae cada posición.
6. Arrastra el rango hasta la posición que quieres para Angle.
7. Haz lo mismo en **HORIZON**, con el rango en otra posición del mismo switch.
8. Pulsa **Guardar**.

La posición del switch que no cae en ningún rango vuela en **Acro**.

## El límite de inclinación de Angle

Si 60° se te hace poco o mucho, se cambia en la **CLI**:

```
set angle_limit = 60
save
```

Más grados es más rápido, pero menos tranquilo.

## Repaso

- **Angle:** pide ángulo, se nivela, sin flips.
- **Horizon:** se nivela cerca del centro, al fondo da la vuelta.
- **Acro:** pide giro, se queda como lo dejaste.
- Se ponen en la pestaña **Modes** con **Add Range**. Acro es lo que queda cuando los otros dos están apagados.

Los nombres pueden cambiar un poco según la versión de Betaflight Configurator.

---
Fuente: https://ramdron.com/trucos/modos-de-vuelo/
