# Documento de Tesis: AmPu 3.0 — El viaje del Asistente Matemático de Estadística y Probabilidad

**Autor**: Equipo de Desarrollo AmPu  
**Versión**: 3.0  
**Fecha**: 28 de noviembre de 2026  
**Rama**: `arena/de2b25e5-ampu-3-0` (basada en commit `9b754a54c3db1b9f989236d0685188bdea27440b` de `main`)  
**Repositorio**: `rmdvcd/AmPu-3.0`  

---

## Resumen Ejecutivo: De la teoría a la herramienta viva
Esta tesis narra la evolución, arquitectura, auditoría y resultados de **AmPu 3.0**, un asistente matemático especializado en estadística y probabilidad. Partiendo de la tesis previa (`Documento.pdf`) y la estructura del repositorio anterior (`repomix-output.xml`), AmPu 3.0 ha dejado atrás el prototipo monolítico de Java (AmPu 2.0) para convertirse en una arquitectura web modular en Python/JavaScript. Hoy, contamos con un motor estadístico robusto, accesibilidad WCAG, correcciones críticas de cálculos y una interfaz rediseñada.

El proyecto ha superado una auditoría integral (AUDITORIA_AMPU.md) y ha logrado la compilación de un ejecutable independiente de Windows (`ampu_portable_3_0.exe`, 144.5 MB) con 74 pruebas automatizadas aprobadas (PROYECTO_AMPU_RESULTS.md).

---

## 1. Antecedentes: El legado de AmPu 2.0 (Referencia)
La versión previa, documentada en la tesis `Documento.pdf` y la estructura `repomix-output.xml`, era un sistema basado en Java (src/Clases/Funciones.java, nbproject/, Libraries/poi-bin-5.2.3/). Su interfaz era un documento monolítico (`index.html`, `style.css`, `script.js`) sin rutas profundas, sin estado, sin accesibilidad y con gráficos PNG que carecían de interacción. El motor incluía funciones básicas (`fac`, `comb`, `binomialVp`, etc.) en Java, pero el `.exe` resultante era de 0 bytes, y el proyecto sufría de funciones muertas, dependencias no usadas y errores de cálculo silenciosos. Los documentos `documento/Documento.pdf` (Tesis 2.0) e `ingenieria/IS AmPu 2.0.eap` (Ingeniería 2.0) reflejaban esta etapa inicial.

---

## 2. Arquitectura de AmPu 3.0: Estructura y propósito
AmPu 3.0 se organiza en tres capas que trabajan en armonía para garantizar la modularidad, la accesibilidad y la verificabilidad.

### 2.1 La Interfaz: El contacto con el usuario (Frontend)
- **El esqueleto y el cerebro**: `frontend/index.html` es el esqueleto semántico, mientras que `frontend/static/js/app.js` gestiona las rutas, la carga diferida, la barra lateral, los temas, la densidad y el estado del motor.
- **Las vistas**: Módulos ES (`frontend/static/js/`) que se montan y limpian dinámicamente.
- **Los componentes**:
  - `frontend/static/js/ui.js`: El lenguaje visual (paneles, KPIs, tablas, alertas, veredictos, pestañas, chips, campos con ayuda/error, estados vacíos, modales, toasts, carga, formato numérico `es-ES`).
  - `frontend/static/js/chart.js`: Gráficos SVG propios con tooltip, leyenda, navegación por teclado y tabla de datos.
  - `frontend/static/js/ventanas.js`: La lógica que permite que las ventanas se adapten (correcciones de redimensionamiento, eventos `resize` en `aplicarCaja`).
  - `frontend/static/css/app.css`: Los estilos que dan vida (correcciones de ventanas, temas, densidad, accesibilidad, contención en `.ventana__cuerpo`).
- **Parámetros**: `frontend/static/js/params.js` asegura que la interfaz y el motor compartan la misma definición.

### 2.2 La Lógica: El motor interno (Backend / Motor)
- **El punto de entrada**: `app.py` (Flask con rutas API, validación, lógica estadística, exportación) y `main.py` (Flask + Waitress).
- **El corazón estadístico**: `engine/ampu/` (cálculos, validaciones, distribuciones, regresión, simulación, combinatoria, descriptiva).
- **Las herramientas**: `requirements.txt` (Python) y `requirements-build.txt` (Build).
- **La construcción**: `build_exe.py` (PyInstaller) genera el ejecutable `dist/ampu_portable_3_0.exe`.

