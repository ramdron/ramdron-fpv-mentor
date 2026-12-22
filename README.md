# RamDron FPV Mentor

Un mentor de drones FPV en español, para tu IA. Te ayuda a empezar a volar y a que tus vuelos se vean bien en video, y
**se acuerda de ti**: tu dron, tu nivel y cómo te gusta que te expliquen.

Es una *skill*: una carpeta de instrucciones que tu IA lee cuando le preguntas algo del tema. No es un programa y no manda
tus datos a nadie.

## Qué trae

| Módulo | Para quién | Ejemplos de lo que le puedes preguntar |
|---|---|---|
| **Vuelo** (`mentor-fpv-vuelo`) | Quien va empezando a volar | «¿Qué dron compro para empezar?», «mi dron no arma», «vibra y los motores salen calientes», «¿qué practico hoy?» |
| **Video** (`mentor-fpv-video`) | Quien graba y publica sus vuelos | «Mi video sale tembloroso», «¿qué cámara le pongo?», «se ve pixelado en Instagram», «dame un título para este vuelo» |

El de Vuelo trae guías para **82 fallas, reparaciones y dudas** (no arma, un motor quema, cayó al agua, salió humo, el receptor no
responde, soldaduras…), 11 ajustes de Betaflight y 49 letreros de las gafas.

Puedes instalar uno o los dos. Si tienes los dos, comparten tu ficha y cada uno te avisa cuando la duda le toca al otro.

## Qué lo hace distinto

- **Una prueba a la vez.** Para una falla te da primero la prueba que separa las causas, no diez posibilidades.
- **Seguridad primero.** Hélices fuera antes de probar motores; una batería inflada o caliente va antes que cualquier otra duda.
- **Te conoce.** Con tu permiso guarda una ficha y una bitácora en tu computadora. La próxima vez no vuelves a explicar tu equipo.
- **Se adapta a ti.** Si prefieres respuestas cortas, que te platique más o que no te dé sugerencias, se lo dices y lo recuerda.

## Cómo se instala

