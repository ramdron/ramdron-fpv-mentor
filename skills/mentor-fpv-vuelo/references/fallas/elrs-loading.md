# El menú de ExpressLRS se queda en «Loading»

**En corto:** En la configuración del modelo, deja prendido solo el módulo que usas y ponlo en CRSF. Si sigue igual, reinicia la radio y cambia el archivo Lua de la tarjeta SD por el de tu versión.

## Revisa en este orden

1. **Un solo módulo prendido.** En **Model Setup** están **Internal RF** y **External RF**. Pon en **CRSF** el que usas y deja el otro en **Off**. Es la causa más común.
2. **Revisa que sea el modelo correcto.** Cada modelo de tu radio guarda su propio ajuste.
3. **La velocidad, si tu módulo es externo.** Si es muy baja para tu Packet Rate, no carga. Usa la tabla y **reinicia la radio**.
4. **El archivo Lua.** Uno viejo no se entiende con un módulo actualizado.

| Tu Packet Rate | Velocidad mínima |
|---|---|
| Hasta 250 Hz | 400K |
| Hasta 500 Hz | 921K |
| Hasta F1000 | 1.87M |

## Cómo cambiar el archivo Lua

1. Copia primero tu tarjeta SD a la computadora, como respaldo.
2. En la carpeta `SCRIPTS/TOOLS`, borra solo los archivos viejos de ExpressLRS: `elrs.lua`, `elrsV2.lua`, `elrsV3.lua` y los que se llamen igual con `.luac`.
3. Descarga el que va con tu versión desde la página de ExpressLRS y cópialo como dice ahí.

Con EdgeTX 2.12.1 o más nuevo y ExpressLRS 3.5.4 o más nuevo, se usa el paquete normal. Con versiones anteriores, el que dice **legacy**.

## Si nada de eso funcionó

- **Módulo nuevo:** a veces llega con un firmware viejo. Actualízalo por USB con ExpressLRS Configurator.
- **Radio vieja, como X9D o QX7:** actualiza EdgeTX y sigue la guía oficial para esa radio.

## Ojo con esto

- Si actualizas la radio a una versión nueva de ExpressLRS, el receptor debe quedar en la misma versión principal: [mi control no enlaza](no-enlaza.md).
- Abre este menú con el dron **desarmado**. Cambiar el Packet Rate corta la conexión un momento.

Fuentes: ExpressLRS, [problemas con el script Lua](https://www.expresslrs.org/quick-start/troubleshooting/#troubleshooting-the-lua-script) y [cómo usar el script](https://www.expresslrs.org/quick-start/transmitters/lua-howto/).

---
Fuente: https://ramdron.com/ayuda/elrs-loading/
