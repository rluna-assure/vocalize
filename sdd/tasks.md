# Tareas · Vocaliza (MVP)

> Desglose accionable derivado de `spec.md` y `plan.md`.
> Marca `[x]` al completar. Cada tarea referencia su historia de usuario (HU).

## Fase 0 · Setup
- [x] T0.1 Crear estructura del proyecto (`index.html`, carpeta `sdd/`).
- [x] T0.2 Definir cómo se sirve en dev (localhost) y documentarlo (`README.md`).

## Fase 1 · Buscar palabra (HU-1)
- [x] T1.1 Maquetar buscador (input + botón) y disparar con Enter.
- [x] T1.2 Llamar a `dictionaryapi.dev` y parsear `data[0]`.
- [x] T1.3 Renderizar palabra, IPA y significado.
- [x] T1.4 Manejo de error "palabra no encontrada".

## Fase 2 · Escuchar referencia (HU-2)
- [x] T2.1 Botón "Escuchar" usando audio de la API si existe.
- [x] T2.2 Fallback a `speechSynthesis` (en-US) si no hay audio.
- [x] T2.3 Botón "Lento" con `rate` reducido.

## Fase 3 · Grabarme (HU-3)
- [x] T3.1 Pedir micrófono con `getUserMedia`.
- [x] T3.2 Grabar con `MediaRecorder`, indicador visual de grabación.
- [x] T3.3 Detener y guardar `Blob` en memoria; liberar URLs previas.
- [x] T3.4 Mensaje si se deniega el permiso de micrófono.

## Fase 4 · Compararme (HU-4)
- [x] T4.1 Botón para reproducir mi grabación.
- [x] T4.2 Elemento `<audio>` con controles para repetir.

## Fase 5 · Práctica rápida (HU-5)
- [x] T5.1 Chips de palabras de ejemplo.
- [x] T5.2 Click en chip → búsqueda automática.

## Fase 6 · Pulido y verificación
- [ ] T6.1 Probar en Chrome/Edge sirviendo por localhost (micrófono OK).
- [ ] T6.2 Probar palabra sin audio (fallback de voz funciona).
- [ ] T6.3 Probar palabra inexistente (error correcto).
- [ ] T6.4 Probar denegando el micrófono (mensaje correcto).
- [ ] T6.5 Revisar fugas de memoria de URLs de audio.

## Backlog (futuro, fuera de MVP)
- [x] B1 Scoring automático de pronunciación con reconocimiento de voz (Web Speech API, 0–100).
- [ ] B2 Listas de palabras + progreso con `localStorage`.
- [ ] B3 Resaltar fonemas con error.
- [x] B4 Modo "frase" además de "palabra".
