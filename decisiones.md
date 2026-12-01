# DECISIONES DE PROYECTO — UNDERTRACK

registro cronológico y temático de lo que **probé**, **descarté** y **decidí** a lo largo del desarrollo de **undertrack**, desde la definición del problema y el procesamiento de datos hasta el diseño de la web, el racional con modo pirueta y la presentación final.

---

## 01 · METODOLOGÍA, HIPÓTESIS Y RECORTE DE ALCANCE

### 2026-09 / 10 · DEFINICIÓN DEL PROBLEMA Y METODOLOGÍA CRISP-DM
* **decisión:** estructurar todo el proyecto bajo el estándar **crisp-dm** (comprensión del negocio → comprensión de datos → preparación → modelado → evaluación → despliegue) en lugar de explorar datasets al azar.
* **por qué:** el usuario objetivo (**mateo**, 24 años, creador de contenido de f1 en twitch y youtube) perdía entre **3 y 4 horas** cruzando planillas, pdfs estáticos de pirelli (que no se recalculan si la pista sube 8°c) y live timing oficial antes de cada vivo. el criterio de éxito no era predecir ganadores como una casa de apuestas, sino **bajar su preproducción a menos de un minuto** con respaldo empírico.

### 2026-10 · RECORTE TEMPORAL Y TERRITORIAL (ERA MODERNA + GIRA FINAL 2026)
* **qué descarté:**
  * **datos históricos de los años 90:** la ia sugirió estimar telemetría previa a 2018, pero fue **descartado por rigor ético y técnico** porque no existía telemetría de sensores comparables.
  * **recorte genérico de barrios/comunas o solo un gp aislado:** se ajustó el recorte territorial exclusivamente a **circuitos grado 1 homologados por la fia** y el recorte temporal a la recta final real de la temporada 2026: **interlagos (r21)** como punto de partida, seguido carrera a carrera por **las vegas (r22)**, **qatar · lusail (r23)** y el cierre en **abu dhabi (r24)**.
* **qué quedó afuera del modelo:** la carga aerodinámica confidencial de túnel de viento (sin datos públicos verificables) y simulaciones estocásticas de choques o salidas exactas de safety car (agregarían ruido aleatorio).

### 2026-10 / 11 · AJUSTE DE LA HIPÓTESIS DE TRABAJO
* **hipótesis final:** *"si bien el auto define el piso de rendimiento de un piloto, la geometría del circuito determina su techo: ciertas pistas neutralizan la ventaja mecánica y premian estilos agresivos u oportunistas, al punto de que trazados geográficamente distantes comparten patrones de curvas y exigencias mecánicas idénticas."*

---

## 02 · DATOS, PROCESAMIENTO Y MODELADO

### 2026-10 · HOMOGENEIZACIÓN DE 20 DATASETS CRUDOS
* **decisión:** procesar los **20 datasets crudos** (`datasets/`) hacia **20 datasets procesados** (`datasets_procesados/`), más tablas maestras (`datasets_maestros/`) y cruces (`datos_cruzados/`), cubriendo **+187.000 vueltas limpias (2018–2026)**, **31 circuitos** y **173 grandes premios**.
* **por qué:** las fuentes hablaban idiomas distintos. se unificaron tiempos a **milisegundos**, se filtraron vueltas sucias (salida/entrada a boxes y neutralizaciones), se estandarizaron variables físicas con **z-score** y se vincularon por claves relacionales (`race_id`, `driver_id`, `circuit_id`, `lap_number`, `stint_number`).

### 2026-10 · K-MEANS (K=4) PARA FAMILIAS FÍSICAS DE CIRCUITOS
* **decisión:** usar clustering no supervisado **k-means** con **k=4** (validado por método del codo) sobre 5 variables físicas normalizadas (`% curvas lentas`, `% curvas rápidas`, `% acelerador a fondo`, `severidad brembo 1–5`, `abrasión pirelli 1–5`).
* **resultado:** emergieron 4 familias claras (**carga lateral**, **stop & go**, **mixtos**, **urbanos**), demostrando que la clasificación geográfica tradicional no explica el desgaste mecánico.

### 2026-10 · CORRELACIÓN DE PEARSON PARA CIRCUITOS GEMELOS
* **decisión:** cruzar características físicas de todos los trazados mediante **correlación de pearson**.
* **hallazgo clave:** pistas en continentes opuestos comparten exigencia mecánica idéntica (`interlagos` ↔ `red bull ring` con `r = 0.846`; `bakú` ↔ `las vegas` con `r = 0.824`).

