# Actualizar Betaflight sin perder la configuración

**Antes de nada:** si el dron vuela bien y no hay una función que necesite, no hace falta actualizar.

1. **Hélices fuera.**
2. **Respaldo:** pestaña CLI, `diff all`, guardar en archivo. Detalle en [respaldo-diff.md](trucos/respaldo-diff.md).
3. **Anota el target exacto** (el nombre de la placa): sale al inicio de ese mismo `diff all`, en la línea `board_name`. Con el
   target equivocado el dron puede dejar de responder o mover los motores mal.
4. En **Firmware Flasher**, elige ese mismo target y una versión **estable**, no beta ni «nightly». Carga y flashea sin
   mover el cable.
5. Al terminar, conecta y acepta los valores propios de la placa si los ofrece.
6. **Si cambió la versión principal** (por ejemplo de 4.4 a 4.5), no pegues todo el respaldo viejo: algunos comandos ya
   cambiaron. Usa el archivo como referencia y vuelve a poner puertos, receptor, modos, OSD, failsafe y rates.
7. Antes de volar, sin hélices: calibra el acelerómetro, revisa Receptor, modos, sentido de cada motor y failsafe.

Si la computadora no detecta la placa en modo DFU, suele ser el cable (que sea de datos) o el driver de Windows.
