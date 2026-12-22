# Sale «E 100%» en la pestaña Motores

**Antes de empezar:** quita las hélices. Todas las pruebas de esta guía se hacen sin hélices.

**En corto:** Conecta la batería, sin hélices. Solo con el USB los ESC están apagados y siempre marcan 100 %. Si con batería sigue igual, tu ESC necesita otro firmware o la velocidad es muy alta para tu placa.

## Primero: conecta la batería

**Sin hélices**, conecta la batería, espera a que terminen los tonos y mira la pestaña **Motores**.

| Qué marca | Qué quiere decir |
|---|---|
| **0 %** en los cuatro | Todo bien. Era la batería |
| **100 %** en los cuatro | Firmware del ESC o velocidad |
| **100 %** en uno solo | Cable o soldadura de ese motor, o ese ESC |

Lo normal es 0 %. Si pasa de 1 %, no vueles así.

## Si sigue en 100 % en los cuatro

1. **Mira qué firmware tiene tu ESC.** Lo lees en ESC Configurator: [no lee mis ESC](no-lee-esc.md).
2. **Compáralo con la tabla.**
3. **Baja la velocidad.** Con una controladora **F4** o un ESC con BLHeli_S, usa **DShot300** y PID a **4 kHz**. **DShot600** a 8 kHz es para F7 y H7.
4. **Quita la melodía de arranque** si le pusiste una larga al ESC.

| Firmware del ESC | ¿Sirve para el filtro RPM? |
|---|---|
| **BLHeli_S** de fábrica | No. Cámbialo por **Bluejay** |
| **Bluejay** | Sí |
| **AM32** | Sí |
| **BLHeli_32** | Sí, desde la versión 32.7 |

## Si solo quieres volar hoy

Apaga **Bidirectional DShot** en la pestaña Motores. El dron vuelve a armar, pero sin filtro RPM vibra más. Haz un vuelo corto y toca los motores: si queman, no sigas.

## Ojo con esto

- Betaflight no te deja armar con este error a propósito: sale **RPMFILTER** o **DSHOT_TELEM** en las gafas. Qué significa: [letreros](../letreros.md).
- Pon bien los **polos del motor**: casi siempre 14 en motores de 22XX a 24XX, y 12 en los chicos. Si están mal, el filtro trabaja con un número equivocado.

Fuentes: Betaflight, [filtro RPM](https://betaflight.com/docs/wiki/guides/current/DSHOT-RPM-Filtering); Oscar Liang, [filtro RPM paso a paso](https://oscarliang.com/rpm-filter/).

---
Fuente: https://ramdron.com/ayuda/error-rpm/
