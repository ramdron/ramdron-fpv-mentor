# Respaldo con diff all: que no se te borre la configuración

**En corto:** Antes de actualizar Betaflight, guarda tu configuración en un archivo con dos palabras en la CLI, y regrésala en un minuto si se borra.

## Qué problema resuelve

Cuando actualizas Betaflight (o flasheas otra vez la controladora), se borra todo lo que ajustaste: PIDs, rates, modos, failsafe, OSD. Si no tienes respaldo, toca volver a configurar todo a mano. Con `diff all` guardas tu configuración en un archivo de texto antes de actualizar.

## Qué guarda `diff all`

- **`diff`:** solo lo que cambiaste respecto a los valores de fábrica, del perfil que tienes activo.
- **`diff all`:** lo mismo, pero con **todos** tus perfiles de PID y de rates. Es el que conviene para respaldar.
- **`dump`:** todo, hasta lo que no cambiaste. Es mucho más largo y no hace falta para un respaldo.

## Cómo sacar el respaldo

1. Conecta el dron por USB **sin hélices** y abre Betaflight Configurator.
2. Abre la pestaña **CLI**.
3. Escribe `diff all` y pulsa **Enter**.
4. Pulsa **Guardar en archivo**. También puedes usar **Copiar al portapapeles** y pegarlo en un archivo de texto.
5. Ponle al archivo el nombre de tu dron, la versión de Betaflight y la fecha, para saber cuál es cuál.

Hazlo antes de cada actualización y cada vez que dejes el dron volando como te gusta.

## Cómo regresarlo

1. Flashea **la misma versión** de Betaflight que tenías cuando sacaste el respaldo.
2. Abre la pestaña **CLI**.
3. Pega todo el texto del archivo y pulsa **Enter**.
4. Escribe `save` y pulsa **Enter**. La controladora se reinicia con tu configuración.

Los nombres de los botones pueden cambiar un poco según la versión de Betaflight Configurator o de la App.

## Ojo si cambias de versión

Si pegas un respaldo de otra versión (por ejemplo de 4.4 en 4.5), algunos comandos pudieron cambiar de nombre o ya no existir. Betaflight marca esas líneas con un error. Antes de guardar, revisa qué líneas fallaron y esos ajustes ponlos a mano en el Configurator.

**Si pasas a Betaflight 2026.12**, varios ajustes regresan a los de fábrica: PID, puertos, telemetría y el acomodo del OSD. Los pasos oficiales:

1. Saca tu respaldo con `diff all` y actualiza.
2. Borra del respaldo la línea que empieza con `set trust_mag`.
3. Pega el resto en la CLI y guarda.
4. Mira en la pestaña **Puertos** que cada cosa esté en su lugar.
5. Revisa el OSD y los PID antes de volar.

Más detalles en las [notas de Betaflight 2026.12](https://betaflight.com/docs/wiki/release/Betaflight-2026-12-Release-Notes).

## Repaso

- `diff all` en la CLI, antes de actualizar.
- **Guardar en archivo**, con nombre, versión y fecha.
- Para regresarlo: misma versión, pegas el texto y escribes `save`.
- Si cambiaste de versión, revisa las líneas con error.

Fuente: documentación de Betaflight sobre la [CLI](https://betaflight.com/docs/wiki/guides/current/Cli).

---
Fuente: https://ramdron.com/trucos/respaldo-diff/
