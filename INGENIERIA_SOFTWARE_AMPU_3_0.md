# Ingeniería del Software de AmPu 3.0: Especificación para Confección por IA

## 1. Propósito del Documento
Este documento está optimizado para que un sistema de IA (agente de ingeniería) pueda confeccionar, documentar y mantener la Ingeniería del Software de **AmPu 3.0**. Se basa en la evolución desde la versión 2.0 (documentada en `Documento.pdf` y `repomix-output.xml`) hasta la versión 3.0 actual en la rama `arena/de2b25e5-ampu-3-0` (commit `9b754a54c3db1b9f989236d0685188bdea27440b`).

## 2. Estructura de Entrada para la IA (Contexto)
La IA debe procesar los siguientes elementos del espacio de trabajo `/home/user/AmPu-3.0`:
- **Frontend**: `frontend/index.html` (esqueleto), `frontend/static/js/app.js` (router/shell), `frontend/static/js/ui.js` (componentes), `frontend/static/js/chart.js` (gráficos SVG), `frontend/static/js/ventanas.js` (lógica ventanas/resize), `frontend/static/js/params.js` (parámetros), `frontend/static/css/app.css` (estilos/accesibilidad).
- **Backend/Motor**: `app.py` (Flask/Waitress/API), `main.py` (punto de entrada), `engine/ampu/` (motor estadístico NumPy/SciPy/Fraction), `requirements.txt` / `requirements-build.txt`.
- **Construcción/Pruebas**: `build_exe.py` (PyInstaller), `tests/` (74 pruebas aprobadas), `dist/ampu_portable_3_0.exe` (144.5 MB).
- **Documentación de Referencia**:
  - Tesis previa: `/tmp/arena-coding-uploads/Documento.pdf` (AmPu 2.0: Java, src/Clases/Funciones.java, nbproject/, Libraries/, documento/, ingenieria/).
  - Estructura previa: `/tmp/arena-coding-uploads/repomix-output.xml`.
  - Auditoría actual: `AUDITORIA_AMPU.md` (Hallazgos E1-E21, S1-S2, U1-U12, M1-M7; Plan de cambios Fases 0-6).
  - Resultados: `PROYECTO_AMPU_RESULTS.md` (Compilación, pruebas, variables de entorno).
  - Skills: `math-engine.md`, `math-ui.md`, `math-ux.md`, `math-ix.md` (Reglas de dominio, UI, UX, IX).

## 3. Especificación de Componentes para Confección (Input para IA)
La IA debe estructurar la ingeniería en las siguientes secciones, extrayendo datos del código y los documentos:

### 3.1 Arquitectura de Capas
- **Capa de Interfaz (Frontend)**:
  - **Shell/Router**: `frontend/index.html`, `frontend/static/js/app.js` (rutas hash, carga diferida, estado motor).
  - **Vistas**: Módulos ES (`frontend/static/js/`) con `montar(host, parametro)` y limpieza.
  - **Componentes**: `ui.js` (lenguaje visual, KPIs, tablas, accesibilidad `es-ES`), `chart.js` (SVG, tooltip, teclado, tabla), `ventanas.js` (correcciones resize/contención `.ventana__cuerpo`), `app.css` (temas, densidad, WCAG).
  - **Parámetros**: `params.js` (definición compartida con motor).
- **Capa de Lógica (Backend/Motor)**:
  - **Entrada**: `app.py` (Flask/Waitress/API/Validación/Exportación), `main.py` (Punto de entrada).
  - **Motor**: `engine/ampu/` (NumPy/SciPy/Fraction, cálculos, validaciones, distribuciones, regresión, simulación, combinatoria, descriptiva).
  - **Dependencias**: `requirements.txt`, `requirements-build.txt`.
  - **Construcción**: `build_exe.py` (PyInstaller -> `dist/ampu_portable_3_0.exe`).
- **Capa de Datos/Pruebas**:
  - **Pruebas**: `tests/` (74 aprobadas, 96 subpruebas: API, entrada, iconos, leyendas, navegación, regresiones, seguridad).
  - **Artefactos**: `dist/ampu_portable_3_0.exe` (144.5 MB), variables de entorno (`AMPU_HOST`, `PORT`, `AMPU_NO_BROWSER=1`).

### 3.2 Evolución y Migración (Referencia AmPu 2.0)
La IA debe contrastar con la versión 2.0 (`Documento.pdf`, `repomix-output.xml`):
- **De Java a Python/JS**: src/Clases/Funciones.java, nbproject/, Libraries/poi-bin-5.2.3/ -> app.py, engine/ampu/, frontend/.
- **De Monolítico a Modular**: index.html/style.css/script.js -> ES modules, router, componentes.
- **De .exe 0 bytes a 144.5 MB**: build_exe.py, PyInstaller, dependencias separadas.
- **De Sin Accesibilidad a WCAG**: app.css (U1), ui.js (U7, U8, U9, U10, U11), chart.js (U2, U3, U4).
- **De Errores Silenciosos a Correcciones (E1-E19)**: math-engine (E1, E18, E12), math-ui/ux/ix (E6, E9, E15, E16, U7).

### 3.3 Decisiones de Diseño y Skills (Input Crítico)
La IA debe aplicar las reglas de las skills:
- **math-engine**: NumPy/SciPy/Fraction (Decisión D1: sin SymPy/mpmath), supuestos declarados, precisión sin redondeo intermedio (E1), verificación independiente (E18, E12), seguridad (sin eval/exec, límites, timeout E21).
- **math-ui/ux/ix**: Entrada única (E6), renderizado KaTeX/MathML/SVG (U2-U4), accesibilidad (U1, U7-U11), interacción (validación 300ms, cancelación, progreso E21), decisiones UX (resultado primero, ambigüedad, distinción exacto/aproximado, acción «Verificar» pendiente).
- **Correcciones Ventanas (AmPu 3.0)**: CSS (`.ventana__cuerpo` contención, height 100%, overflow auto), JS (`aplicarCaja` resize), PR #13 fusionado.