### 2.3 Los Datos y la Verificación (Capa de Pruebas)
- **Pruebas**: `tests/` (74 aprobadas, 96 subpruebas que cubren APIs, entrada, iconos, leyendas, navegación, regresiones y seguridad).
- **Artefacto final**: `dist/ampu_portable_3_0.exe` (144.5 MB, independiente para Windows).

---

## 3. Ingeniería del Software: Metodología y decisiones clave
La ingeniería de AmPu 3.0 se apoya en las skills `math-engine`, `math-ui`, `math-ux` y `math-ix`, adaptadas a un laboratorio de estadística con formularios (Decisión D1: sin expresiones libres).

### 3.1 El Motor Estadístico (math-engine)
- **Motores**: NumPy/SciPy (numérico) y `fractions.Fraction` (exacto). Sin SymPy/mpmath (Decisión D1).
- **Supuestos**: Declarados en cada prueba (Welch, χ², método de cuartiles, IC).
- **Precisión**: Sin redondeo en pasos intermedios (E1 resuelto: p pequeños en notación científica).
- **Verificación**: Independiente (E18: `cdf(b) − cdf(a)` corregido; E12: ajuste determinista).
- **Seguridad**: Sin `eval`/`exec`, límites de tamaño, timeout (E21 parcial).

### 3.2 La Interfaz y la Experiencia (math-ui, math-ux, math-ix)
- **Entrada**: Analizador único de series/matrices (E6 resuelto: coma decimal, vista previa).
- **Renderizado**: KaTeX local con MathML, SVG propios (U2, U3, U4 resueltos/parciales).
- **Accesibilidad**: Contraste (U1 resuelto), `aria-live`, `aria-describedby`, teclado (U8 resuelto/parcial).
- **Interacción**: Validación en vivo (~300 ms), cancelación (AbortController), progreso (E21 parcial).
- **Decisiones UX**: Resultado primero, ambigüedad interpretada, errores con posición, distinción exacto/aproximado, motor/supuestos declarados, acción «Verificar» (pendiente), límites del motor (E21).

### 3.3 Correcciones de Ventanas (AmPu 3.0)
- **CSS**: `.ventana__cuerpo .grafico-envoltura, .grafico, .tabla-scroll, .panel__cuerpo, .vista, .rejilla { height: 100%; min-height: 0; overflow: auto; }`.
- **JS**: `aplicarCaja` dispara `resize` (nodo y ventana).
- **PR #13**: Fusionado en `main`.

---

## 4. Auditoría y Plan de Cambios: El camino recorrido
La auditoría (AUDITORIA_AMPU.md) identificó hallazgos (E1-E21, S1-S2, U1-U12, M1-M7) y trazó un plan priorizado:
- **Fase 0**: Red de seguridad (pruebas de regresión, unitarias, desversionado de `vendor/`, `build_temp/`, `.pyc`).
- **Fase 1**: Corregir resultados erróneos (E1-E19).
- **Fase 2**: Entrada sin ambigüedad (E6, E9, E15, E16, U7).
- **Fase 3**: Robustez del motor (E10, E21, S1, S2, math-engine §3).
- **Fase 4**: Transparencia y verificación (math-ux §4, math-engine §2-3, math-ux §2, math-engine §4).
- **Fase 5**: Gráficas e interacción (U1, U2, U3, U4, U5, U6, U8, U9, U10, U11).
- **Fase 6**: Arquitectura y mantenimiento (M3, M5, M6, M7).

---

