# Se voltea al despegar

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Casi nunca son los PIDs, es el armado. Revisa tres cosas, en este orden. Primero, las hélices. Luego, que ningún motor gire al revés. Al final, que la controladora no esté girada.

## Por qué pasa

La controladora intenta corregir la inclinación, pero si una hélice, un motor o la propia controladora están al revés, cada corrección empeora las cosas y el dron se voltea en un segundo. Los PIDs no hacen eso: antes de moverlos, revisa estos tres sospechosos.

## 1. Las hélices

Es la causa más común.

- Cada hélice va en **su motor**: hay dos tipos, uno para cada sentido de giro, y se alternan entre motores vecinos.
- Y va con el **lado bueno hacia arriba**: debe empujar el aire hacia abajo. Mira el borde más alto de la pala: ese borde va por delante al girar.
- Compara con el dibujo de la pestaña **Motores** de Betaflight, que muestra hacia dónde gira cada motor.

## 2. Un motor que gira al revés

1. **Quítale las hélices.** Abre la pestaña **Motores**, marca que entiendes los riesgos y conecta la batería.
2. Prende cada motor despacio con su barra.
3. Toca el costado de la campana con un papelito para sentir hacia dónde gira.
4. Compáralo con el dibujo de la pestaña.

Si uno gira al revés, tienes dos formas de arreglarlo:

- El asistente **Motor Direction** que está debajo del dibujo, si tu ESC lo permite. No hace falta desoldar.
- O cambiar **dos de los tres cables** de ese motor.

Ya que estás ahí: la barra 1 debe mover el motor que el dibujo marca como 1, y así con los cuatro. Si gira otro, usa el asistente **Reorder Motors**.

## 3. La controladora girada

1. Abre la pestaña **Configuración** (Setup).
2. Mueve el dron con la mano: inclínalo al frente, ladéalo y gíralo.
3. El modelo 3D de la pantalla debe moverse **igualito** que tu dron.

Si se mueve distinto, la controladora está montada girada. En la pestaña **Configuration**, sección **Board and Sensor Alignment**, corrige **Yaw Degrees**: casi siempre es 0, 90, 180 o 270.

## Si nada de eso fue

- Betaflight trae una opción para girar los motores al revés de lo normal («props out»). Lo que marque esa opción debe coincidir con cómo pusiste tus hélices.
- Revisa que ningún tornillo del motor sea tan largo que toque el bobinado.
- Si empezó después de un choque fuerte, busca un brazo roto, un motor suelto o un ESC dañado.

## Ojo con esto

- Prueba el despegue al aire libre, lejos de personas, y con el dedo listo en el switch de desarmado.
- No intentes sostener el dron con la mano para «ver qué hace».

Fuentes: Oscar Liang, [por qué se voltea al despegar](https://oscarliang.com/quad-flip-over-issue-fix/) y [motores invertidos](https://oscarliang.com/reversed-motor-prop-rotation-quadcopter/).

---
Fuente: https://ramdron.com/ayuda/se-voltea/
