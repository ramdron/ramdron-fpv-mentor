# Mi radio repite «Telemetry Lost»

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** La telemetría es lo que el dron le contesta a tu radio. Perderla no es perder el control. Si solo pasa lejos, es normal en receptores chicos. Si pasa cerca, revisa la antena y que el módulo de tu radio no esté flojo.

## Primero: ¿cuándo lo dice?

| Cuándo | Qué puede ser |
|---|---|
| Solo **lejos** | Tu receptor es de los chicos: escucha bien, pero contesta bajito |
| **Cerca** o en la mesa | Antena dañada o módulo flojo |
| Al **mover o golpear** la radio | El módulo externo hace falso contacto |

## Si pasa cerca

1. **Haz la prueba de un metro.** Te dice si la antena está bien: [mi control perdió alcance](perdi-alcance.md).
2. **Si tu módulo es externo**, sácalo y vuelve a ponerlo. No debe tener juego.
3. **Revisa los pines** donde se conecta el módulo: que ninguno esté sucio o doblado.
4. **¿Radio FrSky X9D o QX7?** Les cuesta la velocidad que usa ExpressLRS. La guía oficial, en las fuentes, trae el ajuste para cada una.

## Si pasa solo lejos

Los receptores más chicos no traen amplificador para contestar, y los de antena de cerámica alcanzan menos. El control llega más lejos que la respuesta, así que la voz avisa antes de que haya un problema.

Si necesitas ver los datos de lejos, usa un receptor con amplificador y antena externa.

## Ojo con esto

- **Para saber si vas a perder el control, mira el LQ** en las gafas, no este aviso. Si el LQ también baja, regresa.
- **No cambies los ajustes de ExpressLRS volando** ni con el dron armado: se puede cortar la conexión.
- Ten bien puesto tu [failsafe](../trucos/failsafe.md).

Fuentes: ExpressLRS, [solución de problemas](https://www.expresslrs.org/quick-start/troubleshooting/) y [preguntas frecuentes](https://www.expresslrs.org/faq/).

---
Fuente: https://ramdron.com/ayuda/telemetry-lost/
