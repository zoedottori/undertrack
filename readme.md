# UNDERTRACK — F1 CIRCUIT PHYSICS & INTELLIGENCE PLATFORM

**undertrack** es una web pensada para creadores de contenido de fórmula 1. busca transformar grandes cantidades de datos complejos —telemetría, circuitos, pilotos, neumáticos y condiciones de carrera— en información clara, accionable y lista para contar en vivo.

a través del análisis estadístico y machine learning (**agrupamiento de trazados por k-means**, **correlación de circuitos gemelos de pearson** y **perfiles de conducta de pilotos en 9 variables**), identifica patrones físicos que no son evidentes a simple vista. luego, conecta esa base verificada con inteligencia artificial (**groq cloud · `qwen/qwen3.8-27b`**) y persistencia (**supabase**) para ayudar a convertir esos hallazgos en guiones e historias con respaldo real.

el objetivo: mirar la fórmula 1 **MÁS ALLÁ DE LOS RESULTADOS** y traducir 4 horas de preproducción dispersa en una decisión narrativa clara en **menos de un minuto**.

---

## INTEGRANTE
* **ZOE DOTTORI**

---

## ENTREGAS

### ENTREGA 1 — HIPÓTESIS Y CONTEXTO
* **consigna:**
  * elegir un tópico (medios / creación de contenido) y formular una hipótesis de trabajo.
  * presentar los datasets seleccionados, un perfil de usuario (**mateo**, streamer de f1), las funcionalidades principales y referentes de diseño e interfaz.
* **enlaces:**
  * presentación entrega 1 y 2: https://www.figma.com/deck/Kb1HjxiWL3kISvR1UWg6Ce/entrega-uno-y-dos---zoe?node-id=1-42&t=Q3t8jyauj1cGhCbV-1

### ENTREGA 2 — PROTOTIPO DE BAJA FIDELIDAD
* **consigna:**
  * presentar el flujo de la app en papel, figma o esquema digital, evidenciando cómo interviene la ia en el proceso.
  * fundamentar los descubrimientos basados en datos y por qué el diseño responde a la hipótesis planteada.
* **enlaces:**
  * presentación entrega 1 y 2: https://www.figma.com/deck/Kb1HjxiWL3kISvR1UWg6Ce/entrega-uno-y-dos---zoe?node-id=1-42&t=Q3t8jyauj1cGhCbV-1

### ENTREGA 3 — PROTOTIPO ONLINE FUNCIONAL
* **consigna:**
  * publicar la app operativa, con integración de ia en tiempo real (**groq api**).
  * incluir una página de racional que explique la hipótesis, el procesamiento de datos y el rol de la ia.
  * demo en vivo durante la clase.
* **enlaces:**
  * url del prototipo online funcional: https://undertrackentregatres.vercel.app/
  * link de presentación entrega 3: https://www.figma.com/deck/lLHgU3QCCDDmR7rKRdABd2

### ENTREGA 4 — VERSIÓN FINAL DE LA APP Y RACIONAL
* **consigna:**
  * presentar el mayor grado de avance alcanzado, con demo en vivo.
  * explicar y defender las decisiones de diseño, datos y prompting tomadas a lo largo del proyecto.
* **enlaces y entregables:**
  * url del prototipo online funcional: https://undertrack-app.vercel.app/
  * mesa de redacción (ia + supabase): https://undertrack-app.vercel.app/redaccion
  * racional de diseño + modo pirueta (html): https://undertrack-app.vercel.app/racional
  * link de presentación entrega 4 (figma deck): https://www.figma.com/deck/R7iLoGpIJJqOM7iI3XqnVI

### ENTREGA FINAL — PRESENTACIÓN Y DEFENSA INTEGRAL
* **consigna:**
  * pitch completo de **15 minutos** (10 minutos de presentación + 5 minutos de demo en vivo de la web, redacción y racional/pirueta), haciendo foco en el **backoffice** (metodología **crisp-dm**, fórmulas, k-means, pearson, apis, prompts y decisiones de diseño).
* **enlaces y entregables:**
  * presentación final / pdf (figma deck): https://www.figma.com/deck/0zXAkMHmjMXmhCIvJhz8HY
  * archivos exportados en el repo: `entregas/entrega_final/` (`ENTREGA FINAL - ZOE (UNDERTRACK).pdf`, `ENTREGA FINAL - undertrack - explicación.pdf`, `ENTREGA FINAL - undertrack - guión.pdf`)

---

## DESCRIPCIÓN DEL PROYECTO

**undertrack** acompaña la recta final de la temporada 2026 (**interlagos r21 → las vegas r22 → qatar r23 → abu dhabi r24**) analizando cómo las variables físicas de la pista condicionan el rendimiento mecánico y el estilo de manejo de los pilotos:

* **01 · PORTADA HERO**
  contexto del gran premio activo, cuenta regresiva en vivo hacia la carrera y selector de rondas con estética de boxes.

