# Especificación · Vocaliza (MVP)

> **Qué** debe hacer el sistema, desde la perspectiva del usuario.
> No describe **cómo** (eso va en `plan.md`).

## 1. Usuario objetivo
Hispanohablante que estudia inglés y quiere mejorar su **pronunciación** de
palabras concretas. Nivel de inglés: básico a intermedio.

## 2. Historias de usuario

### HU-1 · Buscar una palabra
**Como** estudiante, **quiero** escribir una palabra en inglés y buscarla,
**para** ver cómo se pronuncia.
- **Criterios de aceptación:**
  - [ ] Hay un campo de texto y un botón "Buscar" (y Enter también busca).
  - [ ] Al buscar, se muestra la palabra, su transcripción IPA y un significado.
  - [ ] Si la palabra no existe, se muestra un mensaje de error claro.

### HU-2 · Escuchar la pronunciación correcta
**Como** estudiante, **quiero** escuchar cómo suena la palabra,
**para** saber cómo debo pronunciarla.
- **Criterios de aceptación:**
  - [ ] Botón "Escuchar referencia" reproduce el audio.
  - [ ] Si la API tiene audio real, se usa ese; si no, síntesis de voz (en-US).
  - [ ] Botón "Lento" reproduce la palabra a velocidad reducida.

### HU-3 · Grabarme
**Como** estudiante, **quiero** grabar mi propia voz diciendo la palabra,
**para** poder escucharme.
- **Criterios de aceptación:**
  - [ ] Botón "Grabar" pide permiso de micrófono y comienza a grabar.
  - [ ] Indicador visual de que se está grabando.
  - [ ] Botón "Detener" finaliza y guarda la grabación en memoria del navegador.
  - [ ] El audio grabado no se sube a ningún servidor.

### HU-4 · Compararme con la referencia
**Como** estudiante, **quiero** reproducir mi grabación y la referencia,
**para** comparar y corregir mi pronunciación.
- **Criterios de aceptación:**
  - [ ] Botón para reproducir mi grabación.
  - [ ] Puedo alternar entre referencia y mi voz tantas veces como quiera.

### HU-5 · Práctica rápida
**Como** estudiante, **quiero** ejemplos sugeridos,
**para** empezar a practicar sin pensar qué buscar.
- **Criterios de aceptación:**
  - [ ] Se muestran "chips" con palabras difíciles de ejemplo.
  - [ ] Al hacer clic en un chip, se busca esa palabra automáticamente.

## 3. Requisitos no funcionales
- **Privacidad:** la voz del usuario permanece local (ver constitución).
- **Rendimiento:** la búsqueda responde en < 2 s con conexión normal.
- **Compatibilidad:** Chrome y Edge como navegadores primarios.
- **Idioma UI:** español. **Contenido a practicar:** inglés (en-US).

## 4. Estados y errores a contemplar
- Palabra no encontrada → mensaje de error.
- Sin conexión → mensaje al fallar la búsqueda.
- Permiso de micrófono denegado → mensaje explicativo.
- Palabra sin audio en la API → fallback a síntesis de voz.
- Navegador sin soporte de `MediaRecorder`/`speechSynthesis` → aviso.

## 5. Métrica de éxito del MVP
El usuario puede, en menos de 1 minuto: buscar una palabra, oírla, grabarse y
compararse — todo desde una sola pantalla.
