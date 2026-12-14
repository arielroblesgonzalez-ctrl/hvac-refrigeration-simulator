# Refrigeration Cycle Simulator · Simulador del Ciclo de Refrigeración

**EN** — Interactive, bilingual (English / Spanish) simulator of the vapor-compression refrigeration cycle for HVAC, medium-temperature and frozen applications.

**ES** — Simulador interactivo y bilingüe (inglés / español) del ciclo de refrigeración por compresión de vapor para HVAC, media temperatura y congelación.

## What it is for · Para qué sirve

| EN | ES |
|---|---|
| **Overview** of the cycle for non-specialists | **Visión general** del ciclo para no especialistas |
| **Validate** expected pressures and temperatures with plant teams | **Validar** presiones y temperaturas esperadas con los equipos de planta |
| **Spot anomalies**: compare field readings against theory, with likely causes | **Evidenciar anomalías**: comparar lecturas de campo con la teoría, con causas probables |
| **Log technical questions** together with the operating conditions | **Registrar preguntas técnicas** junto con las condiciones de operación |

## Features · Funciones

- Refrigerants: R-410A, R-134a, R-404A, R-290 (propane), R-717 (ammonia), R-744 (CO₂, subcritical and transcritical).
- Saturation pressures from P-T tables, with log-pressure interpolation.
- Estimated discharge temperature, compression ratio and technical alerts (floodback, flash gas, high discharge, vacuum, two-stage).
- **Auto-tune**: one click sets ideal condensing, superheat and subcooling targets for comfort, medium temp or frozen, and suggests suitable refrigerants. · Un clic fija las metas ideales según la aplicación.
- **Copy for AI**: copies the full current state (inputs, results, alerts, field readings) as JSON to the clipboard, ready to paste into an AI assistant with your question. · Copia el estado completo en JSON para preguntarle a una IA.
- **Animated alerts with “How to handle” tooltips**: market refrigerant per application, what to clean or check, what to track, and typical service life of compressors, heat exchangers, valves and filter driers. Animation can be turned off in *Prepare a client demo* (adds `&anim=0` to the link). · Advertencias animadas con consejos de cómo actuar; la animación se apaga desde *Preparar demo para cliente*.
- **Technology recommendations** (only when the case warrants it), with a hover tooltip computed for the current conditions: two-stage / booster design with intermediate pressure and per-stage ratios, compressor cooling, indirect glycol system for ammonia in comfort, refrigerant change for vacuum suction, evaporative condenser / floating head, and hot-climate CO₂ technologies. · Recomendaciones tecnológicas calculadas, solo cuando el caso lo amerita.
- **Ammonia (R-717) specific advice**: with R-717 selected, tips and references switch to industrial ammonia practice (open screw/reciprocating compressors, strainers instead of filter driers, oil analysis instead of acid tests, water in ammonia, purgers, IIAR 6), plus a food-plant option for the two-stage intermediate pressure and an NSF H1 oil check. · Consejos específicos para amoníaco.
- **Refrigerant-specific diagnostic templates**: CO₂ (R-744) transcritical/high-pressure practice (HPV, gas cooler approach, flash tank, CO₂ oils) and commercial HFC/HFO practice (POE oil, acid test, copper plating, glide of R-448A/R-449A, CIC/DTC liquid injection); safe oil draining with self-closing valves for ammonia. · Plantillas de diagnóstico por refrigerante.
- **Diagram colors by phase**: saturation (condensing / evaporating) is a stable color; gradients appear only in the superheat, desuperheating and subcooling zones that lead into the pipes. · Saturación en color estable, degradados solo en SH / SC.
- **Two-stage view**: when the two-stage recommendation appears, a button in its tooltip / breakdown (and a Diagram toggle) redraws the cycle as booster + intercooler + high stage with the computed intermediate pressure, ratios and discharges; leaving the scenario returns to single stage. · Vista en dos etapas.
- **Shell-and-coil intercooler detail**: the two-stage view shows the feed-valve tee before the coil, the booster dip tube (sparger), the subcooling coil at high pressure and the liquid leaving ~10 °F above intermediate saturation; the breakdown explains open flash tank vs. closed intercooler and real-plant level control. Two-stage is only suggested for low-temperature duty with a high ratio (never comfort, chillers or medium temperature). · Detalle del intercooler y regla de aplicabilidad.
- **Two-stage-aware alerts**: in the two-stage view, metrics, discharge/ratio alerts, the breakdown context and Copy for AI evaluate the proposed stages (booster | high stage) instead of the single-stage cycle; the high-discharge alert only suggests two-stage where it applies. · Alertas coherentes con la vista en dos etapas.
- **Two-stage field readings**: in the two-stage view the readings section adds intermediate pressure, booster discharge, high-stage suction and intercooler-coil liquid temperatures, compares per-stage ratios and discharges with theory, and diagnoses intermediate pressure balance, intercooler level / desuperheating and coil approach. · Lecturas de campo para dos etapas.
- **Detailed breakdown**: clicking *How to handle* opens a panel right below the diagram with why it matters, what to do/check/track, the conditions, and technical references (ASHRAE 15/34, IIAR 2/6/9, EN 378 / ISO 5149, IEC 60335-2-40/-89, EPA AIM Act and Section 608, EU F-gas, manufacturer guides). · Desglose detallado con referencias técnicas debajo del diagrama.
- **Optional sections**: *Field readings vs. theory* and *Technical questions log* are shown beside the diagram only when selected. · Secciones opcionales al lado del diagrama.
- Units: °F / PSIG or °C / bar(g).
- Single `index.html` file with no dependencies.

## Run it · Cómo usarlo

Open `index.html` in any browser, or publish it with **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / root).

Abre `index.html` en cualquier navegador, o publícalo con **GitHub Pages** (Settings → Pages → Deploy from branch → `main` / raíz).

> Questions logged on GitHub Pages are stored only in each visitor's browser. Use **Copy all** to share them.
> En GitHub Pages las preguntas se guardan solo en el navegador de cada visitante. Usa **Copiar todo** para compartirlas.

## Client demos · Demos para clientes

Open the page, click **Prepare a client demo**, type the client's website and (optionally) its name and a logo URL. Copy the generated link, e.g.:

`https://arielroblesgonzalez-ctrl.github.io/hvac-refrigeration-simulator/?for=example.com&name=Example%20Corp`

Whoever opens it first sees a landing page with the client's logo and the note *"This is a demo developed by Ariel Robles for Example Corp."* The logo is taken automatically from the website (apple-touch-icon, then favicon services); if it looks wrong, add `&logo=https://…/logo.png`.

Abre la página, pulsa **Preparar demo para cliente**, escribe el sitio web del cliente y copia el enlace generado. El cliente verá una portada con su logo y la aclaración en inglés.

## Disclaimer · Aviso

Theoretical values for training and discussion. They do not replace manufacturer data or a qualified technician's diagnosis.
Valores teóricos para capacitación y discusión. No sustituyen los datos del fabricante ni el diagnóstico de un técnico calificado.
