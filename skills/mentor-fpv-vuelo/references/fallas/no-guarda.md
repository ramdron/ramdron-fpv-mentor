# Betaflight no guarda mis cambios

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** En versiones anteriores a Betaflight 2026.12, revisa la pestaña Puertos. Si en un mismo renglón activaste Configuration/MSP y Serial RX, chocan y Betaflight regresa todo a como estaba. Deja solo uno. Y si hiciste el cambio en el CLI, faltó escribir save.

## 1. Dos funciones en el mismo puerto

**Esto es para versiones anteriores a 2026.12.** Desde esa, la pestaña Puertos solo se mira. Cada puerto se elige en la pestaña de lo que conectaste: Receptor, GPS, OSD o VTX ([notas de Betaflight 2026.12](https://betaflight.com/docs/wiki/release/Betaflight-2026-12-Release-Notes)).

Es el error más frecuente. Mucha gente cree que **Configuration/MSP** «prende» el puerto, y lo activa junto con lo que sí quería.

1. Abre la pestaña **Puertos**.
2. En el renglón de tu receptor deja activo **solo Serial RX**.
3. Deja **MSP** encendido en el renglón **USB VCP**: es por donde se conecta la computadora.
4. Haz un solo cambio a la vez y pulsa **Guardar y reiniciar**.

## 2. Faltó escribir save

Lo que escribes en la pestaña **CLI** se queda en la memoria temporal. Al final escribe `save` y pulsa Enter. Si cierras con `exit` o desconectas el cable, se pierde.

## 3. Pegaste un respaldo de otra versión

Entre versiones de Betaflight cambian los nombres de los ajustes. Después de pegar, busca renglones que digan **###ERROR**: esos no entraron. Así se hace un respaldo bueno: [respaldo con diff all](../trucos/respaldo-diff.md).

## 4. La app y el firmware no son compatibles

Compara la versión del firmware de tu dron con la de la app. Una app vieja puede guardar mal o abrir solo el CLI. Actualízala.

## 5. Quedó revuelto después de actualizar

1. Haz primero un respaldo con `diff all`.
2. Escribe `defaults` en el CLI para volver a los valores de fábrica.
3. Configura de nuevo, sin pegar un respaldo de otra versión.

¿Sigue raro? Vuelve a cargar el firmware con la opción **Full chip erase** activada. Eso borra todo, así que ten a la mano tu respaldo.

## Ojo con esto

- No apagues MSP en **USB VCP**: en algunas controladoras te puedes quedar sin conexión.
- Después de `defaults` se borran tus modos, tu failsafe y el switch de armado. Revísalos antes de volver a volar.

Fuentes: Betaflight, [pestaña Puertos](https://betaflight.com/docs/wiki/app/ports-tab), [puertos seriales](https://betaflight.com/docs/wiki/guides/current/Serial) y [CLI](https://betaflight.com/docs/wiki/guides/current/Cli).

---
Fuente: https://ramdron.com/ayuda/no-guarda/
