# Presets: tu dron vuela mejor en 2 clics

**En corto:** Tu dron recién armado vuela como gelatina. En la pestaña Presets de Betaflight hay ajustes probados por otros pilotos. Cómo usarlos sin echar a perder tu configuración.

## Qué problema resuelve

Tu dron recién armado vuela… como gelatina: tiembla, rebota y no se siente firme. Afinarlo a mano lleva tiempo. Con la pestaña **Presets** de Betaflight Configurator le aplicas ajustes que otros pilotos ya probaron, en un par de clics.

## Qué hay en Presets

- Ajustes listos de **vuelo (TUNE)**, **rates**, **filtros**, **VTX**, **modos**, **OSD** y más.
- Los sube la comunidad y el equipo de Betaflight los **revisa antes de publicarlos**.
- Cada uno dice si es **OFFICIAL**, **COMMUNITY** o **EXPERIMENTAL**.
- Cada preset es para una **versión de Betaflight** (4.5, 2025.12, 2026.12…). La pestaña existe desde la 4.3.

## 1. Antes del primer clic: respaldo

Aquí **no hay botón de deshacer**. Antes de aplicar nada, guarda tu configuración:

```
diff all
```

En la pestaña **CLI**, escribe `diff all` y guarda lo que sale en un archivo de texto. Los pasos completos están en [Respaldo con diff all](respaldo-diff.md).

## 2. Busca tu dron

1. Conecta el dron por USB **sin hélices** y abre Betaflight Configurator.
2. Ve a la pestaña **Presets**.
3. Busca por tamaño (por ejemplo **5"**) o por estilo (**freestyle**).
4. Fíjate que el preset sea para **tu versión** de Betaflight. Si no coincide, sus comandos dan error.

## 3. Aplica

1. Abre el preset y **lee su descripción**.
2. Palomea las opciones que trae.
3. Pulsa **Aplicar** (lo escribe en la CLI).
4. Pulsa **Guardar**.

Puedes aplicar varios antes de guardar y se suman. Pero si dos cambian el mismo valor, **gana el último**.

## 4. Revisa

No es magia. Después de aplicar un tune:

- Vuela **suave** un minuto.
- Aterriza y **toca los motores**.
- Si salen calientes o el dron vibra, regresa tu respaldo.

Este último paso es un consejo de práctica, no una regla de Betaflight.

Si lo que no te gusta es qué tan rápido gira, eso son los [rates](rates.md).

## Repaso

- **Presets** trae ajustes probados y revisados, por versión de Betaflight.
- Antes: `diff all` y guárdalo. No hay deshacer.
- Busca tu dron, revisa la versión, lee, palomea, **Aplicar** y **Guardar**.
- Si aplicas varios que cambian lo mismo, gana el último.
- Vuela suave y toca los motores.

Los nombres pueden cambiar un poco según la versión de Betaflight Configurator.

---
Fuente: https://ramdron.com/trucos/presets/
