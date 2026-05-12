# Deck CGR - SDD aplicado a funciones legales y de fiscalizacion

**Fecha:** 2026-05-11
**Tipo:** feature nueva (deck de capacitacion)
**Estado:** COMPLETADA · 26 slides · 1135 lineas
**Ubicacion:** `C:\Users\aleja\SDD_contraloria\`

## Problema

La CGR usa progresivamente IA generativa (Gemini, ChatGPT) en productos institucionales: resoluciones, informes de auditoria, oficios de prevencion, criterios juridicos. Sin metodologia, el uso queda como "pedir al LLM que escriba el documento" -- riesgo de alucinacion, perdida de trazabilidad, dependencia de la suerte (temperature alta) y dificultad de auditarse a si mismo.

Existe ya un deck academico (`SDD_universitario/index.html`) que aplica Spec-Driven Development a trabajos universitarios. La metodologia y la estructura visual sirven, pero el contexto, los ejemplos y la audiencia son distintos.

Hace falta una version institucional CGR que:
- Mantenga la fundamentacion tecnica (LLM como maquina de probabilidad, temperature, top-k/top-p).
- Mantenga el flujo SDD de 4 pasos.
- Mantenga ejemplos del mundo legal (productos juridicos: resoluciones, criterios).
- **Amplie** a funciones de fiscalizacion (informes de auditoria, hallazgos, prevenciones, oficios).
- Explique las buenas practicas de uso de Gemini desde un aplicativo institucional (confidencialidad, anonimizacion, auditabilidad, verificacion humana).
- Demuestre **en vivo** la aleatoriedad del API (temperature alta vs baja sobre el mismo prompt) para que la audiencia internalice por que la metodologia importa.
- Incluya un taller interactivo donde el participante (auditor o abogado) arme un plan SDD para un producto institucional propio.

## Cumplimiento constitucional

No aplica: el proyecto SDD_contraloria es nuevo y vive en Universo A (carpeta personal del autor) por ahora. Si en el futuro se traslada a infraestructura CGR (Universo B, `eureka-493319`), se evaluara entonces. Por ahora el deck es contenido educativo, no infraestructura institucional.

## Solucion propuesta

Crear `C:\Users\aleja\SDD_contraloria\index.html`: deck reveal.js auto-contenido, derivado visualmente de `SDD_universitario/index.html` (NO se edita el original, R-feedback).

### Estructura visual

Reutilizar:
- Reveal.js 5.1.0 desde CDN, tema white.
- Paleta de colores (var --accent #0b76c4, --accent2 #6a2acb).
- Sistema de chips, boxes, flow steps, KPIs, taller workshop.

**Adaptaciones de identidad:**
- Header: en lugar de "PARTICIPACION EN CLASE - DERECHO INFORMATICO" -> "CAPACITACION CGR - USO RESPONSABLE DE IA".
- Footer: en lugar de la metadata academica -> contexto institucional.
- Paleta: mantener azul corporativo (coincide con CGR cromaticamente).

### Formato

- **Duracion total:** 60 minutos.
- **Modalidad:** charla con ejemplos practicos. NO es taller.
- **Componente interactivo:** unicamente el demo en vivo de aleatoriedad (1-2 minutos).
- **~22 slides** a ~2.5 minutos por slide en promedio.

### Estructura de contenido (~22 slides)

**Bloque 1 - Apertura (3 slides)**
1. Portada: "SDD aplicado a productos institucionales CGR".
2. Agenda: tecnica, metodologia, ejemplos (legal + fiscalizacion), taller, buenas practicas.
3. Pregunta detonante: "Si dos auditores usan el mismo prompt, obtienen el mismo informe?"

**Bloque 2 - Tecnica: LLM como maquina de probabilidad (4 slides)**
4. LLM = distribucion de probabilidad sobre el siguiente token.
5. Temperature: el termostato (con DEMO EN VIVO, ver abajo).
6. Top-k / Top-p: podar el espacio.
7. Cierre tecnico: el ajuste no basta -- necesitas metodologia.

**Bloque 3 - DEMO EN VIVO de aleatoriedad (2 slides + componente)**
8. Demo: mismo prompt, 3 corridas a temperature 0.2 -> casi iguales.
9. Demo: mismo prompt, 3 corridas a temperature 1.0 -> divergencia visible.
   - Componente embebido: input para API key (localStorage), select de temperature, textarea con prompt pre-cargado de un caso CGR neutro (ej: "Redacta una conclusion preliminar de un informe de fiscalizacion sobre proceso de contratacion"). Boton "Generar 3 veces" que llama al API REST de Gemini y muestra las 3 respuestas lado a lado.

**Bloque 4 - Que es SDD (3 slides)**
10. De especificar codigo a especificar productos institucionales.
11. Que es SDD: spec antes que borrador.
12. Los 4 pasos: tesis/pregunta -> criterios de aceptacion -> borrador -> QA.

**Bloque 5 - Los 4 pasos en detalle (4 slides)**
13. Paso 1: tesis y pregunta.
14. Paso 2: criterios de aceptacion (CA-XX) -- con ejemplos legales Y de fiscalizacion lado a lado.
15. Paso 3: borrador con etiquetas [CA-XX].
16. Paso 4: QA criterio por criterio.

**Bloque 6 - Ejemplos institucionales (6 slides)**
17. Ejemplo legal: SDD aplicado a una contestacion / criterio juridico. Tesis, CAs, borrador, QA. (Adaptado del proyecto SDD_legal del autor.)
18. Ejemplo fiscalizacion - intro: SDD aplicado a un informe de auditoria.
19. Fiscalizacion - Paso 1: tesis del informe ("la administracion incumple X norma porque Y").
20. Fiscalizacion - Paso 2: CAs (cita normativa, evidencia documental, cuantificacion del riesgo, recomendacion ejecutable, congruencia conclusion-recomendacion).
21. Fiscalizacion - Paso 3: estructura del informe con [CA-XX].
22. Fiscalizacion - Paso 4: autoQA del informe antes de firmar.

**Bloque 7 - Buenas practicas de uso de Gemini institucional (3 slides)**
23. Confidencialidad y datos sensibles: anonimizar antes, nunca subir cedulas, montos exactos, nombres de funcionarios bajo investigacion. Usar "Sujeto A", "Entidad X".
24. Cuentas y auditabilidad: cuenta institucional, no personal. Log de prompts. La verificacion humana es no negociable.
25. Limites: alucinacion de citas normativas, sesgos, dependencia de fecha de corte. El LLM nunca firma.

**Bloque 8 - Cierre (1 slide)**
22. Cierre: SDD no garantiza calidad, pero garantiza trazabilidad y auditabilidad. La verificacion sigue siendo humana.

**Eliminado:** Taller interactivo. Reemplazado por la charla con ejemplos practicos pre-resueltos en el deck (legal + fiscalizacion en los bloques 6 y 7) y el demo en vivo del API (bloque 3). Decision tomada con el usuario el 2026-05-11 al ver que un taller no encaja en una sesion de 60 minutos.

### Componentes tecnicos clave

| Componente | Comportamiento |
|---|---|
| **Demo aleatoriedad en vivo** | Llama a `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent` con `generationConfig.temperature` variable. Muestra 3 respuestas en columnas. API key en localStorage (clave: `gemini_api_key`), pedida solo la primera vez. |
| **Taller interactivo** | Formulario con campos pre-llenados con ejemplo CGR. Validacion ligera (campos no vacios). Boton "Generar QA" calcula score local (verde/amarillo/rojo segun completitud). Boton "Descargar plan" exporta TXT con todo el contenido. |
| **Generador de prompt** | Toma los datos del taller y arma un prompt copy-paste-ready para Gemini. |
| **Persistencia** | localStorage para api key + datos del taller (no se pierden si refresca). |

### Decisiones de diseno (confirmadas con el usuario el 2026-05-11)

- **Ubicacion:** `C:\Users\aleja\SDD_contraloria\` (Universo A, personal por ahora).
- **Base visual:** derivado de `SDD_universitario/index.html` pero sin modificar el original.
- **Audiencia:** mixta (auditores + abogados + jerarcas). Lenguaje accesible, ejemplos de ambos mundos.
- **Aleatoriedad:** demo en vivo con API Gemini, API key del asistente en localStorage.
- **Taller:** adaptado a fiscalizacion como caso principal (con opcion de caso legal).

## Archivos a crear

```
SDD_contraloria/
  index.html                              # Deck completo, auto-contenido
  README.md                               # Como abrir, requisitos (browser moderno, API key opcional)
  docs/
    specs/
      2026-05-11_deck_contraloria.md      # Esta spec
  kit/
    prompt_aleatoriedad_demo.txt          # Prompt neutro para la demo en vivo
    ejemplo_legal.txt                     # Caso legal (resolucion / criterio)
    ejemplo_fiscalizacion.txt             # Caso de auditoria (hallazgo + recomendacion)