### 2026-10 / 11 · MATRIZ DE CONDUCTA DE PILOTOS (9 VARIABLES → 5 ARQUETIPOS)
* **decisión:** dejar de rankear pilotos solo por puntos o victorias y medir **9 dimensiones objetivas** (consistencia `σ`, total paradas, posición mediana, 1er pitstop, `% en puntos`, stint más largo, puestos ganados, delta lluvia, delta safety car).
* **resultado:** surgieron 5 arquetipos (**élite metronómico**, **élite agresivo**, **piloto de lluvia**, **gestor de midfield**, **oportunista**) que permiten cruzar **match vs mismatch** contra las 4 familias de pista, la sensibilidad térmica (`<40°c` vs `≥40°c`) y el impacto asimétrico del safety car (`+13.4 pp` en urbanos caóticos).

---

## 03 · DISEÑO UX/UI, RACIONAL Y MODO PIRUETA

### 2026-11 · FLUJO LINEAL CON ANCLAS PARA EL VIVO
* **decisión:** diseñar un recorrido principal en **scrollytelling lineal** (`portada hero → superficie → clima → gemelo → pilotos → el cruce → redacción`) para que el creador entienda primero la física y el clima antes de juzgar al piloto, pero sumando **anclas en el menú superior** para saltar a cualquier módulo en 1 clic durante un directo.
* **descarte:** se descartó un dashboard saturado de gráficos continuos o un chat flotante donde el usuario tuviera que escribir desde cero en medio del stream.

### 2026-11 · FRONTERA VISUAL: UNDERTRACK VS RACIONAL
* **por qué son tan distintos:**
  * **undertrack (`index.html`, `redaccion.html`):** estética de vivo y telemetría nocturna (`#09090B`, acento lima `#D4FF32`, alerta `#FF1801`), alto contraste y controles táctiles para leer rápido frente a cámara.
  * **racional (`racional.html`):** memoria editorial de diseño en papel crudo (`#F4F2EE`), tinta cálida (`#1C1A17`), tipografía **inter (100 thin a 900 black)** + **caveat** para anotaciones manuscritas y silencios amplios para bajar el ritmo y leer decisiones sin ruido.

### 2026-11 · DE FIGMA AL CÓDIGO REAL Y MODO PIRUETA
* **decisión:** abandonar las limitaciones de los bocetos estáticos (donde no existían hovers con cotas físicas, pop-ups de respaldo, filtros por ronda ni historial autenticado) y llevar el prototipo a código real.
* **pirueta (`racional.html`):** se incorporó un toggle `racional | pirueta` que transforma el documento en una experiencia espacial 3d navegable por tarjetas, manteniendo la silueta de mateo como sticker integrado al texto y un índice lateral rotativo de recorrido completo.
* **descarte visual:** se descartó la propuesta de pintar el circuito con **12 colores degradados** por exceso de ruido cognitivo; se redujo a línea monocromática con 3 puntos de tensión física.

---

## 04 · INTELIGENCIA ARTIFICIAL, BACKOFFICE Y SUPABASE

### 2026-11 · FRONTERA ESTRICTA ENTRE CÁLCULO E IA
* **decisión:** **todo cálculo matemático** (k-means, pearson, the cliff, deltas térmicos) ocurre en `python` y `js` **antes** de llegar a la pantalla. la ia **nunca inventa cifras**.
* **implementación (`app/api/groq.js` + `app/redaccion.html`):**
  * conexión a **groq cloud** usando el modelo **`qwen/qwen3.8-27b`** a través de un proxy serverless en vercel (`/api/groq`) para proteger la `GROQ_API_KEY`.
  * **system prompt** con temperatura baja (**`0.2–0.3`**), inyección exclusiva de la base verificada del circuito activo (`prompts/informacion_para_groq.md`) y obligación de devolver un bloque **respaldo** verificable en verde suave.
* **descarte:** se descartaron adjetivos sensacionalistas y respuestas largas sin cita de datos porque destruyen la credibilidad técnica de mateo ante su audiencia.

### 2026-11 · INTEGRACIÓN DE SUPABASE (AUTH + HISTORIAL)
* **decisión:** sumar **supabase** en `redaccion.html` para autenticación real de usuarios (login / sign up) y persistencia en la tabla **`chat_history`**, organizada con carpetas plegables por circuito para que el creador guarde y recupere sus guiones previos antes de salir al aire.

---

## 05 · PRESENTACIÓN FINAL (ENTREGA FINAL)

### 2026-11-30 · ESTRUCTURA DE LA DEFENSA (15 MINUTOS) Y DISEÑO EN FIGMA
* **decisión:** dividir los 15 minutos en **10 minutos de pitch estructurado** + **5 minutos de demo en vivo** (mostrando la web, la mesa de redacción con groq/supabase y el racional/pirueta), poniendo énfasis en el **backoffice** (crisp-dm, fórmulas, k-means, pearson, apis y prompts).
* **decisión visual de la deck (`16:9` en figma):** priorizar **más slides y más minimalistas** en lugar de comprimir texto, respetando la identidad tipográfica (**minúsculas / TODO MAYÚSCULA**, contraste **thin vs black**), la paleta de **undertrack** y del **racional**, y diagramas de diseño de la información inspirados en las referencias de `entregas/entrega_final/presentación/inspiración de ppt/`.