1. Descarga el `.zip` del módulo que quieras: [**Vuelo**](https://github.com/ramdron/ramdron-fpv-mentor/raw/main/descargas/mentor-fpv-vuelo.zip) · [**Video**](https://github.com/ramdron/ramdron-fpv-mentor/raw/main/descargas/mentor-fpv-video.zip). No lo descomprimas.
2. En Claude (la app de escritorio o claude.ai) haz clic en **Complementos** en la barra lateral (o entra a `claude.ai/plugins`), luego en **Agregar → Cargar complemento**. Si tu barra dice **Personalizar**, el camino es **Personalizar → Habilidades → + → Crear habilidad → Cargar una habilidad**.
3. Selecciona el `.zip`, actívala y abre un chat nuevo.

El nombre de los menús puede cambiar según tu versión. En Claude Code, descomprime la carpeta dentro de `.claude/skills/`.

Funciona en todos los planes de Claude, incluido el Free. Si no te deja, revisa en **Configuración → Capacidades** que esté encendido **Ejecución de código y creación de archivos** (en algunas versiones se llama **Crear y editar archivos**). Pasos revisados en la ayuda oficial de Claude el 15 de diciembre de 2026.

## Tu ficha y tu bitácora

- Se guardan **solo si aceptas**, en una carpeta con el nombre del módulo, en tu computadora.
- En un chat sin archivos, el mentor te las entrega para que las guardes y se las pegues la próxima vez.
- Nunca guarda dirección, ubicación exacta, teléfono, contraseñas ni nombres de otras personas.

## Límites

- No sustituye el manual de tu equipo, ni las reglas de tu país, ni a un instructor.
- Se probó contra una IA normal con dudas de principiantes, pero es una primera versión. Si te contesta algo mal, escríbeme a
  contacto@ramdron.com.
- Los datos de equipos y de redes cambian; los archivos dicen de qué fecha son.

## También

[**Mentor de creadores**](https://github.com/ramdron/mentor-creadores): el mismo método para quien empieza a subir videos de cualquier tema, con una plantilla para hacer
tu propio mentor.

## Licencia

[Licencia de uso de RamDron](LICENSE): puedes usarlo sin pagar, también para tu canal, tu trabajo o tu negocio, y adaptarlo
para ti. Lo que hagas con él es tuyo. Sin permiso por escrito no se puede vender, republicar ni usar su contenido para hacer otro
producto.

Hecho por RamDron · ramdron.com

---

# RamDron FPV Mentor (English)

An FPV drone mentor for your AI assistant. It helps you start flying and make your flights look good on video, and **it
remembers you**: your drone, your level and how you like things explained.

**The mentor answers in Spanish.** It was written and tested for Spanish-speaking beginners. This section only explains
what the project is.

It is a *skill*: a folder of instructions your AI reads when you ask about the topic. It is not a program and it does not
send your data anywhere.

## What is inside

| Module | For whom | Examples of what you can ask |
|---|---|---|
| **Vuelo** (flight, `mentor-fpv-vuelo`) | People who are starting to fly | "Which drone should I buy first?", "my drone won't arm", "it vibrates and the motors come back hot", "what should I practice today?" |
| **Video** (`mentor-fpv-video`) | People who record and publish their flights | "My footage is shaky", "which camera should I mount?", "it looks pixelated on Instagram", "give me a title for this flight" |

The flight module has guides for **82 faults, repairs and common questions** (won't arm, one hot motor, water, smoke, dead receiver,
soldering…), 11 Betaflight settings and 49 goggle messages.

You can install one or both. With both, they share your profile and each one tells you when a question belongs to the other.

## What makes it different

- **One test at a time.** For a fault it first gives the test that separates the causes, not ten possibilities.
- **Safety first.** Props off before testing motors; a swollen or hot battery comes before any other question.
- **It knows you.** With your permission it keeps a profile and a log on your computer, so you don't explain your gear again.
- **It adapts to you.** Tell it you want short answers, more conversation or fewer suggestions, and it remembers.

## How to install

1. Download the `.zip` of the module you want: [**Vuelo**](https://github.com/ramdron/ramdron-fpv-mentor/raw/main/descargas/mentor-fpv-vuelo.zip) · [**Video**](https://github.com/ramdron/ramdron-fpv-mentor/raw/main/descargas/mentor-fpv-video.zip). Do not unzip it.
2. In Claude (desktop app or claude.ai) click **Plugins** in the sidebar (or go to `claude.ai/plugins`), then **Add → Upload plugin**. If your sidebar shows **Customize**, the path is **Customize → Skills → + → Create skill → Upload a skill**.
3. Select the `.zip`, turn it on and start a new chat.

Menu names may change with your version. In Claude Code, unzip the folder into `.claude/skills/`.

It works on every Claude plan, including Free. If it does not let you, check in **Settings → Capabilities** that **Code execution and file creation** is on (some versions call it **Create and edit files**). Steps checked against Claude's official help on December 15, 2026.

## Your profile and your log

- They are saved **only if you agree**, in a folder named after the module, on your computer.
- In a chat without file access, the mentor hands them to you so you can save them and paste them next time.
- It never stores an address, exact location, phone number, passwords or other people's names.

## Limits

- It does not replace your equipment's manual, your country's rules or an instructor.
- It was tested against a plain AI on beginner questions, but this is a first version. If it gets something wrong, write to
  contacto@ramdron.com.
- Gear and platform facts change; the files say what date they are from.

## Also

[**Mentor de creadores**](https://github.com/ramdron/mentor-creadores): the same method for people who are starting to publish videos on any topic, with a template to
build your own mentor.

## License

[RamDron use license](LICENSE): you may use it at no cost, also for your channel, job or business, and adapt it for yourself.
What you make with it is yours. Without written permission you may not sell it, republish it or use its content to make another
product.

Made by RamDron · ramdron.com
