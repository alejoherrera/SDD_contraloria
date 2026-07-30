# SDD aplicado a productos institucionales

> **Aplicando los secretos de los ingenieros de software para exprimir la IA**
> Spec-Driven Development en labores legales y de fiscalización.

Deck de capacitación de 60 minutos sobre **uso responsable de IA generativa** en productos firmados (resoluciones, informes de auditoría, criterios jurídicos, oficios). Diseñado para una audiencia mixta de abogados, auditores y jerarcas.

**Autor:** Juan Alejandro Herrera López — Abogado y programador.

---

## Temas de la charla · palabras clave

Esta es la charla sobre **determinismo y temperatura en modelos de lenguaje** (además de SDD).
Si llegaste buscando alguno de estos términos, es aquí:

`determinismo` · `no determinismo` · `LLM estocástico` · `aleatoriedad` · `varianza de salidas`
`temperatura` · `temperature` · `T=0` · `top-p` · `nucleus sampling` · `top-k` · `muestreo`
`thinking budget` · `reproducibilidad` · `mismo prompt, respuestas distintas`
`Spec-Driven Development` · `SDD` · `criterios de aceptación` · `trazabilidad` · `auditabilidad`
`Gemini API` · `gemini-2.5-flash` · `gemini-2.5-pro` · `uso responsable de IA` · `CGR` · `Contraloría`

Los slides que tratan determinismo y muestreo son el **#/4 al #/10** (ver el mapa de la
presentación abajo), y el guion completo está en `docs/presentacion_completa.txt`
(bloques 2 y 3) con la chuleta técnica en `docs/notas_charla_muestreo.txt`.

---

## Qué es esto

Un deck `reveal.js` autocontenido (un único `index.html`) que enseña:

1. **Por qué los LLMs no son bases de datos** — y por qué eso importa cuando se firma un documento construido con IA.
2. **Qué controlan los parámetros de muestreo** — temperature, top-p, top-k, thinking budget.
3. **Spec-Driven Development (SDD)** — la metodología para producir documentos verificables con apoyo de IA.
4. **Un ejemplo de punta a punta** — contestación de demanda usando SDD sobre `gemini.google.com`, paso por paso.
5. **Buenas prácticas institucionales** — confidencialidad, auditabilidad, verificación humana.

Hay dos componentes interactivos que funcionan en el browser:

- 🎛️ **Slider de top-p y top-k** que muestra qué tokens sobreviven al filtrado antes del muestreo. Sin API, todo cliente.
- 🧪 **Consola de Gemini en vivo** que dispara 6 llamadas paralelas al API REST con dos valores de temperature distintos, para que la audiencia vea la varianza con sus propios ojos.

---

## Cómo verlo

### Opción 1 — Local (recomendada)

```bash
git clone https://github.com/alejoherrera/SDD_contraloria.git
cd SDD_contraloria
```

Abrí `index.html` en Chrome, Edge o Firefox. Navegá con flechas o `Espacio`.

