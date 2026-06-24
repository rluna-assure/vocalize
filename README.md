# 🎙️ Vocaliza

App web sencilla para que un hispanohablante practique su **pronunciación en
inglés americano (en-US)**: busca una palabra o frase, escucha cómo se pronuncia,
**grábate**, **compárate** con la referencia y recibe una **calificación de 0 a 100**.

Todo corre en el navegador: **sin backend, sin build, sin claves de API y gratis**.
Tu voz grabada **nunca sale del navegador**.

---

## Requisitos

- **Navegador:** Chrome o Edge (recomendados). El micrófono y la calificación
  automática usan la Web Speech API, mejor soportada ahí.
  - En Firefox/Safari la app funciona, pero **sin** calificación automática.
- **Python 3** *o* **Node.js** — solo para servir la carpeta en `localhost`
  (el micrófono exige un contexto seguro: `https://` o `localhost`).

> ⚠️ Abrir el `index.html` con doble clic (`file://`) **deshabilita el micrófono**
> en Chrome. Hay que servirlo por `localhost` como se indica abajo.

---

## Cómo iniciar el proyecto

Desde la carpeta del proyecto (`vocaliza/`), levanta un servidor local:

### Opción A · Python

```bash
python -m http.server 8000
```

### Opción B · Node.js

```bash
npx serve -l 8000
```

Luego abre en Chrome o Edge:

```
http://localhost:8000
```

La primera vez que grabes, el navegador pedirá **permiso de micrófono**: acéptalo.

---

## Cómo se usa

1. Elige el modo **🔤 Palabra** o **💬 Frase**.
2. Escribe el texto (o haz clic en un *chip* de ejemplo) y pulsa **Buscar / Practicar**.
3. Pulsa **🔊 Escuchar referencia** (o **🐢 Lento**) para oír la pronunciación en-US.
4. Pulsa **Grabar**, di la palabra/frase y pulsa **Detener**.
5. Usa el **comparador** para alternar entre **🔊 Referencia** y **▶️ Mi grabación**.
6. Mira tu **calificación de 0 a 100** y el texto que el sistema te entendió.

---

## Funcionalidades

- **Palabra:** IPA + significado + audio real, vía `dictionaryapi.dev`.
- **Frase:** pronunciación de referencia con síntesis de voz (`en-US`).
- **Grabación local** con `MediaRecorder` (no se sube a ningún servidor).
- **Comparador** referencia ↔ tu voz.
- **Calificación 0–100** con reconocimiento de voz (`SpeechRecognition`, en-US)
  comparando lo reconocido contra el objetivo (distancia de Levenshtein).
- **Inglés americano (en-US)** en audio, IPA y voz de síntesis.

---

## Tecnologías

| Necesidad                  | Tecnología                              | Coste  |
|----------------------------|-----------------------------------------|--------|
| Fonética IPA + significado | `api.dictionaryapi.dev` (REST, sin key) | Gratis |
| Audio de referencia (en-US)| Campo `phonetics[].audio` (`-us.mp3`)   | Gratis |
| Audio de respaldo / lento  | `SpeechSynthesisUtterance` (`en-US`)    | Gratis |
| Grabar voz                 | `getUserMedia` + `MediaRecorder`        | Gratis |
| Calificación               | `SpeechRecognition` (Web Speech, en-US) | Gratis |

---

## Estructura

```
vocaliza/
├─ index.html        # la app completa (HTML + CSS + JS vanilla, un archivo)
├─ README.md         # este archivo
└─ sdd/              # documentación dirigida por especificación
   ├─ constitution.md  # principios y restricciones no negociables
   ├─ spec.md          # qué debe hacer el sistema
   ├─ plan.md          # cómo se implementa
   └─ tasks.md         # desglose de tareas
```

---

## Notas y limitaciones

- La **calificación** mide qué tan bien se reconoció tu voz como texto, no fonema
  por fonema. Es una guía práctica, no un análisis acústico fino.
- `SpeechRecognition` en Chrome procesa el audio en sus servidores: requiere
  **conexión a internet** (sigue siendo gratis y sin clave).
- La voz `en-US` de síntesis depende de las voces instaladas en tu sistema
  operativo; si no hay ninguna en-US, se usa otra voz inglesa disponible.