### 3.4 Auditoría y Plan de Cambios (Input de Tareas)
La IA debe confeccionar la ingeniería siguiendo el plan priorizado (AUDITORIA_AMPU.md):
- **Fase 0 (Red de seguridad)**: Pruebas de regresión (E1-E19), unitarias, desversionado (vendor/, build_temp/, .pyc -> 182 archivos).
- **Fase 1 (Resultados)**: E1-E19 corregidos (notación científica, curvas nulas, alternativas, H1, integrales, analizador único, fracciones, cotas, binomial exacta, ajuste determinista, regresión diagnóstico, simulación, parámetros, errores tipados, CDF/ECDF, P(a≤X≤b), sesgo/curtosis).
- **Fase 2 (Entrada)**: E6, E9, E15, E16, U7 (analizador único, fracciones, parámetros, errores, campos).
- **Fase 3 (Robustez)**: E10, E21, S1, S2, math-engine §3 (cotas, timeout, seguridad, tolerancias).
- **Fase 4 (Transparencia)**: math-ux §4, math-engine §2-3, math-ux §2, math-engine §4 (método/supuestos, acción «Verificar»).
- **Fase 5 (Gráficas/Interacción)**: U1-U11 (contraste, estilos, zoom/pan, tabla, errores, atajos, tipografía, semilla).
- **Fase 6 (Arquitectura/Mantenimiento)**: M3 (división app.py), M5 (código muerto), M6 (versión/dependencias), M7 (formato skills).

## 4. Herramientas Gratuitas Sugeridas para la Confección por IA
Para que una IA confeccione, documente o audite esta ingeniería, se recomiendan las siguientes herramientas gratuitas (abiertas o con planes gratuitos):

1. **Análisis de Código y Estructura**:
   - **Repomix** (ya utilizado para `repomix-output.xml`): Para generar resúmenes de repositorios.
   - **GitHub Copilot / Cursor (Plan Gratuito/Trial)**: Para análisis de código en tiempo real (frontend/backend).
   - **VS Code con Extensiones Gratuitas**: `Python`, `JavaScript/TypeScript`, `Markdown`, `GitLens` (para rastrear cambios en la rama `arena/de2b25e5-ampu-3-0`).

2. **Modelado y Documentación**:
   - **Mermaid.js** (Integrado en Markdown/GitHub/Arena): Para diagramas de arquitectura (capas, flujos, componentes) sin costo.
   - **PlantUML (Online/Gratis)**: Para diagramas de secuencia (API/Motor) y clases (engine/ampu/).
   - **Draw.io (Gratis)**: Para diagramas de arquitectura visual (Frontend/Backend/Datos).

3. **Auditoría y Pruebas**:
   - **pytest / unittest (Gratis/Python)**: Para ejecutar y documentar las 74 pruebas (`tests/`).
   - **Bandit / Safety (Gratis)**: Para auditoría de seguridad (S1, S2).
   - **WCAG Contrast Checker (Gratis/Online)**: Para verificar U1 (contraste ≥ 4,5:1).

4. **Generación de Documentación**:
   - **Pandoc (Gratis)**: Para convertir Markdown a PDF/HTML (Documento de Tesis).
   - **MkDocs / Sphinx (Gratis)**: Para estructurar la Ingeniería del Software como sitio estático.
   - **Arena.ai Agent Mode**: Para la confección directa a partir de este documento y el espacio de trabajo.

5. **Colaboración y Control de Versiones**:
   - **Git / GitHub (Gratis)**: Rama `arena/de2b25e5-ampu-3-0`, commit `9b754a54c3db1b9f989236d0685188bdea27440b`.
   - **GitHub Issues / Projects (Gratis)**: Para gestionar las Fases 0-6 del plan de cambios (AUDITORIA_AMPU.md).

## 5. Instrucciones para la IA (Confección)
Al recibir este documento, la IA debe:
1. **Analizar el código actual** en `/home/user/AmPu-3.0` y compararlo con `repomix-output.xml` y `Documento.pdf`.
2. **Extraer los datos de la auditoría** (AUDITORIA_AMPU.md) y los resultados (PROYECTO_AMPU_RESULTS.md).
3. **Confeccionar la documentación técnica** siguiendo las skills (math-engine, math-ui, math-ux, math-ix) y las decisiones (D1-D4).
4. **Generar diagramas** (Mermaid/PlantUML) de la arquitectura (Capas 2.1-2.3) y el flujo de correcciones (E1-E19, S1-S2, U1-U12, M1-M7).
5. **Actualizar el documento** `INGENIERIA_SOFTWARE_AMPU_3_0.md` con los hallazgos de la Fase 0-6 del plan de cambios.
6. **Sugerir herramientas gratuitas** (como las listadas arriba) para la ejecución continua.

## 6. Estado Actual (Rama `arena/de2b25e5-ampu-3-0`)
- **Commit base**: `9b754a54c3db1b9f989236d0685188bdea27440b` de `main`.
- **Estado**: Activo, con correcciones de ventanas (PR #13 fusionado) y auditoría completada.
- **Artefacto**: `dist/ampu_portable_3_0.exe` (144.5 MB), 74 pruebas aprobadas.

---
*Documento optimizado para IA en la rama `arena/de2b25e5-ampu-3-0` (commit `9b754a54c3db1b9f989236d0685188bdea27440b`).*
