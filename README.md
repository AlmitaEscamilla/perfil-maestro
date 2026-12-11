# perfil-maestro
# CV Toolkit con IA: CVs adaptados, cover letters y entrenamiento de entrevistas

Un conjunto de prompts para **Gemini** que convierte tus CVs dispersos en un **Perfil Maestro** y, a partir de él, te permite:

- Evaluar **qué tan compatible eres con una vacante** antes de perder tiempo postulando.
- Generar un **CV adaptado** a cada vacante sin volver a adjuntar nada.
- Escribir una **cover letter** basada solo en tu experiencia real.
- **Practicar entrevistas** con un simulacro y retroalimentación.

Todo en español, sin código y sin instalar nada. Solo necesitas una cuenta de Gemini con acceso a **Gems**.

> **Principio central:** la IA nunca debe inventar experiencia. Todos los prompts le prohíben crear datos, cifras o logros que no estén en tu perfil.

---

## Cómo funciona

```mermaid
flowchart TD
    A[Tus CVs actuales] --> B[Prompt 1<br/>Entrevista y análisis]
    B --> C[PERFIL_MAESTRO.md<br/>tu base de conocimiento]
    C --> D[Gem 1: CV y cover letter]
    C --> E[Gem 2: Entrenador de entrevistas]
    F[Vacante] --> D
    D --> G{Compatibilidad}
    G -->|60% o más| H[CV adaptado<br/>+ cover letter]
    G -->|Menos de 60%| I[Aviso + roles similares<br/>+ brechas a cerrar]
    H --> E
```

Gemini no recuerda conversaciones anteriores por sí solo. Por eso el flujo se divide en tres piezas:

| Pieza | Dónde se usa | Frecuencia |
|---|---|---|
| **Prompt 1** | Chat normal de Gemini | Una vez (y cuando actualices tu perfil) |
| **Prompt 2** | Instrucciones de un Gem | Cada vez que quieras postularte |
| **Prompt 3** | Instrucciones de un segundo Gem | Cada vez que te preparas para una entrevista |

---

## Inicio rápido

### 1. Construye tu Perfil Maestro (10–20 minutos)