## 5. Resultados de la Investigación y el Desarrollo
### 5.1 Correcciones de Cálculo (E1-E19)
- **E1**: El redondeo a 12 decimales ha desaparecido; los p pequeños se muestran en notación científica (`4,83 × 10⁻³²`).
- **E2**: La curva nula ahora se ajusta a cada prueba (χ², ANOVA, Kruskal, Pearson, Spearman).
- **E3**: La alternativa se aplica donde corresponde; el selector se oculta en χ², ANOVA, Kruskal.
- **E4**: H₁ se genera según la alternativa; el IC es unilateral cuando el contraste lo exige.
- **E5**: La integral Monte Carlo muestra referencia, error y nota según el intervalo.
- **E6**: Un analizador único de series/matrices; coma decimal; vista previa.
- **E7, E8**: Bigotes en el dato extremo; sin moda si todos los valores son distintos.
- **E9**: Fracciones exactas (`Fraction`); tolerancia única (10⁻⁹); botón «Normalizar».
- **E10**: Cotas en combinatoria; notación científica para resultados grandes.
- **E11**: Cambio automático a binomial exacta, Fisher, Mann‑Whitney, Wilcoxon exactas.
- **E12**: Ajuste determinista (estimadores cerrados o MLE); sin dependencia de semilla.
- **E13**: Regresión con diagnóstico (F global, VIF, número de condición, Shapiro–Wilk, Breusch–Pagan, Durbin–Watson, Cook, intervalos, aviso de extrapolación).
- **E14**: Simulación con banda de convergencia y texto dinámico.
- **E15**: Parámetros desconocidos rechazados con error nombrado.
- **E16**: Errores tipados en español; posición y sugerencia; rechazo de magnitudes > 10¹⁵⁰.
- **E17**: CDF y ECDF en escalón; histogramas alineados; rejilla por cuantiles (pendiente).
- **E18**: P(a ≤ X ≤ b) calculado como `cdf(b) − cdf(a)` (corrección de cancelación).
- **E19**: Sesgo y curtosis `null` con n insuficiente; nivel de IC declarado.

### 5.2 Seguridad e Interfaz (S1-S2, U1-U12)
- **S1**: Flask 3.1.3, Werkzeug 3.1.9, Markdown 3.11.3.
- **S2**: CSP, `nosniff`, `X-Frame-Options`, validación de `Host`/`Origin` (parcial).
- **U1**: Contraste ≥ 4,5:1 (tema claro/oscuro).
- **U2, U3, U4**: Estilos de línea, zoom/pan con botones/teclado, tabla alternativa.
- **U6**: Error del servidor marcado como desactualizado.
- **U7**: Errores de validación junto al campo.
- **U8**: Atajos `F1`, `Esc`, `Alt+G`, pestañas ARIA.
- **U9, U10, U11**: Contenedores `aria-live`, pestañas con `role="tab"`, tipografía mínima.
- **U12**: Semilla 0 respetada.

### 5.3 Arquitectura y Mantenimiento (M1-M7)
- **M1**: Desversionado de `vendor/`, `build_temp/`, `.pyc` (28 252 → 182 archivos).
- **M2**: Dependencias separadas (ejecución vs build).
- **M3**: `app.py` dividido en módulos (pendiente).
- **M4**: 74 pruebas automatizadas (11 → 74).
- **M5**: Código muerto eliminado (`calculadora.py`, `expresiones.py`).
- **M6**: Versión 3.2; dependencias separadas; ejecutable `ampu_portable_3_0`.
- **M7**: Formato de `math-ux.md` y `math-ix.md` reparado.

---

## 6. Resultados de la Compilación y las Pruebas
- **Ejecutable**: `dist/ampu_portable_3_0.exe` (144.5 MB, Windows standalone).
- **Servidor**: Flask + Waitress en `http://127.0.0.1:5000`.
- **Pruebas**: 74 aprobadas, 96 subpruebas.
- **Variables de entorno**: `AMPU_HOST`, `PORT`, `AMPU_NO_BROWSER=1`.

---

## 7. Conclusión y Futuro: Hacia la excelencia
AmPu 3.0 es hoy un sistema robusto, accesible y verificable. Hemos superado la auditoría de la versión 3.1 y implementado correcciones críticas (ventanas, cálculos, seguridad, interfaz). La ingeniería del software se basa en la modularidad, la validación centralizada, la accesibilidad WCAG y la reproducibilidad, siempre con el usuario en el centro.

El futuro del proyecto incluye completar las fases 3-6 del plan de cambios (robustez, transparencia, gráficas, arquitectura) e integrar la acción «Verificar» (math-ux §2, math-engine §4).

---
*Documento de Tesis generado en la rama `arena/de2b25e5-ampu-3-0` (commit `9b754a54c3db1b9f989236d0685188bdea27440b`).*