> Para la demo en vivo del API: necesitás una API key gratis de [Google AI Studio](https://aistudio.google.com/apikey). Se guarda solo en el `localStorage` de tu browser — nunca se sube a ningún servidor.

### Opción 2 — GitHub Pages (si está habilitado)

`https://alejoherrera.github.io/SDD_contraloria/`

---

## Estructura del repo

```
SDD_contraloria/
├── index.html                              # Deck completo (26 slides)
├── README.md                               # Este archivo
├── .gitignore
│
├── kit/
│   └── demanda_anonimizada.txt             # Caso de ejemplo (estafa digital)
│                                           # totalmente anonimizado para uso público
│
└── docs/
    ├── presentacion_completa.txt           # Outline de toda la presentación
    │                                       # en texto plano (para imprimir o leer
    │                                       # durante la charla)
    │
    ├── notas_charla_muestreo.txt           # Chuleta del presentador:
    │                                       # qué es el "sorteo" del LLM, cómo
    │                                       # interactúan T/top-p/top-k, qué
    │                                       # combinaciones meter en el demo
    │
    └── specs/
        └── 2026-05-11_deck_contraloria.md  # Spec SDD de este propio deck
                                            # (sí, este proyecto fue construido
                                            # usando su propia metodología)
```

---

## Mapa de la presentación

| # | Slide | Bloque |
|--:|---|---|
| 0 | Portada | Apertura |
| 1 | Agenda | |
| 2 | Pregunta detonante | |
| 3 | SDD en una frase · desempacado | |
| 4 | El LLM es máquina de probabilidad | Técnica |
| 5 | Temperature · el termostato | |
| 6 | Top-k y top-p · teoría | |
| **7** | **🎛️ Top-k y top-p interactivo** | |
| 8 | El ajuste técnico no basta | |
| 9 | Demo en vivo · intro | Demo |
| **10** | **🧪 Demo consola Gemini** | |
| 11 | De código a productos | Metodología |
| 12 | Qué es SDD | |
| 13 | Los 4 pasos | |
| 14 | Paso 1 · Tesis | |
| 15 | Paso 2 · Criterios de aceptación | |
| 16 | Paso 3 · Borrador + Paso 4 · QA | |
| 17 | Ejemplo legal · contexto demanda | Ejemplo práctico |
| 18 | Paso 1 · prompt para spec | |
| 19 | Paso 2 · decisión humana | |
| 20 | Paso 3 · prompt de redacción | |
| 21 | Paso 4 · QA con tabla de criterios | |
| 22 | Confidencialidad y anonimización | Buenas prácticas |
| 23 | Auditabilidad · 5 archivos | |
| 24 | Verificación humana · 5 modos de falla | |
| 25 | Cierre | Cierre |
| 26 | Recursos y links | |

---

## La metodología SDD en un párrafo

Antes de pedirle a un LLM que redacte un producto institucional, definí una **especificación verificable**: tesis explícita, criterios de aceptación falsables (CA-01..CA-08), normas aplicables, prueba requerida. El LLM ejecuta la spec con etiquetas `[CA-XX]` que mapean cada párrafo al criterio que pretende satisfacer. Antes de firmar, se hace QA criterio por criterio en una tabla — no releyendo el texto completo. La idea no es que el modelo escriba mejor: es que **vos pienses mejor antes de hablarle**, y que el producto resultante sea **trazable y auditable**.

---

## Componentes técnicos

### Slide #/7 — Demo interactivo top-p / top-k

Visualización en JavaScript puro de cómo los filtros de muestreo recortan la distribución de candidatos. 12 tokens de ejemplo, sliders de `top-k` (1 a 12) y `top-p` (0.05 a 1.0). Los tokens se ponen verde o gris en tiempo real según los valores. Sin llamadas al API, sin dependencias.

### Slide #/10 — Demo en vivo del API de Gemini

Componente que llama al endpoint REST `generativelanguage.googleapis.com/v1beta/models/.../generateContent` en paralelo, 3 veces con T baja y 3 veces con T alta, usando el mismo prompt. Permite editar:

- Temperature baja y alta (0.0 a 2.0)
- Top-p (0.0 a 1.0) y top-k (1 a 100)
- Modelo (`gemini-2.5-flash` o `gemini-2.5-pro`)
- Max tokens
- **Thinking budget** (OFF / Auto) — clave para mostrar caos real en Gemini 2.5, que por defecto razona internamente y estabiliza salidas.

La API key vive solo en `localStorage` del browser. No se almacena en archivos del repo. Cumple R1: cero credenciales en código.

### Botones de copiar en los prompts

Slides #/18, #/19, #/20 y #/21 tienen el prompt completo dentro de una caja `prompt-box` con un botón de copiar al portapapeles. Pensado para que el presentador haga `Copiar → Cmd/Ctrl+Tab a gemini.google.com → Pegar` sin perder ritmo.

---

## Para presentarlo

Antes de la charla:

1. Conseguí una API key de [Google AI Studio](https://aistudio.google.com/apikey) (gratis).
2. Abrí el deck localmente y andá al slide #/10. Pegá tu key una vez — queda guardada.
3. Probá el botón "Generar 6 respuestas" con la combinación **"Caos real"** (T baja = 0.0, T alta = 1.8, top-p = 1.0, top-k = 100, thinking = OFF). Confirmá que la diferencia entre filas se ve clara.
4. Tené abierto en otra pestaña `gemini.google.com` listo para el ejemplo de la contestación de demanda.
5. Imprimí o tené a mano `docs/presentacion_completa.txt` y `docs/notas_charla_muestreo.txt` como chuleta.

Durante la charla, las combinaciones de la demo recomendadas están en la sección 8 de `notas_charla_muestreo.txt`.

---

## Para tomar prestado

Todo es MIT. Si querés:

- **Usar este deck tal cual** para una sesión interna de tu organización, dale.
- **Adaptarlo** a tu dominio (no jurídico, otro idioma, otra audiencia): forkealo y modifica los slides relevantes. La estructura aguanta.
- **Tomar solo los componentes interactivos** (el slider de top-p/k o la consola de Gemini en vivo) para incrustarlos en otro material: los componentes son autocontenidos en el `index.html`, fácil de portar.

---

## Proyectos relacionados

- [`SDD_LEGAL_app`](https://github.com/alejoherrera/SDD_LEGAL_app) — App web standalone para aplicar SDD a contestaciones de demanda. Versión browser de la metodología.
- [`SDD_legal`](https://github.com/alejoherrera/SDD_legal) — CLI/GUI en Python con integración directa a Gemini. Versión local de la metodología.

---

## Licencia

MIT. Tomá lo que sirva, adaptá lo que haga falta.

---

## Advertencia importante

Este material es **educativo e independiente**. No constituye documento oficial de ninguna institución. Los ejemplos usan entidades, casos y datos ficticios. Cualquier aplicación a un producto real exige verificación humana y respeto a las políticas de confidencialidad de su organización.

> La IA no garantiza calidad. SDD garantiza **trazabilidad y auditabilidad**. La calidad sigue saliendo del criterio profesional.