1. Abre un chat nuevo en [Gemini](https://gemini.google.com).
2. Copia el contenido de [`prompts/01_onboarding_perfil_maestro.md`](prompts/01_onboarding_perfil_maestro.md) y pégalo.
3. Adjunta todos tus CVs (PDF, Word, etc.) y envía el mensaje.
4. Responde las preguntas de Gemini. Cuantas más cifras y detalles des, mejores serán tus CVs.
5. Al final, Gemini te entrega un bloque markdown. **Guárdalo como `PERFIL_MAESTRO.md`.**

Si quieres ver la estructura final antes de empezar, revisa la [plantilla](plantilla/PERFIL_MAESTRO.plantilla.md).

### 2. Crea el Gem de CVs y cover letters

1. En Gemini, ve a **Explorar Gems → Nuevo Gem**.
2. Pega el contenido de [`prompts/02_gem_cv_y_cover_letter.md`](prompts/02_gem_cv_y_cover_letter.md) en **Instrucciones**.
3. Sube tu `PERFIL_MAESTRO.md` como archivo de conocimiento.
4. Guarda el Gem.

Uso: abre un chat nuevo con el Gem, pega la vacante y recibirás el análisis de compatibilidad y, si corresponde, tu CV adaptado.

### 3. Crea el Gem de entrevistas

1. Crea otro Gem nuevo.
2. Pega [`prompts/03_gem_entrenador_entrevistas.md`](prompts/03_gem_entrenador_entrevistas.md) en **Instrucciones**.
3. Sube el mismo `PERFIL_MAESTRO.md`.

Uso: abre un chat, pega la vacante (y el CV que enviaste) y elige el modo: plan de preparación, simulacro, preguntas difíciles o negociación.

---

## Qué hace cada Gem

### Gem 1: CV y cover letter

1. **Analiza la vacante:** requisitos imprescindibles y deseables, y palabras clave para ATS.
2. **Evalúa la compatibilidad** contra tu Perfil Maestro y muestra un porcentaje con desglose:

   | Rubro | Peso |
   |---|---|
   | Requisitos imprescindibles | 60% |
   | Requisitos deseables | 15% |
   | Años y nivel de experiencia | 15% |
   | Industria o dominio | 10% |

   Cada requisito vale 100% (coincidencia fuerte), 50% (parcial) o 0% (sin evidencia). Si falta un requisito excluyente, el máximo es 59%.
3. **Decide según el resultado:**
   - **80% o más:** genera el CV.
   - **60% a 79%:** genera el CV y te señala las brechas.
   - **Menos de 60%:** no genera el CV. Te explica por qué, te propone de 3 a 5 roles similares donde tendrías más probabilidad de encajar, con términos de búsqueda, y las habilidades que más subirían tu porcentaje. Puedes forzar el CV con *"genera el CV de todos modos"*.
4. **Genera el CV adaptado** en markdown, con formato compatible con sistemas ATS.
5. **Cover letter** bajo demanda (*"cover letter"*): de 250 a 350 palabras, o 150 con *"cover letter corta"*.

Comandos útiles: `Solo análisis`, `Versión 1 página`, `Versión 2 páginas`, `Más técnico`, `Más ejecutivo`, `Traduce al inglés`, `Roles similares`, `Actualiza mi perfil con: ...`.

### Gem 2: Entrenador de entrevistas

| Modo | Para qué sirve |
|---|---|
| **A. Plan de preparación** | Tu pitch de presentación, 5 historias STAR de tus logros reales y puntos donde te cuestionarán |
| **B. Simulacro completo** | Una pregunta a la vez, puntuación de 1 a 5 y retroalimentación después de cada respuesta |
| **C. Práctica puntual** | Solo las preguntas que quieras repasar |
| **D. Preguntas difíciles** | Cómo responder con honestidad a tus brechas y huecos |
| **E. Preguntas para el entrevistador y negociación** | Qué preguntar y cómo responder sobre salario |

---

## Capturas

> Las capturas están censuradas: sin datos personales y con información de ejemplo.



### Construcción del Perfil Maestro
<img width="1280" height="720" alt="1" src="https://github.com/user-attachments/assets/c526a33c-4197-442b-b348-549d6afbf390" />

<img width="1280" height="720" alt="2" src="https://github.com/user-attachments/assets/c5f7d8b3-1b84-4173-89ff-8b562040d618" />

### Creación de la Gem para adapatar CV's
<img width="1280" height="720" alt="3" src="https://github.com/user-attachments/assets/e81b87c4-d1db-4ee8-a9fe-49f0318661fe" />

<img width="1280" height="720" alt="4" src="https://github.com/user-attachments/assets/29b33acc-5ecd-4816-bebe-a0d8c104c235" />

### Análisis de vacante
<img width="1280" height="720" alt="5" src="https://github.com/user-attachments/assets/cb7e9623-f57c-4aaf-bfc4-7bb4aa95ebcc" />

### Evaluación de compatibilidad
<img width="1280" height="720" alt="6" src="https://github.com/user-attachments/assets/f7516b7a-f889-4d71-9610-e922cfdd5611" />
<img width="1280" height="720" alt="7" src="https://github.com/user-attachments/assets/fe13cd4b-88b9-4b2a-bc64-def20ec5a039" />

### Adaptación de CV a vacante compatible
<img width="1280" height="720" alt="8" src="https://github.com/user-attachments/assets/289af110-2fed-4ce4-87f8-596f00aa83e7" />

### Vacante con menos del 60%
<img width="1280" height="720" alt="9" src="https://github.com/user-attachments/assets/456cad9d-a97e-4bff-ac6c-5e7ce0630f76" />

<img width="1280" height="720" alt="11" src="https://github.com/user-attachments/assets/58bd62a5-ddb4-492a-aff6-c4d4af26f85a" />

<img width="1280" height="720" alt="10" src="https://github.com/user-attachments/assets/825f538c-6302-4c57-85c7-b700fedc6db6" />

### Creación de Simulador de entrevistas
<img width="1280" height="720" alt="12" src="https://github.com/user-attachments/assets/11378fcb-8060-47b8-a037-9f60c5dfd8de" />

## Personalización

Los prompts son texto plano, así que puedes editarlos antes de pegarlos:

| Quieres cambiar... | Dónde |
|---|---|
| El umbral de compatibilidad (60%) | `prompts/02_...`, Paso 2, punto c |
| Los pesos del porcentaje | `prompts/02_...`, Paso 2, punto b |
| La longitud de la cover letter | `prompts/02_...`, sección "Cover letter" |
| El idioma | Cambia el idioma de los prompts o escribe *"responde en inglés"* en el chat |
| El tono o el nivel de exigencia del entrevistador | `prompts/03_...`, o con *"más difícil"* / *"más amable"* |
| La estructura de tu perfil | Bloque "Paso 3" de `prompts/01_...` |

Estos prompts están diseñados para **Gemini**, pero la lógica es independiente del modelo. Con ajustes menores podrías usarlos en otras herramientas que permitan instrucciones persistentes y archivos de conocimiento (por ejemplo, GPTs personalizados o Proyectos de otros asistentes).

---

## Privacidad: léelo antes de usar

- **Tu `PERFIL_MAESTRO.md` es información personal sensible** (contacto, historial laboral, y en la sección 12 tu pretensión salarial y motivos de salida). **No lo subas a un repositorio público ni lo compartas.**
- Si haces un fork de este repo para tu uso, hazlo **privado** o mantén tus datos fuera de él. El `.gitignore` incluido protege las carpetas `perfil/`, `postulaciones/` y los archivos PDF/Word, pero verifica antes de cada commit con `git status`.
- Un archivo eliminado de un repo público **sigue visible en el historial**. Si subiste datos por error, cambia lo que se expuso (por ejemplo, tu teléfono) y reescribe el historial.
- Revisa la política de privacidad y de uso de datos de la herramienta de IA que utilices, y ajusta tu configuración de actividad si no quieres que tus conversaciones se usen para otros fines.
- **Revisa siempre el CV final antes de enviarlo.** Las IA se equivocan: verifica fechas, cifras y nombres.

---

## Estructura del repositorio

```
cv-toolkit/
├── README.md
├── LICENSE
├── .gitignore
├── prompts/
│   ├── 01_onboarding_perfil_maestro.md
│   ├── 02_gem_cv_y_cover_letter.md
│   └── 03_gem_entrenador_entrevistas.md
├── plantilla/
│   └── PERFIL_MAESTRO.plantilla.md
└── docs/
    └── capturas/
```

## Limitaciones conocidas

- Gemini no conserva memoria entre chats: debes subir el Perfil Maestro a cada Gem y actualizarlo cuando tu información cambie.
- Los enlaces a vacantes en LinkedIn y otros portales suelen estar bloqueados: copia y pega el texto completo.
- El porcentaje de compatibilidad es una **estimación orientativa**, no una predicción de que te llamarán o no.
- La disponibilidad de los Gems y sus límites de archivos dependen de tu plan y región.

## Contribuir

Las mejoras son bienvenidas: abre un *issue* o un *pull request* con ideas para otros idiomas, otros sectores (salud, legal, diseño, etc.) o mejores criterios de evaluación. **No incluyas datos personales reales en ningún issue ni PR.**

## Licencia

[MIT](LICENSE). Úsalo, modifícalo y compártelo libremente.

## Aviso

Este proyecto no está afiliado a Google. Es una colección de prompts de uso personal y educativo; no garantiza resultados en procesos de selección.
