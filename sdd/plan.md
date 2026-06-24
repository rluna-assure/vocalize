# Plan Técnico · Vocaliza (MVP)

> **Cómo** se implementa lo descrito en `spec.md`, respetando `constitution.md`.

## Arquitectura
App de **una sola página, un solo archivo** (`index.html`) con HTML + CSS + JS
vanilla. Sin backend, sin build. Todo corre en el navegador.

```
Navegador
 ├─ UI (HTML/CSS)
 ├─ Lógica (JS vanilla)
 ├─ fetch ──────────────► dictionaryapi.dev   (IPA + audio + significado)
 ├─ Web Speech API ─────► síntesis de voz local (fallback / modo lento)
 └─ MediaRecorder ──────► graba micrófono → Blob en memoria (no se sube)
```

## APIs y tecnologías

| Necesidad                 | Tecnología                              | Coste |
|---------------------------|-----------------------------------------|-------|
| Fonética IPA + significado| `api.dictionaryapi.dev` (REST, sin key) | Gratis|
| Audio de referencia real  | Campo `phonetics[].audio` de esa API    | Gratis|
| Audio de respaldo / lento | `SpeechSynthesisUtterance` (`en-US`)    | Gratis|
| Grabar voz del usuario    | `navigator.mediaDevices.getUserMedia` + `MediaRecorder` | Gratis|
| Reproducir audio          | `Audio` / elemento `<audio>`            | Gratis|

## Componentes de la UI
1. **Header** — título + descripción.
2. **Buscador** — input + botón; Enter dispara la búsqueda.
3. **Chips de ejemplo** — palabras sugeridas clicables.
4. **Tarjeta de palabra** — palabra, IPA, significado, botones Escuchar/Lento.
5. **Tarjeta de grabación** — Grabar/Detener, reproducir mi voz, `<audio>`.
6. **Barra de estado** — mensajes de carga/error.

## Flujo de datos clave
1. Usuario busca → `fetch(API + palabra)` → toma `data[0]`.
2. Se extrae: `word`, `phonetic`/`phonetics[].text` (IPA), `phonetics[].audio`,
   `meanings[0]` (tipo + definición). **Inglés americano:** se prefiere el
   registro cuyo audio termina en `-us` (sobre `-uk`/`-au`), tanto para el audio
   como para la IPA mostrada.
3. "Escuchar": si hay `audio` `-us` de la API y no es modo lento → reproducir ese
   URL; si falla o es lento → `speechSynthesis` con voz `en-US` (se elige una voz
   cuyo `lang` sea `en-US`; el reconocimiento para el scoring también usa `en-US`).
4. "Grabar": `getUserMedia({audio})` → `MediaRecorder` → `ondataavailable`
   acumula chunks → `onstop` crea `Blob` → `URL.createObjectURL` → `<audio>`.
5. Liberar URLs anteriores con `URL.revokeObjectURL` para no fugar memoria.

## Consideraciones / riesgos
- **Contexto seguro:** el micrófono exige `https://` o `localhost`. Abrir como
  `file://` deshabilita el micro en Chrome → **servir por localhost** en dev.
- **Carga asíncrona de voces:** `speechSynthesis.getVoices()` puede venir vacío
  al inicio → escuchar `onvoiceschanged`.
- **CORS:** dictionaryapi.dev permite peticiones desde el navegador (OK).
- **Formato de audio:** `MediaRecorder` usa `audio/webm` en Chrome (suficiente).

## Estructura de carpetas
```
vocaliza/
├─ index.html        # la app (MVP completo en un archivo)
└─ sdd/
   ├─ constitution.md
   ├─ spec.md
   ├─ plan.md
   └─ tasks.md
```

## Cómo ejecutar en desarrollo
Servir la carpeta por localhost (necesario para el micrófono), p. ej.:
- `python -m http.server 8000` → abrir `http://localhost:8000`
- o `npx serve` con Node.

## Evolución futura (no en MVP)
- Scoring automático con reconocimiento de voz (Web Speech `recognition` o API).
- Listas/mazos de palabras y seguimiento de progreso (localStorage).
- Resaltado fonema por fonema de los errores.