```

## Archivos NO afectados

- `C:\Users\aleja\SDD_universitario\` -- solo lectura, no se toca (regla persistente).
- `C:\Users\aleja\SDD_legal\` -- referencia para el ejemplo legal, no se modifica.
- Repos existentes en GitHub -- no se publica nada todavia.

## Criterios de aceptacion

- **CA-01:** `index.html` abre en Chrome/Edge sin errores de consola y renderiza los slides con reveal.js.
- **CA-02:** El deck contiene los 9 bloques descritos arriba en el orden indicado.
- **CA-03:** El bloque tecnico mantiene la fundamentacion del deck universitario (LLM probabilistico, temperature, top-k/top-p).
- **CA-04:** Hay al menos un ejemplo completo del mundo **legal** (4 pasos SDD) y al menos un ejemplo completo del mundo de **fiscalizacion** (4 pasos SDD).
- **CA-05:** El componente de demo en vivo funciona: con API key valida, genera 3 respuestas con temperature configurable y las muestra lado a lado.
- **CA-06:** ~~Taller~~ (eliminado - charla no taller). El deck termina en el cierre tras buenas practicas.
- **CA-07:** El bloque de buenas practicas cubre: confidencialidad/anonimizacion, cuenta institucional, verificacion humana, alucinacion como limite.
- **CA-08:** No hay API key hardcodeada en el HTML ni en ningun archivo del proyecto (R1 global).
- **CA-09:** El deck funciona sin internet excepto para: (a) CDN de reveal.js, (b) llamada al API de Gemini durante la demo. Si no hay wifi, el resto del deck funciona normal.

## Estrategia de implementacion

Para evitar un commit gigante y permitir feedback iterativo:

1. **Fase 1 - Esqueleto (PR mental 1):** copiar estructura visual del universitario, slides 1-3 (apertura) + 12 (que es SDD) + 34 (cierre) como placeholders. Validar que abre y se ve bien. Aprobacion antes de seguir.
2. **Fase 2 - Bloque tecnico (PR mental 2):** slides 4-7. Sin demo en vivo todavia.
3. **Fase 3 - Demo en vivo de aleatoriedad (PR mental 3):** componente que llama al API. Probarlo end-to-end con una API key del usuario.
4. **Fase 4 - Pasos SDD y ejemplos (PR mental 4):** slides 13-22 (pasos + ejemplo legal + ejemplo fiscalizacion).
5. **Fase 5 - Buenas practicas (PR mental 5):** slides 23-25.
6. **Fase 6 - Taller (PR mental 6):** slides 26-33 con formulario y QA score adaptados.

Cada fase se entrega para revision antes de continuar. El usuario puede pedir ajustes sin tener que esperar el deck completo.

## Riesgos y mitigaciones

| Riesgo | Mitigacion |
|---|---|
| API key del usuario se filtra en commits | El deck pide la key en runtime y la guarda en localStorage. Nunca en archivos. R1. |
| El API de Gemini cambia el endpoint/formato | Pegar la URL completa y el shape del body en un solo lugar (constantes al inicio del JS). |
| Demo en vivo falla en sala (sin wifi, key invalida) | UI debe mostrar mensaje claro y permitir al presentador seguir con el resto del deck. Captura pre-grabada como fallback opcional (Fase 3 podria incluirla). |
| Contenido CGR puede ser sensible | Ejemplos usan casos genericos ("Entidad X", "Sujeto A"). No se referencia ningun informe real ni funcionario real. |
| El deck se confunde con material oficial CGR | Slide de cierre y footer dejan claro: contenido educativo del autor, no documento oficial de la institucion. |

## Cumplimiento de reglas globales

- **R1 (cero credenciales):** API key vive solo en localStorage del browser del usuario. Nunca en archivos del repo.
- **R5 (encoding Windows):** no aplica, HTML solo usa UTF-8.
- **R36 (SDD):** esta spec se crea antes de cualquier HTML. Aprobacion explicita pendiente.
- **R40 (preguntar dudas):** 4 decisiones criticas confirmadas con el usuario antes de redactar la spec.
- **Universo A/B:** proyecto en carpeta personal. No usa infra GCP. Si se publica como contenido CGR en el futuro, se reevalua.

## Preguntas abiertas (para resolver antes o durante implementacion)

1. **Modelo Gemini en la demo:** `gemini-2.5-flash` (rapido, gratis en free tier) vs `gemini-2.5-pro` (mejor pero con limites mas estrictos). Default propuesto: flash, con select para cambiar.
2. **Idioma:** solo espanol (igual que el universitario en su mayoria). Confirmar.
3. **Logo CGR:** ?incluir el logo institucional en la portada o evitarlo para no parecer documento oficial? Default propuesto: NO incluir logo CGR, solo titulo textual.
4. **Caso de fiscalizacion concreto:** ?un caso de contratacion administrativa, presupuesto, gestion documental, ciberseguridad...? Default propuesto: contratacion administrativa (es el dominio mas reconocible para audiencia mixta).
5. **Llamada a la accion al final:** ?invitar a la audiencia a un canal/repo/grupo donde se discute esto? Default propuesto: ninguna, solo cierre conceptual.