* **02 · SUPERFICIE (UNDER THE SURFACE)**
  agrupamiento no supervisado **k-means (k=4)** sobre 5 variables físicas normalizadas (`% curvas lentas`, `% curvas rápidas`, `% acelerador a fondo`, `severidad brembo 1–5`, `abrasión pirelli 1–5`), compuestos c1–c5 y proyección de **the cliff** (vuelta crítica donde el desgaste supera el costo de boxes).

* **03 · CLIMA**
  temperatura ambiente y de asfalto, humedad, viento y sensibilidad térmica del chasis (`<40°c` vs `≥40°c`), mostrando cómo el salto térmico cambia el rendimiento neto de cada equipo.

* **04 · GEMELO (THE SIGNAL)**
  correlación multivariable de **pearson** entre circuitos de continentes opuestos (`interlagos` ↔ `red bull ring` con `r = 0.846`; `bakú` ↔ `las vegas` con `r = 0.824`) para anticipar comportamiento mecánico.

* **05 · PILOTOS (UNDER THE HELMET)**
  matriz de conducta real en **9 variables objetivas** y clasificación en **5 arquetipos** (*élite metronómico*, *élite agresivo*, *piloto de lluvia*, *gestor de midfield*, *oportunista*), con despliegue de cartas y consistencia `σ`.

* **06 · EL CRUCE (THE CROSSOVER)**
  matriz interactiva **pista × clima × piloto** (match vs mismatch) que evalúa cuándo la geometría del trazado neutraliza la ventaja del auto o potencia un estilo agresivo, sumando el impacto asimétrico del safety car.

* **07 · REDACCIÓN (IA + SUPABASE)**
  mesa editorial conectada a **groq (`qwen/qwen3.8-27b`)** vía proxy serverless (`/api/groq`) con temperatura baja (`0.2–0.3`). inyecta únicamente la base verificada (`prompts/informacion_para_groq.md`), exige un bloque **respaldo** verificable en cada respuesta y guarda el historial autenticado por circuito en **supabase** (`chat_history`).

* **08 · RACIONAL Y PIRUETA (`racional.html`)**
  memoria editorial de diseño en papel crudo (`#F4F2EE`) y tinta cálida (`#1C1A17`) —pensada en contraste con la estética de vivo de **undertrack**— que documenta los **8 descubrimientos empíricos**, la bitácora de descartes de ia y un **modo pirueta** espacial en 3d para recorrer las tarjetas sin perder el hilo.

---

## ESTRUCTURA DEL REPOSITORIO

la organización de carpetas responde a la estructura solicitada por la cátedra:

```text
F1/
├── readme.md                     # descripción, integrante, entregas, estructura y fuentes
├── decisiones.md                 # registro fechado de hipótesis, descartes y decisiones
├── .gitignore                    # exclusiones de archivos y claves
├── index.html                    # redirección raíz hacia app/index.html
├── vercel.json                   # rewrites para deploy en vercel
├── datasets/                     # 20 archivos csv originales sin procesar + diccionario.md
├── datasets_procesados/          # 20 csv normalizados + diccionario_de_datos.md
│   ├── datasets_maestros/        # tablas consolidadas por circuito y piloto
│   └── datos_cruzados/           # cruces de clima, compuestos, gemelos y conducta
├── diseno/
│   ├── referencias/              # referentes visuales, logos, pilotos, escuderías, crops e inspiración/
│   └── prototipos/               # flujo en baja, prototipo_v1/, prototipo_v2/, components/, pantalla superficie/
├── prompts/                      # prompts versionados y base verificada para groq
│   ├── prompt_plan_v1.md
│   ├── prompt_plan_v2.md
│   └── informacion_para_groq.md
├── codigo/                       # scripts python de descarga, limpieza, cruce y modelado
├── entregas/                     # registro documental por entrega
│   ├── entrega_1/
│   ├── entrega_2/
│   ├── entrega_3/
│   ├── entrega_4/
│   └── entrega_final/            # pdfs finales, guión y material de presentación
└── app/                          # directorio de producción web
    ├── index.html                # experiencia principal scrollytelling
    ├── redaccion.html            # mesa editorial ia (groq) + historial (supabase)
    ├── racional.html             # memoria de diseño + modo pirueta
    ├── api/groq.js               # proxy serverless para groq cloud
    ├── estilos.css               # estilos globales
    ├── script.js                 # lógica interactiva y scroll
    ├── data/                     # datos procesados para el frontend
    └── assets/                   # circuitos, escuderías, fondos, pilotos y pirueta y racional/
```

---

## FUENTES DE DATOS

1. **ERGAST MOTOR RACING DATABASE**
   tiempos de vuelta oficiales, cronometraje de paradas en boxes, clasificaciones y resultados históricos (`2018–2026`).

2. **OPENF1 API**
   telemetría de compuestos por vuelta (`soft`, `medium`, `hard`) y registros meteorológicos minuto a minuto de pista y aire.

3. **PIRELLI MOTORSPORT ARCHIVE**
   niveles de abrasión del asfalto y nominaciones oficiales de compuestos secos (`c1` a `c5`).

4. **FIA CIRCUIT HOMOLOGATION & BREMBO DATA**
   topografía, longitud oficial, cantidad de curvas y escalas de severidad de frenada en fuerzas g.
