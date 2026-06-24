# Constitución del Proyecto · Vocaliza

> Principios y restricciones no negociables que guían todas las decisiones.
> Cualquier `spec`, `plan` o `task` debe respetar lo aquí escrito.

## Visión
Una app web sencilla que ayuda a un hispanohablante a **mejorar su pronunciación
en inglés**: muestra cómo se pronuncia una palabra (fonética IPA + audio), permite
**grabarse** y **compararse** con la referencia.

## Principios

1. **Simplicidad primero.** Empezamos con lo mínimo útil (MVP) sin IA. Nada de
   build steps, frameworks pesados ni backend si no es estrictamente necesario.
2. **Cero costos y cero claves.** Solo APIs gratuitas y sin API key. Si una
   funcionalidad requiere pago, se documenta como opcional/futura.
3. **Privacidad del audio.** La voz grabada del usuario **nunca sale del
   navegador**. No se sube a ningún servidor.
4. **Funciona offline-friendly.** Salvo la búsqueda de palabras (que requiere
   red), la app debe degradar con elegancia (ej. usar síntesis de voz local si
   no hay audio de la API).
5. **Accesible y en español.** La interfaz se dirige a un hispanohablante; los
   textos de UI están en español, el contenido a practicar en inglés.

## Restricciones técnicas

- **Plataforma:** Web (navegador moderno: Chrome/Edge/Firefox).
- **Stack:** HTML + CSS + JavaScript vanilla, en un solo archivo para el MVP.
- **Sin backend** en el MVP.
- **Contexto seguro:** el micrófono requiere `https://` o `localhost`.

## Fuera de alcance (por ahora)
- Reconocimiento de voz automático / scoring con IA.
- Cuentas de usuario, login, progreso persistente en la nube.
- App móvil nativa o de escritorio.

## Decisiones tomadas
| Decisión            | Elección                       | Fecha       |
|---------------------|--------------------------------|-------------|
| Plataforma          | Web (navegador)                | 2026-06-24  |
| Tipo de feedback    | Simple (sin IA al inicio)      | 2026-06-24  |
| Perfil del autor    | Con experiencia programando    | 2026-06-24  |
