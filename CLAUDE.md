# Dashboard — Perfil de Vencimientos de Deuda (IRSA & Cresud)

## Descripción del proyecto
Dashboard web estático (single HTML file) que visualiza el perfil de vencimientos de deuda de **IRSA** y **Cresud**, e inversiones en SGR (Sociedades de Garantía Recíproca). Período de referencia: IIQ FY2026.

## Estructura del proyecto

Los CSVs de datos están organizados en carpetas que reflejan las pestañas (tabs) del dashboard. `index.html` fetchea cada CSV con su ruta relativa a la carpeta (e.g. `_csvFetch('IRSA/irsa_deuda.csv')`). Las referencias a estos archivos en el resto de este documento usan solo el nombre del archivo por brevedad — la carpeta real está indicada en el árbol de abajo.

```
index.html                              # Toda la aplicación: HTML + CSS + JS en un único archivo
login.html                              # Página de login standalone — servida sin auth por functions/_middleware.js; ver sección "Autenticación"
_headers                              # Cache-Control de Cloudflare Pages (CSV, index.html, login.html)
CLAUDE.md                               # Este archivo
functions/_middleware.js                  # Cloudflare Pages Functions middleware — gate real de acceso (cookie de sesión) a todo excepto /login, /api/login, /api/logout
openapi.json                            # Spec OpenAPI de la API Custody Issuers de BYMA (fuente de verdad del contrato de /holdings, usado por api/padron.js)

functions/api/
  padron.js                             # Cloudflare Pages Function — proxy a la API de Custodia BYMA (holdings/tenedores). Ver sección "Padrón" abajo
  login.js                              # Cloudflare Pages Function — valida usuario/contraseña, emite cookie de sesión firmada. Ver sección "Autenticación"
  logout.js                             # Cloudflare Pages Function — limpia la cookie de sesión

IRSA/
  irsa_deuda.csv                        # Vencimientos de capital de IRSA (fuente principal de KPIs IRSA)
  irsa_deuda_total.csv                  # Schedule completo IRSA: capital + intereses por período
  irsa_call_data.csv                    # Call option simple por ON IRSA: ON,CallDate,Price
  irsa_call_schedule.csv                # Call option escalonado por ON IRSA (ON XIV, XXIV): ON,From,Price — una fila por tramo
  irsa_calls_ejecutados.csv             # Histórico de ONs IRSA canceladas por ejercicio de call — ver sección "ONs Calleadas"

Cresud/
  cresud_deuda.csv                      # Vencimientos de capital de Cresud (fuente principal de KPIs Cresud)
  cresud_call_data.csv                  # Call option simple por ON Cresud: ON,CallDate,Price
  cresud_call_schedule.csv              # Call option escalonado por ON Cresud: ON,From,Price — vacío actualmente, ningún ON de Cresud tiene call escalonado
  cresud_completo.csv                   # Schedule completo Cresud: capital + intereses por período
  cresud_calls_ejecutados.csv           # Histórico de ONs Cresud canceladas por ejercicio de call — ver sección "ONs Calleadas"

SGR/
  garantia_sgr.csv                      # Stock de garantías históricas por SGR (Garantías, FDR, Apalancamiento)
  mora_antiguedad.csv                   # Distribución de mora por antigüedad por SGR
  garantias_sector_sgr.csv              # Exposición por sector por SGR
  mora_sobre_garantias.csv              # Mora/Garantías mensual por SGR (jun-25 → feb-26): POTENCIAR, GARANTIZAR, INTEGRA, BIND, Promedio
  mora_mercado.csv                      # Mora mensual del mercado SGR (feb-25 → feb-26)
  plazo_mora_mercado.csv                # Mora por plazo de garantía del mercado
  Total_sgr.csv                         # Ranking de 42 SGRs con mora (mensual, se appendea)
  fondo_de_riesgo.csv                   # Ranking SGRs por Fondo de Riesgo (Valor de Mercado) — snapshot único, se sobreescribe completo cada actualización
  foto_sgr.csv                          # Histórico mensual de posición IRSA en cada SGR (Periodo, SGR, Aporte, Posicion, Weight, P&L, Mora, TIR) — se agrega una fila por SGR por mes; el frontend toma el período más reciente
  cartera_monedas.csv                   # Composición por moneda (USD/ARS) por SGR — usado en chart "Composición por Moneda" de SGR > Mercado
  composicion_carteras.csv              # Composición por tipo de activo por SGR (guardado, no usado aún)

Deals/
  emisiones_obligaciones_negociables.csv # Registro semanal de emisiones de ONs del mercado argentino — el script del compañero (StoneX/actualizar_deals.py) escribe acá directo
  emisiones_on_bajo_impacto.csv         # Mismo formato que el anterior, para emisiones de bajo impacto (montos chicos) — también escrito por StoneX/actualizar_deals.py
  curvas_on.csv                         # Tabla de ONs hard-dollar del tablero BYMA Educa — generado por scraper_curvas.py; se sobreescribe con la rueda más reciente
  curvas_propias_historico.csv          # Histórico diario (se appendea) de Precio_Clean/YTM solo para ONs propias (IRSA: IRC*, Cresud: CS<dígito>*) — fuente de la tab "Propias" dentro de Curvas ONs
  curvas_last_id.txt                    # Legado PPI (ya no se usa; conservado para historial)
  curvas_moneda_lookup.csv              # Lookup persistente Ticker → Moneda usado por enrich_curvas_moneda.py
  scraper_curvas.py                     # Scraper diario: lee el payload JSON embebido en tablero.bymaeduca.com.ar, guarda curvas_on.csv y appendea curvas_propias_historico.csv
  scraper_curvas.log                    # Log de ejecuciones del scraper
  run_scraper_curvas.bat                # Wrapper para la tarea programada de Windows
  enrich_curvas_moneda.py               # Script one-time de enriquecimiento (ya corrido; conservado para referencia)

StoneX/                                 # Scripts del compañero que carga emisiones semanalmente — no tocar rutas (ver StoneX/CLAUDE.md)

Padron/
  mapeo_clasificacion.csv               # Lookup Nombre_Cuenta → Clasificación propia (Alyc, Banco, Caja, Corporativo, SGR, etc.) usado para enriquecer la tabla de Padrón con una columna de sector propio
  descargar_padron_semanal.ps1          # Script de Task Scheduler: descarga el padrón (IRSA + Cresud) vía /api/padron y lo guarda en una carpeta de red — ver sección "Automatización de descarga del padrón" abajo
```

## Arquitectura del archivo `index.html`
El archivo está organizado en tres bloques principales dentro de un único `.html`:

1. **`<style>`** — CSS completo embebido (Inter font, grid layouts, tablas, charts, timeline, responsive)
2. **`<body>`** — HTML con las secciones `#page-irsa`, `#page-cresud`, `#page-sgr`, `#page-deals`, `#page-mercado` y `#page-padron`, más la navegación
3. **`<script>`** — Lógica JS: tab switching, Chart.js charts, renderizado de timelines

### Dependencias externas (CDN)
- **Chart.js 4.4.3** — `https://cdn.jsdelivr.net/npm/chart.js@4.4.3/dist/chart.umd.min.js`
- **Google Fonts** — Inter (400, 500, 600, 700)

## Secciones del dashboard

### IRSA (color: `#1D4B6E` azul marino)
- KPI box con deuda total
- Tabla de emisiones (ON — Obligaciones Negociables)
- Info tables: condiciones de cada bono
- Maturity wall chart (Chart.js bar chart) con toggle Año Fiscal / Año Calendario
- **KPI boxes** (entre el chart y la timeline) — calculados dinámicamente desde `irsa_deuda.csv`:
  - Tasa Promedio Ponderada (USD): calculado al día de hoy sobre deuda USD vigente.
  - Vida Promedio Ponderada (USD): ídem.
  - Se recalculan al agregar/eliminar descubiertos (`_rebuildIrsa`).
  - IDs HTML: `#irsa-kpi-tasa`, `#irsa-kpi-vida`, `#irsa-kpi-note`.
- Tabla detalle de vencimientos por instrumento
- Pie chart de composición por moneda — N buckets dinámicos agrupados por `_tipoLabel(MONEDA)`, calculados desde `irsa_deuda.csv`; se recalcula con descubiertos; leyenda regenerada dinámicamente
- Timeline de cashflows con toggle **Solo Capital / + Intereses** (`setIrsaTlView`)
  - `#irsa-tl-cap`: timeline solo capital — generado dinámicamente desde `irsa_deuda.csv`
  - `#irsa-tl-full`: timeline capital + intereses — generado dinámicamente desde `irsa_deuda_total.csv`

### Cresud (color: `#1A3D2A` verde oscuro)
- Maturity wall chart con toggle Año Fiscal / Año Calendario (`setCresudMatView`)
- **KPI boxes** (entre el chart y la timeline) — calculados dinámicamente desde `cresud_deuda.csv`:
  - Tasa Promedio Ponderada (USD): calculado al día de hoy sobre deuda USD vigente. Excluye XXXVIII (vencida 03/03/2026).
  - Vida Promedio Ponderada (USD): ídem.
  - Se recalculan al agregar/eliminar descubiertos (`_rebuildCresud`).
  - IDs HTML: `#cresud-kpi-tasa`, `#cresud-kpi-vida`, `#cresud-kpi-note`.
- Timeline de cashflows con toggle **Solo Capital / + Intereses** (`setCresudTlView`)
  - `#cresud-tl-cap`: timeline solo capital — generado dinámicamente desde `cresud_deuda.csv`
  - `#cresud-tl-full`: timeline capital + intereses — generado dinámicamente desde `cresud_completo.csv` (ONs) + `cresud_deuda.csv` (banking)
- Callout boxes con notas destacadas (borde dashed naranja `#E8960C`)
- Pie chart de composición por moneda

## Datos fuente (CSV)

### `irsa_deuda.csv`
Vencimientos de capital de IRSA. Columnas: `AÑO, FY, MONEDA, Periodo, Compañía, Sociedad, Concepto, Concepto 2, Fecha Inicio, Fecha Fin, Tasa, Moneda, Monto Webcast, Monto USD, Outstanding`.
- Fuente del **maturity wall IRSA** y de la **timeline capital-only** (`#irsa-tl-cap`)
- ONs cubiertas: XIV, XVIII, XX, XXII, XXIII, XXIV
- `MONEDA`: tipo explícito de liquidación del instrumento — valores: `"Cable"` (HD puro), `"MEP"` (HD MEP), `"MEP S/MULC"` (HD sin MULC), `"CABLE S/MULC"`, `"DL"` (dólar linked), `"ARS"`. Reemplaza la columna `Detalle` y la lógica anterior de `TC < 0.99`
- `Monto Webcast`: monto nominal en moneda original (antes llamado `Monto MO`)
- `Monto USD`: equivalente USD. Para instrumentos S/MULC el frontend **ignora este campo** y recalcula dinámicamente con `Monto Webcast × brecha_sesión` via `_rowUsdAmt(r)`. Para instrumentos con acceso MULC, `Monto USD = Monto Webcast`
- `Outstanding`: capital remanente del instrumento en moneda original (usado para calcular la columna Outstanding en la tabla de detalle)
- `Tasa`: formato punto decimal ("8.75%") — igual que Cresud; reemplaza el formato anterior con coma ("8,75%")
- Columna clave para nombre del ON en la timeline: `Concepto` (e.g. "XIV", "XXIV")

### `irsa_deuda_total.csv`
Schedule completo de IRSA con todos los flujos. Columnas: `AÑO, FY, Detalle, Compañía, Sociedad, ON, Concepto, Fecha Inicio, Fecha Fin, Tasa, Moneda, Monto Emitido, Outstanding, Intereses, Amortización, Capital`.
- Fuente de la **timeline capital + intereses** (`#irsa-tl-full`)
- `Concepto` puede ser: `Intereses` (pago solo de cupón) o `Intereses + Capital` (cuota con amortización)
- Para `Intereses`: el monto se toma de la columna `Intereses` (formato "19.218.167,92" con puntos como miles y coma decimal)
- Para `Intereses + Capital`: el monto mostrado es el de la columna `Capital`
- Columna clave para nombre del ON: `ON` (e.g. "XIV", "XXIV") — distinto de `irsa_deuda.csv` donde es `Concepto`
- `Moneda` distingue el tipo de liquidación: `USD Int` (Hard Dollar), `USD MEP - ARGENTINA S/MULC` (HD sin MULC), `USD MEP - ARGENTINA` (HD)
- Período cubierto: 2025–2035 (ON XXIV con última cuota mar-2035)
- ONs: XIV (8,75% USD), XVIII (7,00% USD MEP), XX (6,00% USD MEP), XXII (5,75% USD MEP), XXIII (7,25% USD MEP), XXIV (8,00% USD Int)

### `cresud_deuda.csv`
Vencimientos de capital de Cresud. Columnas: `AÑO, FY, MONEDA, Periodo, Compañía, Sociedad, Concepto, Concepto 2, Fecha Inicio, Fecha Fin, Tasa, Moneda, Monto Webcast, Monto USD`.
- Usado para calcular KPIs de tasa y vida promedio ponderada
- Incluye ONs y Prefinanciaciones bancarias (BBVA, Ciudad)

### `cresud_completo.csv`
Schedule completo de Cresud con todos los flujos. Columnas: `AÑO, FY, Compañía, Sociedad, Clase, Concepto 2, Fecha Inicio, Fecha Fin, Tasa, Moneda, Monto Emitido, Outstanding, Intereses, Amortización, Capital`.
- `Concepto 2` puede ser: `Capital`, `Intereses`, `Intereses + Capital`
- Usado para construir la timeline `#cresud-tl-full`
- Período cubierto: hasta abril 2030 (ON LIII)
- ONs incluidas: XL, XLII, XLIV, XLV, XLVI, XLVII, XLVIII, XLIX, L, LI, LII (4,75% MEP, vto abr-28), LIII (6,25% MEP, vto abr-30)

### `emisiones_obligaciones_negociables.csv`
Registro de emisiones de ONs del mercado argentino. Columnas: `FECHA,EMISOR,MONEDA,TASA,TASA/MARGEN,PLAZO (en meses),VN,CALIFICACIÓN`.
- `FECHA`: formato `29-abr-26` (día-mesES-año2d)
- `VN`: formato argentino con puntos de miles y coma decimal (`"157.000,00"`)
- `TASA/MARGEN`: porcentaje con coma decimal (`"9,45%"`)
- `MONEDA`: valores brutos del CSV son heterogéneos; se normalizan en el frontend via `_dealsNormMoneda`:
  - `"USD"` → `"USD Mep"` (reclasificación por convención de mercado)
  - `"USD - Int"` → `"USD Int"`
  - `"USD - CCL"` → `"USD Cable"`
  - `"USD - Linked"` → `"USD Linked"`
  - Filas con `MONEDA = "resultado pendiente"` se descartan al parsear
- Para agregar datos nuevos: appendear filas al final del CSV y hacer commit; el JS no requiere cambios

## Convenciones de código

### CSS
- **`.mat-table thead th:nth-child(n)`**: anchos explícitos por columna (1=13%, 2=12%, 3=7%, 4=13%, 5=14%, 6=14%, 7=16%, 8=8%) para evitar que el layout de 8 columnas colapse en widths inconsistentes
- **Call popover `max-width`**: `min(320px, calc(100vw - 20px))` — evita desborde en pantallas estrechas
- Variables de color inline (`style="color:#1D4B6E"`) para colores de marca específicos por empresa
- Clases utilitarias: `.grid-2`, `.grid-40-60`, `.grid-35-65` para layouts de dos columnas
- Colores de texto base: `#0F172A` (títulos), `#334155` (body), `#64748B` (muted), `#94A3B8` (placeholder)
- Fondo general: `#ffffff` (blanco)
- **KPI boxes** (`.kpi-box`): `border-radius: 6px`, `box-shadow: 0 1px 4px rgba(0,0,0,0.07)`, `padding: 14px 20px`
  - IRSA: fondo `#EBF2F8`, borde `1px solid #C5D8EA`, acento izquierdo `4px solid #1D4B6E`
  - Cresud: fondo `#EBF4EE`, borde `1px solid #C0D9C8`, acento izquierdo `4px solid #1A3D2A`

### Nav — estructura y comportamiento

El nav es de dos filas:
- **`.nav-top`**: fila principal con `Debt Profile ▾` (padre colapsable), `Deals`, `Mercado`, `SGR`, `Padrón`, `Salir` (en ≤600px la fila hace scroll horizontal si no entra)
- **`.nav-sub`**: sub-fila que muestra `IRSA` y `Cresud`; colapsa/expande con `max-height` CSS transition

**Clases CSS de nav**:
- `.nav-parent` — ítem padre (Debt Profile); tiene `.active` (color `#1D4B6E`) cuando IRSA/Cresud está activo, y `.open` cuando la sub-fila es visible
- `.nav-chevron` — `▾` que rota −90° (cerrado) / 0° (abierto) via `transform`
- `.nav-sub.open` — `max-height: 48px` para mostrar la sub-fila
- `.nav-sep` — separador visual (ya no usado en la nav principal, clase CSS sigue definida)

**Funciones**:
- `switchTab(co)` — alterna `.page.active` y `.nav-tab.active`; si `co` es `irsa` o `cresud` agrega `.active` y `.open` al padre y `.open` al sub; si es `deals` o `sgr` quita `.active` del padre
- `toggleDebtProfile()` — alterna `.open` en `#nav-dp-parent` y `#nav-sub-dp` sin cambiar la página activa

### JS
- Tab switching: `switchTab(co)` — ver sección Nav arriba
- **Maturity wall charts**: cargados dinámicamente desde CSV via `fetch()` al iniciar la página
  - `initIrsaMatChart()` — lee `irsa_deuda.csv`, construye datos, renderiza el chart IRSA, y llama `_updateIrsaKpis` + `_updateIrsaPie` + `_updateIrsaTable`
  - `initCresudMatChart()` — lee `cresud_deuda.csv`, construye datos y renderiza el chart Cresud (no llama KPI/pie porque `_cresudOnMoneda` aún no está listo)
  - Helpers compartidos: `_parseCsvLine()`, `_parseIrsaCsv()`, `_parseDMY()`, `_fyLabel()`
  - `_buildIrsaMatData(rows)` — filtra USD y no vencidos, agrupa por FY y AÑO, separa Bancaria vs ONs vs ON XXIV; retorna `{ labels, banking, otras, xxiv, totals, detail }`
  - `_buildCresudMatData(rows)` — ídem, separa Bancaria vs ONs; nombra bancaria como `Prefi (Concepto)`
- `setIrsaMatView(mode, btn)` — toggle Año Fiscal / Año Calendario en maturity wall IRSA; delega en `_applyIrsaMatData(d)`
- `setCresudMatView(mode, btn)` — ídem para Cresud; delega en `_applyCresudMatData(d)`
- **Timelines IRSA y Cresud**: generadas dinámicamente desde CSV via `fetch()` al iniciar la página
  - `initIrsaTimeline()` — carga `irsa_deuda.csv` y `irsa_deuda_total.csv` en paralelo
  - `_renderIrsaCapTimeline(rows)` — filtra USD + no vencidos; si `Concepto 2 === 'Bancaria'` → badge "Desc." (color HD `#1D4B6E`); si no → badge via `_tipoLabel(r['MONEDA'])`
  - `_renderIrsaFullTimeline(rows)` — agrupa intereses con misma `Fecha Fin`; badge via `_tipoLabel(r['Moneda'])`
  - `initCresudTimeline()` — carga `cresud_deuda.csv` y `cresud_completo.csv` en paralelo; construye lookup `Clase → Moneda` para badge del timeline capital; al terminar llama `_updateCresudKpis` + `_updateCresudPie` (único punto donde `_cresudOnMoneda` está garantizado)
  - `_renderCresudCapTimeline(capRows, onMoneda)` — fuente: `cresud_deuda.csv`; badge: "Prefi" si `Concepto 2='Bancaria'`, "DL" si `MONEDA='DL'`, "HD s/MULC" si el ON tiene `S/MULC` en el lookup, "HD" el resto
  - `_renderCresudFullTimeline(capRows, fullRows)` — ONs desde `cresud_completo.csv` + banking desde `cresud_deuda.csv`; badge según `Moneda` del CSV completo; `Concepto 2` puede ser `Capital`, `Intereses`, `Intereses + Capital`
  - Helpers compartidos: `MESES` (meses ES abreviados), `_fmtM(n)` (formato "19,2M"), `_parseNum(s)` (parsea "19.218.167,92" europeo), `_tlEvHtml(..., badgeTextColor?)` (HTML de un evento; param 11 opcional para texto oscuro en badge DL verde)
- **`_tipoLabel(tipo)`** — normaliza el valor de la columna `MONEDA` / `Moneda` a una etiqueta corta de display. Usado en badges de timeline y leyendas de pie charts:
  - `'USD Int'` / `'USD Cable NY'` → `'Cable'`
  - `'USD Cable NY - S/MULC'` → `'Cable s/MULC'`
  - `'USD MEP - ARGENTINA'` → `'MEP'`
  - `'USD MEP - ARGENTINA S/MULC'` → `'MEP S/MULC'`
  - `'Dólar Linked'` → `'DL'`
  - Valores ya cortos del CSV de capital (`irsa_deuda.csv`, `cresud_deuda.csv`) — e.g. `'Cable'`, `'MEP S/MULC'` — se devuelven sin cambio (passthrough)
- **`IRSA_PIE_COLORS`** — lookup `label → color` para el pie chart IRSA: `{ 'Cable': '#1D4B6E', 'MEP': '#3A6E9B', 'MEP S/MULC': '#5B8DB8', 'Cable s/MULC': '#7AAFC8' }`
- **`CRESUD_PIE_COLORS`** — lookup análogo para Cresud: `{ 'Cable': '#1A3D2A', 'HD': '#1A3D2A', 'MEP': '#2D6B4A', 'MEP S/MULC': '#4A8C60', 'Cable s/MULC': '#5EA375', 'DL': '#6BBF8A' }`
- **`_pieColor(label, colorMap)`** — helper que retorna el color del mapa o `'#94A3B8'` como fallback
- `setIrsaTlView(mode, btn)` — toggle Solo Capital / + Intereses en timeline IRSA; controla `#irsa-tl-cap`, `#irsa-tl-full`, `#irsa-tl-int-legend`
- `setCresudTlView(mode, btn)` — ídem para Cresud; controla `#cresud-tl-cap`, `#cresud-tl-full`, `#cresud-tl-int-legend`
- Fecha dinámica en el header: IIFE al final del `<script>` popula todos los `.header-today` con la fecha actual en formato `dd/mm/yyyy` usando `new Date()`
- No hay frameworks JS — vanilla JS puro

### Columna Outstanding (tabla de detalle)

Nueva columna **Outstanding (USD M)** añadida entre **Capital (USD M)** y **Año Fiscal** en ambas tablas (`#irsa-mat-table`, `#cresud-mat-table`).

**Lógica**:
- Para ONs con amortización parcial (e.g. ON XIV con 3 cuotas): muestra el outstanding reverse-cumulativo — suma del capital de la tranche actual más todas las futuras del mismo instrumento
- Para filas bancarias: muestra el capital íntegro (outstanding = monto de la tranche)
- Para ONs bullet (una sola tranche): outstanding = capital de esa tranche

**Funciones**:
- `_computeOutstandingMap(rows)` — agrupa filas USD vigentes por `Concepto`, las ordena por fecha y computa el acumulado reverso; retorna un mapa `"Concepto|YYYY-MM-DD" → outstanding`
- `_applyOutstandingCol(tableId, map)` — recorre `tbody tr:not(.extra-row)` y rellena la celda `.outstanding-td` con el valor del mapa (o "—" si no hay match)
- Para IRSA: se llama internamente desde `_updateIrsaTable()` — ya no es necesario llamarla por separado desde `_rebuildIrsa()` ni `initIrsaMatChart()`
- Para Cresud: se llama internamente desde `_updateCresudTable()` — ya no es necesario llamarla por separado desde `_rebuildCresud()` ni `initCresudMatChart()`

**CSS**: `.outstanding-td` — clase en cada `<td>` de la columna

**Extra-rows (descubiertos)**: incluyen una `<td></td>` vacía extra para mantener alineación de columnas

### Columna Tipo (tabla de detalle)

La segunda columna de ambas tablas ahora muestra el tipo de instrumento específico basado en la columna `MONEDA` del CSV, en lugar del texto genérico anterior ("Bono HD", "Bono DL"):
- ONs IRSA: `"Cable"`, `"MEP"`, `"MEP S/MULC"`, `"CABLE S/MULC"`
- ONs Cresud: `"MEP"`, `"MEP S/MULC"`, `"DL"`, `"CABLE S/MULC"`
- Bancarias: `"Bancaria"` (sin cambio)

### Columna Call Option (tabla de detalle)

Columna interactiva añadida en ambas tablas (`#irsa-mat-table`, `#cresud-mat-table`) entre **Vencimiento** y **Capital (USD M)**. Muestra si el bono es actualmente ejercible y permite ver el detalle al hacer click.

**UI por fila**:
- 🟢 Botón verde `"Callable"` — hoy ≥ call date
- 🔴 Botón rojo `"Not Callable now"` — existe call option pero todavía no ejercible
- Filas con `Tipo = "Bancaria"` → celda vacía (sin botón)
- ONs sin call option (e.g. ON XLII) → celda vacía

**Fuente de datos** (dinámica desde CSV, no hardcodeada en `index.html`):
- `IRSA/irsa_call_data.csv` — ONs con call date simple: `ON,CallDate,Price` (e.g. XVIII, XX, XXII, XXIII)
- `IRSA/irsa_call_schedule.csv` — ONs con schedule escalonado: `ON,From,Price`, una fila por tramo (e.g. XIV, XXIV)
- `Cresud/cresud_call_data.csv` — ídem simple para Cresud (XXV, XL, XLIV...LIII)
- `Cresud/cresud_call_schedule.csv` — ídem schedule para Cresud (vacío actualmente — ningún ON de Cresud tiene call escalonado)
- ONs sin call option (e.g. ON XLII) simplemente no aparecen en ninguno de los 4 CSVs
- `_loadCallData()` — fetchea los 4 CSVs en paralelo, parsea con `_parseIrsaCsv` y construye el global `callData` (`{ "ON <nombre>": {...} }`); se llama una vez al final del script, antes de `initIrsaMatChart()`/`initIrsaTimeline()`/`initCresudMatChart()`/`initCresudTimeline()` (que dependen de `callData` para renderizar el botón de Call Option en la tabla de detalle)

**Lógica**:
- `callData` — objeto con los datos de call de cada instrumento; dos tipos:
  - `type: "schedule"` (ON XIV, ON XXIV): callable si `today >= start`; el popover muestra tabla escalonada de precios por tramo
  - Sin type (resto): callable si `today >= callDate`; el popover muestra Call Date + Price
  - Ausente del objeto (ON XLII): sin call option
- `_callIsCallable(key)` — retorna `true/false/null`; `null` = no tiene call
- `_callCurrentPrice(key)` — recorre los steps del schedule para encontrar el precio vigente
- `_callPopoverHtml(key, outstanding)` — genera el HTML del popover; muestra "Outstanding: X USD M" en la cabecera del popover; lee el outstanding desde `td[6]` de la fila del botón
- `_callCellHtml(instrText)` — genera el HTML del botón para una fila
- `initCallColumns()` — función presente en el código pero **ya no se llama al cargar**; era la inyección tardía de `<td>` de Call Option en filas hardcodeadas. Ahora ambas tablas son completamente dinámicas: tanto `_renderIrsaTableBase()` como `_renderCresudTableBase()` incluyen el Call Option `<td>` inline al generar cada `<tr>`
- `toggleCallPopover(btn, key)` — muestra/oculta el popover fijo; lo mide off-screen antes de posicionarlo para evitar desborde de viewport; click fuera lo cierra
- `_callPopoverBtn` — referencia al botón activo (para toggle)

**CSS**: `.call-btn`, `.call-btn.callable` (`#16a34a`), `.call-btn.not-callable` (`#dc2626`), `.call-popover` (fijo, fondo `#111`), `.call-sched-table`

**Integración con extra-rows**: `_updateIrsaTable` y `_updateCresudTable` incluyen un `<td></td>` vacío en la posición de Call Option al generar filas de descubiertos, para mantener la alineación de columnas.

### ONs Calleadas

Card debajo de la tabla de detalle de instrumentos (IRSA y Cresud), que lista las ONs canceladas anticipadamente por ejercicio de call. Se oculta automáticamente (`display:none`) si el CSV de la empresa no tiene filas.

**Fuente de datos**: `IRSA/irsa_calls_ejecutados.csv` y `Cresud/cresud_calls_ejecutados.csv` — columnas `ON,Fecha Ejecucion,Precio,Monto,Tasa,Moneda`. `Fecha Ejecucion` formato `DD/MM/YYYY`; `Monto` es el nominal callado en USD (número plano, sin separadores); `Precio` string tal cual se muestra (e.g. `"100%"`).

**Funciones** (`index.html`):
- `_loadCalledOns()` — fetchea ambos CSVs en paralelo (`_csvFetch`), parsea con `_parseIrsaCsv`, y llama `_renderCalledOnsTable()` para cada empresa; se dispara al final de la IIFE de init junto con `initIrsaMatChart()`/`initCresudMatChart()`/etc.
- `_renderCalledOnsTable(sectionId, tableId, rows)` — ordena las filas por `Fecha Ejecucion` ascendente, genera las filas de `<tbody>`, y muestra/oculta el contenedor (`#irsa-called-section` / `#cresud-called-section`) según si hay datos

**Cómo agregar una ON calleada**: cuando se ejecuta/confirma un call, hay dos pasos:
1. Appendear una fila al CSV correspondiente (`irsa_calls_ejecutados.csv` / `cresud_calls_ejecutados.csv`) con los datos del call ejecutado.
2. **Cortar el schedule activo del instrumento** en `*_deuda.csv` y `*_deuda_total.csv`/`*_completo.csv` — cambiar la `Fecha Fin` de la fila de capital a la fecha de ejecución del call (en vez del vencimiento original), y reemplazar el último cupón de intereses pendiente por un stub `Intereses + Capital` que corre desde la fecha del cupón anterior hasta la fecha de ejecución (interés prorrateado por los días reales, misma convención Actual/365 que el resto del schedule), eliminando las filas de cupones posteriores que ya no van a ocurrir. Sin este paso, el instrumento seguiría apareciendo en maturity wall/timeline/tabla hasta su vencimiento original en vez de desaparecer en la fecha del call (el filtro automático de vencidos usa `Fecha Fin <= hoy`).

No hace falta tocar `*_call_data.csv`/`*_call_schedule.csv` — una vez que pasa la fecha de ejecución, la fila de capital se auto-excluye por vencida y el botón de Call Option deja de mostrarse solo.

**Nota Cresud**: `Cresud/historial_calls.csv` es un archivo aparte (schema `ON,Fecha Call Ejercido,Fecha Maturity Original,Precio Call,Motivo,Monto Nominal USD,Tasa`), documentado en `Cresud/README_datos.md` y consumido por un agente Copilot externo ("Mercado de Capitales") — no lo lee el dashboard. Al registrar un call nuevo de Cresud, appendear también una fila ahí para que ambas fuentes queden en sync.

**CSS**: `.called-ons-table` — reutiliza `.mat-table` pero sobreescribe los anchos de columna (`nth-child`) a 20% parejo, porque `.mat-table` trae anchos fijos pensados para su tabla de 8 columnas.

### Agregar Descubierto (modal en sesión)
Permite añadir descubiertos bancarios de corto plazo (1–14 días) en memoria durante la sesión, sin editar CSVs manualmente. Los datos **no persisten** al refrescar; el flujo previsto es: agregar → descargar CSV actualizado → reemplazar el archivo y hacer commit.

**UI**: botón "**+ Agregar Descubierto**" encima de la tabla de detalle en cada sección (IRSA y Cresud). El modal se pre-selecciona con la empresa correspondiente.

**Campos del formulario**: Empresa · Nombre/Banco · Moneda (USD / ARS) · Fecha Inicio · Fecha Vencimiento (máx. 14 días) · Monto · Tasa %.

**Comportamiento por moneda**:
- **USD**: el descubierto se refleja en el maturity wall (barra "Deuda Bancaria" `#355F7E`), en la timeline de capital (badge "Desc."), en el pie chart (bucket HD) y en la tabla de detalle.
- **ARS**: solo aparece en la tabla de detalle (columna Tipo = "Desc. ARS", monto en naranja). No afecta charts ni pie.

**Globals de estado**:
- `_irsaCapRows` / `_cresudCapRows` — filas del CSV de capital cargadas al init
- `_irsaFullRows` / `_cresudFullRows` — filas del CSV completo (intereses)
- `_cresudOnMoneda` — lookup `Clase → Moneda` de `cresud_completo.csv`
- `_irsaExtraRows` / `_cresudExtraRows` — filas añadidas en sesión
- `_irsaCapCsvText` / `_cresudCapCsvText` — texto original del CSV (base para descarga)
- `_irsaPieChart` / `_cresudPieChart` — referencias a los Chart.js de pie
- `_irsaPieTotal` / `_cresudPieTotal` — totales dinámicos usados en el callback de tooltip del pie
- `_brechaMEP` — brecha MEP / Dólar Oficial (default `1.0`); fijo, sin UI
- `_brechaCC` — brecha CCL/Cable / Dólar Oficial (default `1.0`); fijo, sin UI

**Funciones principales**:
- `_buildIrsaExtraRow(nombre, fi, ff, monto, tasa, moneda)` — construye objeto compatible con `irsa_deuda.csv`; usa `MONEDA: isUsd ? 'HD' : 'ARS'`, `Monto USD='0'` para ARS (reemplazó el campo `TC`)
- `_buildCresudExtraRow(...)` — ídem para `cresud_deuda.csv`
- `_rebuildIrsa()` / `_rebuildCresud()` — recalcula todo: maturity wall, timeline cap, pie chart, tabla, KPI boxes
- `_applyIrsaMatData(d)` / `_applyCresudMatData(d)` — aplican datos pre-calculados al chart Chart.js; usados tanto por los toggles de vista como por el rebuild
- `_updateIrsaPie(allCapRows)` / `_updateCresudPie(allCapRows)` — llaman a `_computePieDataFromRows`, actualizan `labels`, `data` y `backgroundColor` del chart dinámicamente, y regeneran el HTML de la leyenda (`.currency-legend`) completo
- `_renderIrsaTableBase()` — genera todas las filas base de `#irsa-mat-table` desde `_irsaCapRows`; filtra USD no-vencidas, ordena por fecha ascendente, incluye columna Call Option inline en cada `<tr>`. Se llama desde `_updateIrsaTable` en cada render. Instrumento display: `'ON ' + Concepto` para ONs, `Concepto + ' Bancaria'` para bancaria.
- `_renderCresudTableBase()` — ídem para `#cresud-mat-table` desde `_cresudCapRows`. Se llama desde `_updateCresudTable`.
- `_updateIrsaTable(allCapRows)` — limpia extra-rows, llama `_renderIrsaTableBase()` (regenera filas base), re-agrega `.extra-row` de descubiertos, recalcula total, y llama `_applyOutstandingCol` internamente
- `_updateCresudTable(allCapRows)` — ídem para Cresud; llama `_renderCresudTableBase()`
- `_computePieDataFromRows(rows)` — función unificada que agrupa filas USD vigentes por `_tipoLabel(r['MONEDA'])`, ordena por valor descendente; retorna `{ labels, values, total }`. Reemplaza las funciones individuales `_computeIrsaPieData` y `_computeCresudPieData` que fueron eliminadas
- `_computeKpis(rows, parseTasa)` — calcula tasa y vida promedio ponderadas (Σ monto×tasa / Σ monto y Σ monto×años / Σ monto) sobre filas USD vigentes; `parseTasa` es función para parsear el formato de tasa del CSV. Peso: `Monto Webcast` (nominal, no ajustado por brecha). Divisor de tiempo: 365 días exactos (no 365,25). Ambas convenciones alineadas con el Excel de seguimiento interno.
- `_updateIrsaKpis(allCapRows)` — actualiza `#irsa-kpi-tasa`, `#irsa-kpi-vida`, `#irsa-kpi-note`; usa parsing con punto decimal ("8.75%") — mismo formato que Cresud desde el cambio de schema de `irsa_deuda.csv`
- `_updateCresudKpis(allCapRows)` — ídem para Cresud; usa parsing con punto decimal ("6.00%")
- `openDescModal(empresa?)` — abre modal; si se pasa `empresa` ('irsa'/'cresud') lo pre-selecciona, si no detecta el tab activo
- `submitDescubierto()` — valida fechas y monto, construye fila, llama rebuild
- `removeDescubierto(empresa, idx)` — splice del array y rebuild
- `downloadDescCsv()` — serializa extra rows al formato CSV de cada empresa y descarga el archivo actualizado

### Brecha S/MULC (fija en 1.0)

Permite ajustar el tipo de cambio implícito de los instrumentos sin acceso al MULC para reflejar el costo económico real en términos de dólares a tipo oficial.

**Concepto**: la brecha es el cociente entre el tipo de cambio de liquidación del instrumento (MEP o CCL/Cable) y el Dólar Oficial. Un instrumento `MEP S/MULC` con brecha 1.05 implica que el costo económico en USD equivalente oficial es el 105% del nominal.

**Fórmula**: `Monto USD efectivo = Monto Webcast × brecha`  
(para instrumentos S/MULC — los demás usan `Monto USD` del CSV directamente)

**UI**: removida el 2026-11-12 — los inputs `MEP / Oficial` y `CCL / Oficial` (`.brecha-strip`) y su handler `_applyBrechaInputs` se sacaron de las secciones IRSA y Cresud. `_brechaMEP` / `_brechaCC` quedan fijos en `1.0` (instrumentos S/MULC se valúan a su nominal). Para reintroducir un ajuste, cambiar esos valores en el JS o restaurar el strip desde el historial de git.

**Alcance del recálculo** de la brecha (si se cambian los valores en el JS):
- Maturity wall (barras y tooltips) — vía `_buildIrsaMatData` / `_buildCresudMatData`
- Tabla de detalle (columna Capital y Outstanding) — vía `_renderIrsaTableBase` / `_renderCresudTableBase`
- Pie chart de moneda — vía `_computePieDataFromRows`
- Timeline capital-only — vía `_renderIrsaCapTimeline` / `_renderCresudCapTimeline`
- Full timeline banking — vía `_renderCresudFullTimeline` (rama Prefi)

**Lo que NO cambia** con la brecha: KPIs de tasa y vida promedio ponderada (siguen usando `Monto Webcast` como peso, que es la convención del Excel interno).

**Funciones**:
- `_rowUsdAmt(r)` — helper centralizado; detecta `r['MONEDA'].includes('S/MULC')` y aplica `_brechaCC` o `_brechaMEP` según si incluye `'CABLE'`. Para el resto: `parseFloat(r['Monto USD'])`.

**Maturity wall IRSA — dataset 3**: se agregó un tercer dataset "Deuda Bancaria" (color `#355F7E`, índice 0) delante de "ONs" (color `#41729C`; otras, índice 1) y "ONs" (xxiv, índice 2). El plugin de anotación `irsaMatPlugin` usa `m0/m1/m2` y elige la barra más alta para el label de total.

**Formato CSV de descarga**:
- IRSA: `AÑO,FY,MONEDA,Periodo,Compañía,Sociedad,Concepto,Concepto 2,Fecha Inicio,Fecha Fin,Tasa,Moneda,Monto Webcast,Monto USD,Outstanding` — tasa con punto decimal; sin `TC`; columna `Outstanding` al final
- Cresud: `AÑO,FY,MONEDA,Periodo,Compañía,Sociedad,Concepto,Concepto 2,Fecha Inicio,Fecha Fin,Tasa,Moneda,Monto Webcast,Monto USD` — sin `TC`, tasa con punto decimal

### Lógica de filtrado CSV (maturity walls)
- Se excluyen automáticamente filas donde `Moneda != 'USD'`
- Se excluyen automáticamente filas donde `Fecha Fin <= hoy` (vencimientos pasados desaparecen solos)
- Agrupación FY: usa columna `FY` del CSV (e.g. "FY2026", "FY2027") — un instrumento puede tener `AÑO` distinto al año fiscal de su `FY`
- Agrupación Calendario: usa columna `AÑO`
- Label FY actual (año en curso): `"IVQ YY"` — años futuros: `"FY YY"` (calculado dinámicamente)
- **Cresud FY view**: el FY en curso se divide en barras por quarter fiscal (IIIQ, IVQ, etc.) según la fecha de vencimiento; los FYs futuros se agrupan en una sola barra anual. IRSA no requiere este split (todos sus vencimientos FY en curso caen en IVQ).

### Lógica de las timelines IRSA (dinámica)
- **Auto-expiry**: filas con `Fecha Fin <= hoy` se excluyen automáticamente; la timeline se actualiza sola con el paso del tiempo
- **Posicionamiento**: eventos distribuidos uniformemente de izq a der, `left = 5 + i × (90 / (n–1)) %`; alternancia arriba/abajo por índice par/impar
- **Badges IRSA** en `#irsa-tl-cap`: texto via `_tipoLabel(r['MONEDA'])` (e.g. "Cable", "MEP S/MULC"); color: S/MULC → `#5B8DB8`, resto → `#1D4B6E`; reemplazó el texto hardcodeado "HD" / "HD s/MULC" y la lógica `TC < 0.99`
- **Badges IRSA** en `#irsa-tl-full`: texto via `_tipoLabel(r['Moneda'])` desde `irsa_deuda_total.csv`; misma lógica de color para eventos de capital; eventos de interés también muestran el tipo de moneda (e.g. "Cable", "MEP") en lugar de "Intereses" — badge azul claro `#7AAFC8`
- **Eventos de interés agrupados**: filas consecutivas de tipo `Intereses` con la misma `Fecha Fin` se muestran como un solo evento (e.g. XXII+XXIII en Jul 2026); se suman los montos y se concatenan las tasas ("5,75/7,25%")
- **Eventos de capital**: filas `Intereses + Capital` siempre generan un evento individual (nunca se agrupan)
- **Formato de montos**: `_fmtM(n)` → divide por 1e6, fija a 1 decimal, cambia punto decimal por coma (e.g. 19218167 → "19,2M")
- **Parsing de montos CSV**: `_parseNum(s)` elimina puntos de miles y reemplaza coma decimal por punto (formato europeo "19.218.167,92") — solo para `irsa_deuda_total.csv`. Los montos en `cresud_completo.csv` son floats planos ("12609341.91") y se parsean con `parseFloat()` directamente
- **Tasa en CSVs de Cresud**: formato punto decimal ("6.00%") — igual que IRSA ahora (ambos usan punto desde el cambio de schema)
- **Badges Cresud** (`_cresudCapBadge`, `_cresudFullBadge`): texto via `_tipoLabel()` para todos los tipos excepto "Prefi" (banking) y "DL"; colores: Prefi → `#1A3D2A`, DL → `#6BBF8A` (texto oscuro `#0F172A`), S/MULC → `#4A8C60`, resto → `#1A3D2A`; eventos de interés en timeline full usan `_cresudFullBadge(...).badge` para mostrar el tipo de moneda en lugar de "Intereses" — badge azul claro `#7AAFC8`
- **Badge DL**: requiere `badgeTextColor = '#0F172A'` en `_tlEvHtml` porque el verde claro (#6BBF8A) no contrasta con texto blanco
- **Full timeline Cresud**: fuente dual — `cresud_completo.csv` para ONs con schedule de intereses, `cresud_deuda.csv` para prefinanciaciones bancarias (BBVA, Ciudad) que no tienen cupones en el CSV completo; se mergean y reordenan por fecha
- **Columna ON en Cresud**: en `cresud_completo.csv` es `Clase` (e.g. "XLIV"); en `cresud_deuda.csv` es `Concepto`

### Colores de la timeline de intereses
- IRSA intereses: `#7AAFC8` (azul claro)
- Cresud intereses: `#7AAFC8` (mismo azul, consistencia visual)
- Clase `.tl-int` aplica estilos reducidos (fuente y stem más chicos) para eventos de interés
- **Badge text**: los eventos de interés muestran el tipo de moneda del instrumento (e.g. "Cable", "MEP", "MEP S/MULC") en lugar del texto genérico "Intereses". IRSA usa `_tipoLabel(ev.rows[0]['Moneda'])`; Cresud usa `_cresudFullBadge(ev.rows[0]['Moneda']).badge`. El color del badge (`#7AAFC8`) y el fondo de la tarjeta (`.tl-int`) permanecen sin cambio para mantener la distinción visual respecto a eventos de capital.

## Flujo de trabajo
- **Ver cambios**: el dashboard está deployado en Cloudflare Pages — refrescar el browser tras cada commit (Cloudflare redespliega en ~1 min)
- **Actualizar datos de maturity walls**: editar el CSV correspondiente y hacer commit; el chart se recalcula automáticamente al cargar la página
- **Actualizar timeline IRSA**: editar `irsa_deuda.csv` (capital) o `irsa_deuda_total.csv` (capital+intereses) y hacer commit; la timeline se regenera automáticamente
- **Actualizar IRSA (ON nueva)**: agregar filas en `irsa_deuda.csv` (capital) y `irsa_deuda_total.csv` (schedule de intereses); tabla, KPIs, maturity wall, pie chart y timelines se recalculan solos — sin tocar `index.html`. Agregar también fila en `IRSA/irsa_call_data.csv` (call date simple) o `IRSA/irsa_call_schedule.csv` (call escalonado) si el instrumento tiene call option.
- **Actualizar Cresud (ON nueva)**: agregar filas en `cresud_deuda.csv` (capital) y `cresud_completo.csv` (schedule de intereses); tabla, KPIs, maturity wall, pie chart y timelines se recalculan solos — sin tocar `index.html`. Agregar también fila en `Cresud/cresud_call_data.csv` o `Cresud/cresud_call_schedule.csv` si el instrumento tiene call option.
- **Actualizar timeline Cresud**: editar `cresud_deuda.csv` (capital, banking) o `cresud_completo.csv` (capital+intereses de ONs) y hacer commit
- **No hay build step** — editar archivos y hacer commit directamente

### Curvas ONs (sub-tab dentro de la pestaña **Mercado**)
> Desde 2026-10-07 Curvas ONs y Propias viven en su propia pestaña de nav **Mercado** (`#page-mercado`, `data-co="mercado"`, ubicada después de Deals; color `#0E7490`), ya no dentro de Deals. Sub-vistas con `setMercadoView(mode, btn)` (`'curvas'` por defecto / `'propias'`); `switchTab('mercado')` re-renderiza los charts de la sub-vista activa porque no se pueden dibujar con el contenedor oculto. Los ids (`deals-view-curvas`, `deals-view-propias`, `curvas-*`, `propias-*`) se mantuvieron.
Vista de curva de rendimientos de bonos corporativos USD del mercado argentino. Fuente: **tablero BYMA Educa** (`https://tablero.bymaeduca.com.ar/`, reemplazó al informe IAMC en 2026-10-06 — mismos números: la YTM coincide con la del IAMC a ±0,005 pp, pero con más decimales, más bonos y datos extra).

**Scraper** (`scraper_curvas.py`):
- El tablero es un único HTML (~2,4 MB) con todo embebido en `<script id="payload" type="application/json">`; no hay API — un GET + `json.loads`. Usamos `payload['on']` (ONs): `rows` (una por ticker, ~52 campos), `histi` (~21 ruedas de TIR/CY/precio sucio por ticker), `fecha`/`fecha_liq`.
- Solo segmento `hd` (hard dollar, 207 ONs): `dlf`/`dlz`/`ars` se descartan. Los 3 tickers que el IAMC traía y BYMA no (MGCN, RC2CO, YFCNO) eran outliers que el frontend ya filtraba.
- Guarda `curvas_on.csv` (sobreescribe con la rueda del payload, `Fecha` = fecha de la rueda de BYMA, no la de hoy) y appendea `curvas_propias_historico.csv`.
- **`Precio_Clean` se calcula**: BYMA publica `px` como precio *sucio* sobre 100 de VN **original**. Clean por 100 de valor residual = `(px − ai) / vr × 100` (`ai` = interés corrido, `vr` = valor residual; `vt = vr + ai`). Importa en amortizantes (IRCFO: `px` 49,9 vs clean 102,5 con `vr` 47,5). Validado contra el IAMC: error mediano 0,035 pts (el IAMC redondea a 0,1).
- Moneda (`Moneda`): `mp = MEP` → `USD Mep`; `CCL` + Ley NY → `USD Int`; `CCL` + Ley Arg → `USD Cable`. Reemplaza a `curvas_moneda_lookup.csv` (ya no se usa). Difiere del lookup viejo en 11 tickers; BYMA es la fuente de verdad.
- Sector: `_SECTOR_RULES` por prefijo de ticker (más `_INDUSTRIA_FALLBACK` desde el `sec` de BYMA). Si hay tickers en `Otros` el scraper los lista en el log — agregar el prefijo a `_SECTOR_RULES`. Emisor: `EMISOR_MAP` con fallback al nombre de BYMA.
- Uso: `python scraper_curvas.py` · `--backfill` (completa ruedas faltantes de propias desde `histi`) · `--commit` · `--from-file tablero.html` (pruebas con HTML ya descargado)
- **Backfill**: para ruedas pasadas el interés corrido se reconstruye desde el `ai` de hoy restando el devengo 30/360 (liquidación T+1 hábil, sin feriados); si da negativo (hubo cupón en el medio) o el bono amortizó entre esa rueda y hoy, la fila se omite. Las filas backfilleadas no tienen `DM`, `Var_*`, `ADTV_USD`, `Canje_Pct` (no vienen en `histi`).
- Requiere: `pip install requests`
- **IRSA** (`IRC*`) y **Cresud** (`CS*`) clasificados ambos como `Real Estate` (no Agroindustria)
- **SSL corporativo**: la red IRSACORP hace inspección SSL; el helper `_get(url)` intenta primero con verificación SSL y, si falla por `SSLError`, reintenta con `verify=False`. En GitHub Actions funciona con verificación normal.
- **GitHub Actions** (`.github/workflows/scraper-curvas.yml`): solo requiere `pip install requests` (ya no pdfplumber/beautifulsoup4).
- **Permisos del workflow**: el workflow declara `permissions: contents: write`. Sin esto, el `GITHUB_TOKEN` tiene solo permisos de lectura por defecto (desde 2023) y el `git push` del bot falla silenciosamente.
- **Integración con Cloudflare Pages**: el push del bot al repo dispara automáticamente un redeploy en Cloudflare Pages (integración Git nativa).
- **Riesgo**: el tablero es un producto nuevo de BYMA sin contrato público; si cambian el formato del payload el scraper falla con `[ERROR]`/`[!]` y no pisa los CSV.

**`curvas_on.csv`** — columnas: `Fecha, Ticker, Emisor, Industria, Ley, Cupon, Vencimiento, Prox_Cupon, Precio_Clean, YTM, CY, DM, CX, WAL, Monto_Emitido, ADTV_ARS, Cierre_ARS, Accr_Int, VT, VR, Estructura, Frec_Cupon, Cuotas_Capital, Frec_Capital, Prox_Capital, Precio_Dirty, Paridad, Var_Px_Pct, Var_YTM_bps, ADTV_USD, Canje_Pct, MEP_Implicito, CCL_Implicito` (más `Moneda` tras `Ley`). Campos nuevos de BYMA: `Precio_Dirty` (px sobre VN original), `Paridad`, `Var_Px_Pct` (variación diaria %), `Var_YTM_bps`, `ADTV_USD` (volumen diario promedio en USD), `Canje_Pct` (spread MEP vs CCL del bono), `MEP_Implicito`/`CCL_Implicito` (TC implícitos).
- `Ley`: `Arg` (ley argentina) o `NY` (ley Nueva York)
- `YTM` / `CY`: número decimal sin `%` (e.g. `6.5` = 6.5%)
- `DM`: duración modificada decimal
- `Precio_Clean`: precio limpio en % del par; filas sin precio se excluyen del frontend
- `Monto_Emitido`: monto emitido en millones USD
- `ADTV_ARS`: volumen diario promedio 20 ruedas en millones ARS
- Vencimiento: formato `DD-Mon-YYYY` (e.g. `17-Jan-2034`)

**Filtros de datos aplicados al parsear** (`initCurvasSection`):
- Se descartan filas sin `Precio_Clean` (vacío o `-`)
- Se descarta **San Miguel** — reestructurado
- Se descartan bonos con **YTM < 0%** — outliers de precio
- Se descartan bonos con **YTM > 20%** — distressed

**Scatter charts** (dos paneles side-by-side, separados por **jurisdicción legal**):
- **Panel izquierdo**: bonos de **Ley Argentina**
- **Panel derecho**: bonos de **Ley Nueva York**
- Eje X: `DM` (Duración Modificada), mínimo fijo en 0
- Eje Y: `YTM` (%)
- Color por sector (`_CURVAS_SECTOR_COLORS`): Real Estate `#1D4B6E`, Finanzas `#7C3AED`, Petróleo & Gas `#B45309`, Telecomunicaciones `#0891B2`, Electricidad `#D97706`, Agroindustria `#16A34A`, Construcción `#DC2626`, Alimentos y Bebidas `#DB2777`, Materiales Básicos `#64748B`, Aerolíneas `#0369A1`
- Tooltip al hover: Ticker, Emisor, Sector, Cupón, Vencimiento, Precio, YTM (con variación 1d en bps), DM, ADTV (US$, formato K/M vía `_fmtKM`)
- No hay toggle MEP/CCL en los charts; la moneda de liquidación (`Moneda`: USD Mep / USD Int / USD Cable) viene de BYMA y se filtra con el dropdown Moneda
- IDs canvas: `curvas-chart-arg`, `curvas-chart-ny`
- **Línea de tendencia**: regresión polinómica grado 2 via `_curvasTrendPoints(points)`

**Tabla** (15 columnas, sortable): Ticker · Emisor · Industria · Cupón · Vencimiento · Ley · Moneda · Precio (%) · Var. px (1d) · YTM · Var. YTM (bps) · CY · DM · Monto (US$ M) · ADTV (US$, formato K/M vía `_fmtKM`). Las variaciones se colorean por signo (`_curvasFmtDelta`); ADTV = volumen diario promedio de las últimas 20 ruedas en US$ (suma de los 3 tickers del bono: pesos, MEP y cable), mostrado en miles.
- Filas IRSA: detectadas con `_curvasIsIrsa(ticker)` → `ticker.startsWith('IRC')` → fondo `#EBF2F8`
- Filas Cresud: detectadas con `_curvasIsCresud(ticker)` → `/^CS\d/.test(ticker)` → fondo `#EBF4EE`

**Tooltips de encabezados** (tabla de Curvas ONs y snapshot de Propias): al pasar el mouse por el título de una columna aparece un cuadro con su definición; en celular se muestra al tocar el ícono ⓘ junto al título (el tap en el título sigue ordenando). Los textos viven en `_TH_TIPS` (al final del `<script>`), indexados por posición de columna por id de tabla (`curvas-table`, `propias-snap-table`) — **al agregar/quitar/reordenar una columna hay que actualizar el array correspondiente**. Un único `<div id="th-tip">` flotante (`position: fixed`, se ajusta al viewport y se cierra con scroll, resize, Esc o tap afuera). El snapshot de Propias usa `.curvas-table` (no `.deals-table`, que en ≤600px se convierte en cards sin encabezados).

**Filtros de UI**: Emisor (texto libre) · Industria (dropdown dinámico) · Ley (Arg/NY) · Moneda (USD Mep / USD Int / USD Cable) · ADTV mín. en US$ k (`#curvas-f-adtv`, útil para ocultar bonos ilíquidos de la curva) · Limpiar

**Globals de estado**:
- `_curvasAllRows` — todas las filas válidas del CSV (post-filtros de parseo)
- `_curvasFiltered` — subconjunto tras filtros de UI
- `_curvasSortCol` / `_curvasSortAscending` — estado de sort de la tabla

**Flujo de actualización**: correr `python scraper_curvas.py` en días hábiles (toma la última rueda publicada por BYMA) → commit de `curvas_on.csv` → el frontend toma los datos nuevos automáticamente al refrescar.

### Propias (sub-tab dentro de **Mercado**, a la derecha de "Curvas ONs")

Vista de evolución histórica de precio y YTM, acotada a las ONs propias (IRSA: tickers `IRC*`; Cresud: tickers `CS<dígito>*`). Dos gráficos de línea (Chart.js) — Precio limpio y YTM — con un desplegable para elegir el instrumento; siempre un instrumento a la vez, sin overlay de series.

**Fuente**: `curvas_propias_historico.csv` (columnas: `Fecha, Ticker, Emisor, Vencimiento, Precio_Clean, YTM, CY, DM, Var_Px_Pct, Var_YTM_bps, ADTV_USD, Canje_Pct, Paridad, Vol_Dia_ARS, VN_Dia`; las dos últimas son el volumen operado de la rueda en ARS y en VN, agregadas 2026-10-08 y vacías en ruedas anteriores) — a diferencia de `curvas_on.csv` (que se sobreescribe con la rueda más reciente), este CSV **se appendea** cada corrida del scraper: `scraper_curvas.py` filtra las filas `IRC*`/`CS<dígito>*` de la rueda del día (`append_propias_historico()`) y las agrega al final, deduplicando por `Fecha` para que correr el scraper dos veces el mismo día no duplique filas. El histórico hasta 2026-09-30 viene del IAMC (backfill inicial, `historico_propias.py`, ya eliminado); desde 2026-10-01 viene de BYMA (algunas ruedas con `--backfill`, sin las columnas nuevas). Además de los gráficos de precio limpio y YTM, la tab tiene dos gráficos de barras — **ADTV (US$ miles)** y **Canje MEP/CCL (%)** — que solo muestran ruedas con dato (desde 2026-10-06; se van llenando día a día), y un snapshot de la última rueda (tabla `#propias-snap-table`, armada en `_propiasRenderSnapshot()` desde `curvas_on.csv`) con precio, variación diaria, YTM, Δ YTM en bps, **vs. curva (bps)**, DM, monto, ADTV en USD y canje.
- **vs. curva (bps)**: YTM del bono menos el valor de la curva de mercado de su misma ley (regresión polinómica grado 2 sobre todos los bonos `hd` post-filtros, `_curvasFitCoefs`) a igual DM. Positivo = rinde más que la curva (más barato); negativo = más caro. Es una referencia estadística, no un spread de emisor.

**Frontend** (`index.html`):
- `initPropiasSection()` — carga y parsea `curvas_propias_historico.csv`, ordena por fecha ascendente, puebla el `<select>` de instrumento agrupado en `<optgroup>` IRSA / Cresud (ordenados alfabéticamente dentro de cada grupo), y llama `_propiasRenderCharts()`
- `_propiasRenderCharts()` — filtra `_propiasAllRows` por el ticker seleccionado en el dropdown y redibuja ambos charts; no hace nada si la vista está oculta (evita renderizar canvas con `display:none`, mismo patrón que `_dealsRenderVolumeChart`)
- `_propiasBuildLineChart(canvasId, existingInst, labels, values, color, opts)` — helper genérico de line chart (área rellena, sin puntos salvo hover, tooltip oscuro); reutilizado para Precio y YTM con distinto `decimals`/`suffix`
- `_propiasColorFor(emisor)` — `'#1D4B6E'` (IRSA) / `'#1A3D2A'` (Cresud), mismos colores de marca que el resto del dashboard
- Globals: `_propiasAllRows`, `_propiasChartPrecio`, `_propiasChartYtm`
- `setMercadoView('propias', btn)` — muestra la vista y llama `_propiasRenderCharts()` si ya hay datos cargados

**Reutiliza CSS de Curvas ONs** sin agregar clases nuevas: `.curvas-header-bar`, `.curvas-filters`, `.curvas-charts-grid`, `.curvas-chart-card`, `.curvas-chart-title`, `.curvas-chart-wrap`, `.deals-filter-group`/`.deals-filter-input.wide`.

### Deals (color: `#0F4C75` azul petróleo)
Sección de emisiones de ONs del mercado argentino. Fuente: `emisiones_obligaciones_negociables.csv`. Para agregar datos nuevos: solo hay que appendear filas al CSV y hacer commit; el frontend no requiere cambios.

**Filtros** (barra superior):
- Desde / Hasta: date range (default: hoy − 365d → hoy)
- Moneda: dropdown con valores únicos normalizados del CSV
- Tasa: dropdown (tipo de tasa)
- Emisor: búsqueda textual libre (parcial, case-insensitive)
- Calificación: dropdown (AAA, AA+, …, B-, Caa1, A1+, A-1, Sin calificación). `_dealsCalifTokens(r)` extrae las notas "limpias" del texto crudo (saca agencia entre paréntesis, separa por `/`; ej. `"AAA (Fix SCR) / AA+ (Moody´s)"` → `AAA`, `AA+`) y una emisión con varias notas aparece bajo cada una; filas sin nota reconocible → `SC` ("Sin calificación"). `_dealsPopulateCalif()` arma las opciones con las notas presentes en ambos CSVs (tabla principal + ON<10MM), en el orden de `_DEALS_CALIF_ORDER`
- Botón "Limpiar filtros": restaura los defaults de fecha y vacía el resto

**Tarjetas de resumen** (pills compactas, una sola línea): muestra el conteo de emisiones filtradas + VN total agrupado por Moneda. Los monedas se agrupan por sus valores normalizados.

**Tabla** (8 columnas, sortable por click en encabezado): Fecha · Emisor · Moneda · Tasa · Tasa/Margen · Plazo · VN · Calificación. Sort default: Fecha desc (más reciente primero).

**Mobile** (≤ 600px): los filtros colapsan a grid 2 columnas (Emisor y botón a ancho completo); la tabla se transforma en cards por fila con `data-label` vía CSS (`display: block` en `tr/td`, `td[data-label]::before` para las etiquetas). Fecha actúa como header de card (fondo tintado), Emisor como nombre prominente.

### Deals — JS

**Globals de estado**:
- `_dealsAllRows` — todas las filas parseadas del CSV (sin "resultado pendiente")
- `_dealsFiltered` — subconjunto tras aplicar filtros activos
- `_dealsSortCol` / `_dealsSortAsc` — columna activa y dirección de sort

**Funciones de parseo**:
- `_dealsNormMoneda(s)` — normaliza variantes de MONEDA a nombres canónicos (ver esquema CSV)
- `_dealsParseDate(s)` — parsea `"29-abr-26"` → `Date` usando `_DEALS_MON` (map mes ES → índice)
- `_dealsParseVN(s)` — parsea `"157.000,00"` → `157000.0` (formato argentino)
- `_dealsParseTasaNum(s)` — parsea `"9,45%"` → `9.45`
- `_dealsFmtDate(d)` — `Date` → `"29-abr-26"`
- `_dealsFmtVN(n)` — número → `"157.000,00"` (es-AR locale)

**Funciones principales**:
- `initDealsSection()` — fetch del CSV, parsea filas (descarta "resultado pendiente"), llama `_dealsSetDefaultDates()` + `_dealsPopulateDropdowns()` + `_dealsApplyFilters()`
- `_dealsSetDefaultDates()` — setea `deals-f-desde` = hoy − 365d y `deals-f-hasta` = hoy; usado al init y en `_dealsClearFilters()`
- `_dealsPopulateDropdowns()` — pobla los `<select>` de Moneda y Tasa con los valores únicos del dataset
- `_dealsApplyFilters()` — filtra `_dealsAllRows` → `_dealsFiltered`; llama sort + render + update headers
- `_dealsSortBy(col)` — toggle sort: invierte dirección si misma columna, o resetea a asc (desc para FECHA)
- `_dealsSortRows()` — ordena `_dealsFiltered` in-place; compara Dates, números o strings según columna
- `_dealsRenderSummary()` — pills compactas: tarjeta "Emisiones" (count) + una por Moneda (VN sum); salta monedas en `SKIP_MONEDA`
- `_dealsRenderTable()` — genera `<tr>` con 8 `<td>`; celdas no-header llevan `data-label` para la transformación CSS mobile
- `_dealsClearFilters()` — restaura fechas default, vacía el resto, re-aplica filtros
- `_dealsMonedaBadge(m)` — retorna `[cssClass, textoDisplay]` por tipo de moneda
- `_escHtml(s)` — escapa `&`, `<`, `>` (XSS safety en `innerHTML`)
- `_dealsUpdateSortHeaders()` — agrega clase `sort-asc` / `sort-desc` al `<th>` activo
- **Botón "Descargar Excel"** (barra de filtros) → `_dealsDownloadXlsx()`: descarga `Deals_AAAA-MM-DD.xlsx` con dos hojas, `Tabla` (`_dealsFiltered`, con el sort activo) y `ON<10MM` (`_dealsLowFiltered`) — es decir, exactamente lo que muestran ambas tablas con los filtros aplicados. Mismas 8 columnas; la moneda usa la misma etiqueta que cada tabla (`_dealsMonedaBadge` / `_dealsLowMonedaBadge`). Fecha = fecha Excel `dd/mm/yyyy`, Tasa/Margen = número `0.00%` (textos no numéricos como `"TEM 2,65%"` quedan como texto), Plazo = entero, VN = `#,##0.00`; Plazo/VN en 0 quedan vacíos (la web muestra "—"). Con autofiltro, primera fila inmovilizada y anchos ajustados. El .xlsx se arma a mano sin librerías (`_dealsXlsxRows` → `_xlsxBuild` → `_zipStore`, ZIP sin compresión). Si se agrega/quita una columna en las tablas de Deals, actualizar `_dealsXlsxRows`.

**CSS Deals**:
- `.deals-filters` — flexbox; en mobile: grid 2 columnas; 5° grupo (Emisor) y botón a ancho completo
- `.deals-summary-row` — flex-wrap de pills; gap 8px
- `.deals-summary-card` — pill: `border-radius: 20px`, `padding: 5px 13px`, flex row label+valor; variante `.total` fondo `#0F4C75`
- `.deals-table thead th` — sticky, sortable; `::after` muestra `▲` / `▼`
- `.deals-badge-usdint/usdmep/usdcable/ars/dl/uva/other` — colores por tipo de moneda
- **Mobile (≤ 600px)**: tabla → cards por fila (`display: block` en `tr/td`); `td[data-label]::before` muestra la etiqueta; `.deals-fecha` actúa de header (fondo `#F8FAFC`); `.deals-emisor` es nombre prominente

### SGR (color por vehículo: Potenciar `#166534`, Garantizar `#1D4B6E`, Integra `#6D28D9`, Bind `#B45309`, Acindar Pymes `#0F766E`)
Sección accesible desde la pestaña **SGR** en la nav.

**Selector de vehículo** (pills): Potenciar · Garantizar · Integra · Bind Garantías · Acindar Pymes · Mercado. Cada opción cambia el header (color de fondo) y el contenido de forma dinámica.

**Acindar Pymes**: vehículo agregado en mayo-26 (IRSA está por aportar). A diferencia de los otros 4 vehículos, su `Mora` en `_sgrMoraEvolucion` (chart "Mora/Garantías" individual y "Mora del Mercado SGR" en Mercado) **no** viene de una columna propia en `mora_sobre_garantias.csv` — se deriva automáticamente del ranking mensual `Total_sgr.csv` (ver función de enriquecimiento en `initSgrSection`, justo después de parsear `Total_sgr.csv`, que matchea por `_sgrDateToYYYYMM(fecha)` contra `SGR_META.acindar.totalLabel`). El resto de sus datos (Stock de Garantías, Mora por Antigüedad, Garantías por Sector, Composición por Moneda, foto KPIs) sí requieren mantenimiento manual mes a mes igual que los demás vehículos.

**Vista individual** (Potenciar / Garantizar / Integra / Bind):
- **KPI fila primaria** (`.sgr-foto-kpi-row`, `.sgr-kpi-primary`): Aporte, Posición, Weight, P&L, Mora — fuente: `foto_sgr.csv`; el frontend muestra siempre el registro más reciente por SGR (la tarjeta TIR sin benef. fue eliminada)
  - Aporte / Posición / P&L: número entero con separador de miles (`es-AR`); subtítulo "ARS MM" debajo del label
  - Weight: porcentaje a 1 decimal (e.g. `87.0%`)
  - P&L: con signo explícito `+` / `−`
  - Mora: porcentaje a 1 decimal
  - CSS: `.sgr-kpi-primary` — label 12px, valor 20px
  - Label de período `#sgr-foto-periodo-label`: muestra automáticamente "Datos al: mmm-aa" (e.g. "Datos al: mar-26") según el `Periodo` del registro elegido
- **KPI fila secundaria** (`.sgr-foto-kpi-row2`, `.sgr-kpi-secondary`): métricas de rendimiento — 4 boxes en una segunda fila debajo de la primaria
  - **Rend. Cartera** (`#sgr-foto-rend-cartera`): `Rendimiento Cartera` del CSV; porcentaje a 1 decimal; subtítulo "sin netear mora y fee"
  - **Benchmark** (`#sgr-foto-benchmark`): TTRFPD — valor **hardcodeado** en HTML (`44,2%`); no viene del CSV
  - **P&L neto c/benef** (`#sgr-foto-rend-neto`): `Rend. Neto c/benef` del CSV; en ARS MM, con signo (`fmtSign`)
  - **TIR c/benef impos.** (`#sgr-foto-tir-benef`): `TIR c/benef` del CSV; porcentaje a 1 decimal
  - CSS: `.sgr-kpi-secondary` — padding 8px 14px, border-left 2px, label 10.5px `#64748B`, valor 13px peso 600
  - Si una columna no tiene dato para ese período (e.g. filas feb-26), el JS muestra `—`
- **Mora/Garantías**: línea de evolución mensual de la SGR seleccionada (en su color) + línea dashed naranja del Promedio Mercado; fuente: `mora_sobre_garantias.csv`
- **Stock de Garantías**: barras Garantías + FDR por mes, línea Apalancamiento en eje derecho; fuente: `garantia_sgr.csv`
- **Mora por Antigüedad**: donut con distribución por tramos; fuente: `mora_antiguedad.csv`
- **Garantías por Sector**: donut con exposición sectorial; fuente: `garantias_sector_sgr.csv` (filtra sectores con `Weight = 0`)

**Vista Mercado**:
- Tendencia de mora: las 4 SGRs como líneas en sus colores + Promedio Mercado (naranja, 3px, dashed) — fuente: `mora_sobre_garantias.csv`
- Mora por plazo de garantía (barras horizontales); fuente: `plazo_mora_mercado.csv`
- Ranking de 42 SGRs por mora (barras horizontales, 20px/barra, scrolleable); vehículos IRSA resaltados en `#166534`; fuente: `Total_sgr.csv`; label de fecha en el título hardcodeado en HTML ("feb-26")
- Ranking SGRs por Fondo de Riesgo (FDR/Valor de Mercado, barras horizontales); fuente: `fondo_de_riesgo.csv` — snapshot único sin columna de fecha (se sobreescribe completo en cada actualización, no se appendea); vehículos IRSA resaltados igual que el ranking de mora
- Composición por Moneda del mercado (USD/ARS/UVA por SGR); fuente: `cartera_monedas.csv`

**Colores dinámicos**: el header de la sección cambia de gradiente al seleccionar cada vehículo. Los KPI boxes (`.sgr-kpi`) actualizan `background`, `borderColor` y `borderLeftColor` vía JS al cambiar de SGR.

**Paletas de color** (`_SGR_PALETTES`): array de 7 tonos (oscuro → claro) mapeado por color base de cada SGR; se usa para donut charts (antigüedad y sector).

**Globals de estado**:
- `_sgrGarantiasData`  — `{ csvLabel: [{fecha, garantias, fdr, apalancamiento, apalNum}] }` — ordenado por fecha
- `_sgrAntiguedadData` — `{ csvLabel: [{plazo, mora}] }`
- `_sgrSectorData`     — `{ csvLabel: [{sector, weight}] }` (sin sectores con weight=0)
- `_sgrMoraMercado`    — `[{fecha, mora}]`
- `_sgrMoraEvolucion`  — `[{fecha, potenciar, garantizar, integra, bind, acindar, promedio}]` — valores en % (e.g. 0.7 = 0.7%); `acindar` no viene del CSV, se calcula en runtime desde `_sgrTotalSgrAllData` (ver nota Acindar Pymes arriba)
- `_sgrPlazoMercado`   — `[{plazo, mora}]`
- `_sgrTotalSgr`       — `[{sgr, mora}]`
- `_sgrTotalSgrAllData` — `{ 'YYYY-MM': [{sgr, mora, rawFecha}] }` — todas las filas de `Total_sgr.csv` agrupadas por mes (clave via `_sgrDateToYYYYMM`); fuente para derivar la mora de Acindar Pymes
- `_sgrFdrData`        — `[{sgr, valor}]` parseado de `fondo_de_riesgo.csv`, para el ranking por Fondo de Riesgo
- `_sgrFotoData`       — `{ 'POTENCIAR': {periodo, aporte, posicion, weight, pnl, mora, tir, rendCartera, rendNeto, tirConBenef}, ... }` — keyed por `fotoLabel`; solo el registro más reciente por SGR (seleccionado durante el parse de `foto_sgr.csv`)
- `_sgrActiveSgr`      — key activa ('potenciar' | 'garantizar' | 'integra' | 'bind' | 'acindar' | 'mercado')

**Instancias de Chart.js**:
- `_sgrMoraChartInst`, `_sgrGarantiasChartInst`, `_sgrAntiguedadChartInst`, `_sgrSectorChartInst`
- `_sgrMktMoraChartInst`, `_sgrMktPlazoChartInst`, `_sgrMktRankChartInst`, `_sgrMktFdrChartInst`, `_sgrMktComposicionChartInst`, `_sgrMktMonedaChartInst`
- Todas se destruyen y recrean al cambiar de vehículo via `_sgrDestroy(inst)`

**Funciones principales**:
- `initSgrSection()` — carga 7 CSVs en paralelo (incluye `foto_sgr.csv`), parsea, llama `selectSgr(_sgrActiveSgr)` al terminar; se llama en init junto con los demás `initXxx()`
- `selectSgr(sgr)` — actualiza pills, header, muestra/oculta `#sgr-individual` o `#sgr-mercado`; llama al render correspondiente
- `_sgrRenderIndividual(sgr)` — actualiza KPIs y llama a los 4 renders de chart
- `_sgrRenderMercado()` — llama a los 3 renders de charts de mercado
- `_sgrParseCsv(text)` — parser CSV genérico (split por coma, sin soporte de comillas)
- `_sgrParseDMY(s)` — parsea "31/7/2025" → Date
- `_sgrMonthLabel(d)` — formatea Date → "jul-25"
- `_sgrPalette(color, n)` — retorna n colores de la paleta del SGR

**Mapeo de nombres por fuente** (definido en `SGR_META`):
- `csvLabel`: clave usada en `garantia_sgr.csv`, `mora_antiguedad.csv`, `garantias_sector_sgr.csv` (e.g. "Bind Garantias", "Acindar Pymes")
- `totalLabel`: clave usada en `Total_sgr.csv` y `fondo_de_riesgo.csv` (e.g. "GARANTIAS BIND S.G.R.", "ACINDAR PYMES S.G.R.")
- `fotoLabel`: clave usada en `foto_sgr.csv` — mayúsculas sin sufijo (e.g. "BIND", "ACINDAR")

### `foto_sgr.csv` — esquema histórico y lógica de carga

**Estructura del CSV** (columnas en orden):
```
Periodo,SGR,Aporte,Posicion,Weight,P&L,Mora,TIR,Rendimiento Cartera,Rend. Neto c/benef,TIR c/benef
```
- `Periodo`: formato `YYYY-MM` (e.g. `2026-03`) — clave de ordenamiento; ordena correctamente como string
- `SGR`: nombre en mayúsculas, sin sufijo — debe coincidir con `fotoLabel` en `SGR_META` (e.g. `POTENCIAR`, `GARANTIZAR`, `INTEGRA`, `BIND`, `ACINDAR`)
- `Aporte` / `Posicion` / `P&L`: valores enteros o decimales en ARS MM
- `Weight`: fracción decimal (e.g. `0.87398` para 87.4%)
- `Mora` / `TIR`: fracción decimal (e.g. `0.007` para 0.7%, `0.444` para 44.4%)
- `Rendimiento Cartera`: fracción decimal (e.g. `0.506` para 50.6%); puede dejarse vacío (``) en períodos sin dato
- `Rend. Neto c/benef`: número entero en ARS MM (e.g. `7744`); puede dejarse vacío (``) en períodos sin dato
- `TIR c/benef`: fracción decimal (e.g. `1.112` para 111.2%); puede dejarse vacío (``) en períodos sin dato
- No incluir fila `Total` — el JS la ignora pero es mejor no agregarla
- El orden de las filas no importa — la lógica selecciona el `Periodo` más reciente por SGR

**Lógica de selección en el parse** (`initSgrSection`):
- Por cada fila se compara `r['Periodo']` con el período ya almacenado para ese SGR
- Si el nuevo período es mayor (string), reemplaza; si es igual o menor, se ignora
- En caso de filas con mismo `SGR` y mismo `Periodo`, gana la **última** en el CSV

**Cómo agregar un nuevo mes** — simplemente agregar 4 filas al final del CSV. Las tres últimas columnas son opcionales (dejar vacías si aún no están disponibles):
```csv
2026-04,POTENCIAR,11500,15200,0.875,4100,0.006,0.451,0.510,8000,1.120
2026-04,GARANTIZAR,1500,1530,0.088,185,0.041,0.152,0.330,700,0.940
2026-04,INTEGRA,392,365,0.021,-20,0.072,-0.098,0.250,110,0.430
2026-04,BIND,275,265,0.015,48,0.025,0.210,0.370,140,0.590
```
Si las columnas de rendimiento no están disponibles aún: `2026-04,POTENCIAR,11500,15200,0.875,4100,0.006,0.451,,,`

No es necesario tocar el JS — el frontend toma el período más alto automáticamente.

**Label de período en la UI**: el elemento `#sgr-foto-periodo-label` muestra "Datos al: mmm-aa" (e.g. "Datos al: mar-26"); se actualiza solo al cambiar de SGR vía `_sgrRenderIndividual`.

**CSS**:
- `.sgr-selector`, `.sgr-pill`, `.sgr-pill.active`, `.sgr-pill-sep` — selector de vehículo
- `.sgr-chart-grid` — grid 2×2 para los 4 charts individuales
- `.sgr-chart-card` — card blanca con borde `#E2E8F0`
- `.sgr-chart-title` — label de cada chart (11.5px, uppercase)
- `.sgr-kpi` — variante del `.kpi-box` base; colores se actualizan vía JS
- `.kpi-box-sm` — modificador para la fila foto: label 11px, valor 15px, padding 10px 14px; permite caber 6 tarjetas en una fila
- `.sgr-foto-kpi-row` — contenedor de la fila primaria de KPIs (Aporte, Posición, etc.); en mobile colapsa a grid 2 columnas
- `.sgr-kpi-primary` — variante de `.sgr-kpi` para fila primaria: label 12px, valor 20px
- `.sgr-foto-kpi-row2` — contenedor de la fila secundaria (Rend. Cartera, Benchmark, etc.); en mobile colapsa a grid 2 columnas
- `.sgr-kpi-secondary` — variante de `.sgr-kpi` para fila secundaria: padding 8px 14px, border-left 2px, label 10.5px `#64748B`, valor 13px
- `.sgr-legend`, `.sgr-legend-item`, `.sgr-legend-dot` — leyenda custom de donuts
- `.sgr-mkt-grid` — grid 2 columnas para la vista Mercado
- `.sgr-rank-wrap` — contenedor scrolleable del ranking
- `nav-sep` — separador visual entre Debt Profile y SGR en la nav

**Datos no usados aún** (guardados en repo para uso futuro):
- `composicion_carteras.csv` — composición por tipo de activo por SGR

**`fondo_de_riesgo.csv`** — `SGR,Valor_Mercado`. Snapshot único (sin columna de fecha) usado para el chart "Ranking SGRs por Fondo de Riesgo" en la vista Mercado; se sobreescribe completo en cada actualización mensual (no se appendea como los demás CSVs de SGR). `SGR` debe coincidir con `totalLabel` en `SGR_META` (e.g. "GARANTIAS BIND S.G.R.").

**`cartera_monedas.csv`** — `Fecha,Moneda,Potenciar,Garantizar,Integra,BIND,ACINDAR`. Composición por moneda (USD/ARS) por SGR, usada en el chart "Composición por Moneda" de la vista Mercado. Una fila por moneda por fecha; valores son fracciones decimales por SGR (e.g. `0.29` = 29%). Columna `ACINDAR` agregada en mayo-26 cuando se incorporó ese vehículo (vale `0` en períodos anteriores a su alta).

### Padrón (color: `#334155` slate)
Sección accesible desde la pestaña **Padrón** en la nav. Muestra el listado de tenedores de IRSA/Cresud consultando en vivo la **API de Custodia BYMA** (`GET /holdings`) — a diferencia del resto del dashboard, esta tab no lee CSVs locales sino que pega a una API externa autenticada.

**Por qué hay un backend**: la API de BYMA (Custody Issuers, ver `openapi.json` en la raíz del repo y la página de docs del método) requiere un Bearer token OAuth2 (Okta, client-credentials) y es **asincrónica**: la primera solicitud dispara la tarea y devuelve un `uuid`; hay que reconsultar pasando el header `X-UUID` hasta que la tarea termine. Llamarla directo desde el JS del browser expondría el token y probablemente choque con CORS. Por eso `index.html` no habla con BYMA directamente — habla con `api/padron.js` (Vercel Serverless Function, mismo origen), que hace de proxy: obtiene el token server-side, resuelve el polling, parsea el CSV de respuesta (`;`-delimited) y devuelve JSON.

**Contrato real de BYMA** (`GET {BYMA_API_BASE}/holdings.csv/?balanceDate=YYYY-MM-DD&issuerCode=XXXX`, header `Authorization: Bearer <token>`, opcionalmente `X-UUID: <uuid>` en el reintento): asincrónica, respuesta final en **CSV** (`;`-delimited). El `openapi.json` documenta el schema de datos pero **no** el flujo async de dos solicitudes — eso solo está en la página de documentación del método, no asumir que el swagger alcanza para conocer el contrato completo de este endpoint. Rate limit documentado: 1 req/seg, 5/min, 10/hora; SLO: 1500ms, 99.97% disponibilidad. El CSV real trae más columnas que el schema JSON del `openapi.json` — en particular incluye `instrumentDescription` (nombre legible del instrumento, e.g. "ON CRESUD S.34 CL.L 10/03/29 USD", "ADR CRESUD S.A. (CRESY)"), que el swagger no documentaba; también trae `countryID`, `provinceID`, `nationality`. No asumir que el schema JSON del openapi.json es el listado completo de columnas del CSV real — verificado contra una respuesta real (2026-07-24).

**`api/padron.js`** — contrato: `GET /api/padron?issuerCode=XXXX&balanceDate=YYYY-MM-DD&uuid=(opcional)`
- Responde `{status:'pending', uuid}` si BYMA todavía no generó el reporte (no hace polling bloqueante dentro de la función, para no chocar con el timeout de la plataforma); el frontend reintenta pasando el `uuid` recibido.
- Responde `{status:'ready', columns, rows}` con el CSV ya parseado a JSON cuando está listo.
- Responde `{status:'error', message}` ante cualquier falla (token, red, parámetros faltantes, etc.).
- El token se cachea en memoria a nivel de módulo mientras la instancia serverless esté "warm" (chequea el `exp` del JWT antes de reusar); el cache es un mapa `{ [issuerCode]: {value, exp} }`, no un único token global — necesario porque IRSA y Cresud pueden tener credenciales (y por lo tanto tokens) distintas.
- **Credenciales por emisor**: IRSA y Cresud pueden ser cuentas API separadas del lado de BYMA, cada una con su propio `client_id`/`client_secret`. `_credsForIssuer(issuerCode)` busca primero `BYMA_CLIENT_ID_<ISSUERCODE>` / `BYMA_CLIENT_SECRET_<ISSUERCODE>` (ej. `BYMA_CLIENT_ID_IRSA`, `BYMA_CLIENT_ID_CRES` — el sufijo es el `issuerCode` en mayúsculas, tal cual llega por query param) y, si no están seteadas, cae a `BYMA_CLIENT_ID` / `BYMA_CLIENT_SECRET` genéricas. Esto permite usar un solo par de credenciales (como hasta ahora) o credenciales separadas por emisor sin tocar código — solo cargando las env vars específicas en Vercel.
- **Env vars requeridas en el dashboard de Cloudflare Pages** (no se commitean al repo): `BYMA_OKTA_TOKEN_URL` (`https://apigw.byma.com.ar/oauth/token/`), `BYMA_SCOPE` (`custodyissuers.read`), `BYMA_API_BASE` (`https://apigw.byma.com.ar/custody-issuers/v1` — producción, confirmado), compartidas entre ambos emisores. Credenciales: `BYMA_CLIENT_ID` / `BYMA_CLIENT_SECRET` (genéricas, usadas si no hay una específica por emisor) y opcionalmente `BYMA_CLIENT_ID_IRSA` / `BYMA_CLIENT_SECRET_IRSA` y `BYMA_CLIENT_ID_CRES` / `BYMA_CLIENT_SECRET_CRES` para cuentas separadas por emisor.

**Frontend** (`index.html`):
- Selector de emisor (pills IRSA/Cresud, mismo patrón visual que `.sgr-pill`), input de Fecha, input de Issuer Code (editable — ver nota de pendientes abajo) y botón "Consultar". La consulta es **on-demand** (no se dispara sola al cargar la página como el resto de las tabs), porque pega a una API externa con latencia.
- `PADRON_ISSUERS` — objeto `{irsa: 'IRSA', cresud: 'CRES'}` en el JS — `issuerCode` confirmados por el usuario (2026-07-21). El input de Issuer Code sigue editable a mano por si hace falta probar otro valor.
- `consultarPadron()` → `_padronFetch(fecha, issuerCode, uuid, attempt)` — hace polling recursivo cada 15s contra `/api/padron`, hasta 24 intentos (~6 min), mostrando el estado en `#padron-status`.
  - **Por qué 15s y no menos** (bug real, diagnosticado 2026-08-03): cada poll con `uuid` re-consulta a BYMA directamente — `api/padron.js` no cachea el estado "pending", así que es una llamada real a BYMA en cada intento. BYMA documenta rate limit `1 req/seg, 5/min, 10/hora`. El padrón creció mucho (∼85.000 tenedores, ∼55MB de respuesta para Cresud a la fecha del diagnóstico) y el reporte puede tardar varios minutos en estar listo; con el intervalo viejo de 3s (20 req/min) se pisaba el límite de BYMA repetidas veces por consulta, y las consultas quedaban colgadas en "Procesando" indefinidamente en vez de resolverse — confirmado reproduciendo el polling contra el endpoint real (`caidas-de-deudas.vercel.app/api/padron`): llamadas sueltas con `uuid` tardaban >25s sin responder nada, mientras que dándoles más margen (65s) sí devolvían el JSON completo. 15s entre polls = 4/min, dentro del límite documentado.
  - Una vez que el reporte está listo, la respuesta en sí (fetch + parseo CSV→JSON del lado del proxy + transferencia) puede tardar 40-90s por el tamaño — no hay timeout explícito en el `fetch()` del frontend para ese caso, así que simplemente espera; el texto "Procesando…" no cambia durante esa espera puntual porque el poll todavía no resolvió.
  - El padrón corre en Vercel (`api/padron.js`, `vercel.json` con `maxDuration=300`); el proxy de Cloudflare (`functions/api/padron.js`) reenvía el body en streaming sin cargarlo en memoria (límite de 128MB del isolate), y el tiempo de espera de red no cuenta como CPU.
  - **Tamaño de la respuesta JSON vs. el CSV crudo** (verificado 2026-08-04): `/api/padron` devuelve JSON con los 27 nombres de columna repetidos en cada fila, así que pesa ~3,4x más que el CSV `;`-delimitado equivalente (Cresud: CSV crudo reconstruido ≈17,2MB vs. JSON real 59,3MB, para las mismas 84.977 filas). El botón "Descargar CSV" del dashboard (`_padronDownloadCsv()`) y el CSV que guarda `descargar_padron_semanal.ps1` **no** tienen este overhead — son texto delimitado con el header una sola vez, del mismo orden de magnitud que el CSV crudo de BYMA (más un puñado de columnas propias que agrega el dashboard: `Holding ajustado (propio)`, `Clasificación (propia)`). El tamaño grande del JSON es solo el formato de transporte interno entre el proxy y el navegador, nunca lo que termina en un archivo descargado.
- `_padronRenderTable()` / `_padronRenderSummary()` / `_padronSortBy(col)` / `_padronFilter(text)` — reusan las clases CSS `.deals-table` / `.deals-summary-card` (mismo look que la tabla de Deals); el filtro de texto y el sort son client-side sobre los datos ya traídos, sin re-llamar la API.
- `_padronVisibleRows()` — helper compartido que aplica filtro de texto + sort activo sobre `_padronRows`; usado tanto por `_padronRenderTable()` como por la exportación. El sort numérico se decide dinámicamente vía `PADRON_COLS.find(c => c.key === col).numeric` (no hardcodeado a una sola columna).
- **`PADRON_COLS`** — array único (fuente de verdad) que define todas las columnas mostradas: `{ key, label, numeric?, cls? }`. Usado tanto para generar el `<thead>` dinámicamente (`_padronRenderHeader()`, ya no hardcodeado en el HTML — `#padron-thead` arranca vacío) como para renderizar `<tbody>` y para la exportación CSV/Excel. Cubre las ~22 columnas del diccionario oficial de BYMA (incluye los 3 campos `filler1/2/3`, reservados por BYMA y normalmente vacíos, agregados para que la exportación sea 100% fiel al contrato documentado) más 4 campos reales que aparecen en el CSV mientras el `openapi.json`/diccionario no los documenta: `instrumentDescription`, `countryID`, `provinceID`, `nationality`. También incluye la columna propia `clasificacionPropia` (ver abajo), ubicada justo después de `investorName`.

**Clasificación propia por tenedor** (`Padron/mapeo_clasificacion.csv`): además de los campos que devuelve BYMA, el dashboard clasifica cada tenedor con una taxonomía propia (Alyc, Aseguradora, Banco, Caja, Corporativo, ETF, FCI, Propio, SGR, TTRFP) para poder ver rápidamente qué tipo de sector concentra la deuda. La fuente es `Mappeo.xlsx` (hoja "Personas Jurídicas", columnas `SOCIEDAD` / `Clasificacion`) provista por el usuario — se deduplicó a `Padron/mapeo_clasificacion.csv` (`Nombre_Cuenta,Clasificacion`, nombres normalizados a mayúsculas sin espacios repetidos). El Excel original traía ~9010 filas con solo 3656 `SOCIEDAD` únicas y 62 con clasificación inconsistente entre filas repetidas; al deduplicar se priorizó la clasificación más específica sobre `Corporativo` (que actúa como default genérico del sistema fuente de BYMA/Caja de Valores, no como una clasificación real).
- `initPadronMapeo()` — carga `Padron/mapeo_clasificacion.csv` una sola vez al iniciar la página (junto a los demás `initXxx()`) y llena el global `_padronMapeo` (`{ NOMBRE_NORMALIZADO: Clasificacion }`)
- `_padronNormName(s)` — normaliza un nombre (`NFD` + saca acentos, colapsa espacios, trim, uppercase) para el match; se usa tanto al cargar el mapeo como al enriquecer `_padronRows` y al evaluar las reglas heurísticas de abajo
- En `_padronFetch()`, después de recibir `data.rows`, cada fila se enriquece con `r.clasificacionPropia = _padronMapeo[norm(investorName)] || _padronMapeo[norm(accountName)] || _padronHeuristicClasificar(investorType, investorName, accountName) || 'Sin Clasificar'` — primero intenta el match exacto (curado, `Padron/mapeo_clasificacion.csv`) por tenedor y después por cuenta; si no matchea, cae al clasificador heurístico; solo si ninguno de los dos resuelve algo queda "Sin Clasificar"
- **Actualizar el mapeo exacto**: para casos puntuales que la heurística clasifique mal, agregar la fila correspondiente a `Padron/mapeo_clasificacion.csv` (`Nombre_Cuenta` en mayúsculas tal cual aparece en `investorName`, `Clasificacion`) y hacer commit — el match exacto siempre gana sobre la heurística, así que sirve como lista de excepciones/overrides — no requiere tocar `index.html`

**Clasificador heurístico** (`PADRON_CLASIF_RULES` + `_padronHeuristicClasificar(investorType, investorName, accountName)`): fallback basado en reglas para que casi ningún tenedor quede "Sin Clasificar" cuando no está en el CSV curado. Cada regla evalúa el `investorName` y el `accountName` (columna de BYMA con el nombre de la cuenta, siempre presente; suele ser más específica que el tenedor). Lógica:
1. Si `investorType === 'F'` → `"Persona Física"`, sin mirar nombres.
2. Si no, se evalúa en orden contra `PADRON_CLASIF_RULES` — gana la primera regla que matchea en el tenedor o en la cuenta (`acc: null` = esa regla solo mira el tenedor):
   - `EUROCLEAR` / `CLEARSTREAM` / `GOLDMAN SACHS CLEARANCE` → `"Euroclear"` (solo tenedor)
   - `IRSA` / `CRESUD` → `"Propio"` (solo tenedor); `TORONTO TRUST` → `"TTRFP"` (solo tenedor); `ETF` → `"ETF"` (solo tenedor)
   - `SGR` / `S.G.R` → `"SGR"`
   - **FCI**: tenedor con `BVSA` / `BCSA` / `FCI` / `FONDOS COM DE INV` / `SOC DEP`; cuenta además con `SD` / `SDEP` / `SUPERFONDO` / `ACPIC` / `CPIC` (los fondos figuran bajo el banco depositario, p.ej. tenedor "BANCO DE VALORES SA - SOC DEP FCI", cuenta "BVSA SD … FCI")
   - `ALYC` / `COLLAT` (cuentas de garantía de BYMA: "COLLAT.<alyc> ALYC") / `SOCIEDAD DE BOLSA` / `BURSATIL(ES)` / `SECURITIES` / `A3 MERCADOS` / `MERCADO ARGENTINO DE VALORES` / etc. → `"Alyc"`
   - `CAJA` (salvo "CAJA DE SEGUROS") / `SINDICATO` / `PREVISION` / `JUBILA` / `OBRA SOCIAL` → `"Caja"` — antes de Aseguradora porque dicen "CAJA DE SEG. SOCIAL"
   - `ASEGURADORA` / `SEGURO(S)` / `SEG` / `CIA … SEG` / `RETIRO` / `ASSURANCES` / `AFIANZADORA` → `"Aseguradora"`
   - `MUTUAL` / `COLEGIO` / `FUNDACION` / `COOP(ERATIVA)` / `UNION DE|DEL|CIVIL` / `UNIVERSIDAD` / `CONSEJO` / `CONFEDERACION` / `CENTRO DE EMPLEADOS` / `FONDO FIDUCIARIO` → `"Caja"` (entidades sin fines de lucro / gremiales / educativas)
   - `BANCO` / `BCO` / `BANK` → `"Banco"`
   - `SA` / `SRL` / `SAIC` / `SCA` / `SOCIEDAD ANONIMA` / `SOCIEDAD DE RESPONSABILIDAD LIMITADA` → `"Corporativo"` (fallback genérico de forma societaria)
3. Si `investorType === 'J'` y ningún patrón matcheó → `"Corporativo"` como bucket genérico final.
4. Si no matcheó nada y `investorType` no es ni `F` ni `J` → devuelve `null`, y el llamador cae a `"Sin Clasificar"`.

**Orden completo de resolución** (en `_padronFetch`): mapeo exacto por `investorName` → mapeo exacto por `accountName` → heurística (`investorName` + `accountName`) → `"Sin Clasificar"`.

**Drilldown del donut de Clasificación (propia)** (`_padronShowClasifTop20`): al clickear una porción o su leyenda se abre un modal con el Top 20 **cuentas** de esa categoría, agrupadas por `accountName` (fallback `investorName`) y sumando todas las ONs de la cuenta; columnas Cuenta · Holding (crudo de BYMA) · Valor Residual (= Holding ajustado por outstanding). Se agrupa por cuenta y no por tenedor porque el tenedor suele ser el custodio (BYMA ARGSERVLIQ, bancos depositarios de FCI). El filtro de texto de la tabla también busca por `accountName`.

**Validación** (2026-11-05, padrón Cresud + IRSA del 30/10, ONs, personas no físicas): contra el mapeo curado como verdad, la heurística solo con `investorName` acertaba 91,6% de los pares tenedor/cuenta (55% ponderado por holding); con `accountName` y las reglas nuevas acierta 96,9% (91% por holding). Los errores que quedan son inconsistencias del propio mapeo curado (p.ej. fondos bajo "BANCO PATAGONIA S.A.") y los resuelve el match exacto.

**Por qué el orden importa**: el patrón `Corporativo` (paso 2, al final) es intencionalmente el último — una aseguradora, un banco o una SGR casi siempre también tienen "S.A." en la razón social, así que si el fallback genérico corriera primero, todo terminaría clasificado como Corporativo y las categorías específicas nunca se alcanzarían. FCI va antes que Banco porque los fondos figuran bajo el banco depositario.

- **Cap de filas en tabla** (`PADRON_TABLE_ROW_CAP = 200`): `_padronRenderTable()` solo renderiza las primeras 200 filas de `_padronVisibleRows()` (performance — algunos padrones traen miles de tenedores y romper todo el DOM los vuelve pesado); si hay más, se muestra una nota debajo de la tabla (`#padron-truncate-note`) indicando cuántas hay en total y sugiriendo usar los botones de descarga. **La exportación (CSV/Excel) no tiene este cap** — exporta siempre el listado completo filtrado/ordenado, no solo las 200 visibles.
- Tabla con `min-width: 2400px` (hay ~27 columnas) dentro de `.deals-table-wrap` (`overflow-x: auto`) — scroll horizontal esperado.
- **Ajuste por outstanding (`PADRON_OUTSTANDING_ADJUST`)**: el `holding` que devuelve BYMA es tenencia sobre el **VN original emitido**, no sobre el saldo residual — para ONs que ya amortizaron parcialmente eso sobreestima la exposición real. `_padronAdjHolding(r)` multiplica `parseFloat(r.holding)` por el factor de outstanding vigente de la ON (matcheado contra `r.instrumentDescription` vía regex `\bCL\.?\s*(<número>|<romano>)\b`); el `instrumentDescription` real de BYMA numera la clase en arábigo, no romano (confirmado: `"ON CRESUD CL. 40 VTO21/12/26 U$S CG"` para la ON Clase XL) — el patrón acepta ambas formas por robustez. Factores actuales: Cresud Clase XL (`CL. 40`) `0.340`, IRSA Clase XIV (`CL. 14`) `0.475`. Al agregar una ON nueva que amortice, sumar una entrada a `PADRON_OUTSTANDING_ADJUST` con su patrón y factor de outstanding actualizado.
  - **Columna `Holding` (`PADRON_COLS`)**: dato crudo tal cual lo entrega BYMA, sin ajustar — igual en tabla de detalle y exportación CSV/Excel.
  - **Columna `Holding ajustado (propio)`** (`holdingAjustadoPropio`, calculada en `_padronFetch` como `_padronAdjHolding(r)` y guardada en cada fila de `_padronRows`): dato con el ajuste por outstanding aplicado, fila por fila. Aparece en la tabla de detalle y en la exportación CSV/Excel junto a `Holding`, para que se pueda auditar el ajuste caso por caso.
  - Toda agregación de las cards "Resumen por Instrumento" y "Clasificación (propia)" (`_padronRenderSummary`, `_padronRenderInstrumentSummary`, `_padronGroupByClasif`) usa `_padronAdjHolding(r)` (holding ajustado), nunca el `holding` crudo.
- **Botones "Descargar CSV" / "Descargar Excel"** (junto a "Consultar"): exportan `_padronVisibleRows()` (respeta filtro de búsqueda y sort activos) con **todas** las columnas de `PADRON_COLS`, no solo las visibles en pantalla. `_padronDownloadCsv()` genera un `.csv` con BOM UTF-8 (para que Excel muestre bien tildes/ñ) y escapado de comas/comillas. `_padronDownloadExcel()` genera un `.xls` compatible con Excel armando una tabla HTML con `<meta charset="UTF-8">` y sirviéndola con MIME `application/vnd.ms-excel` — no es un binario `.xlsx` real (no se agregó ninguna librería tipo SheetJS, siguiendo la convención del proyecto de cero dependencias de build), pero Excel lo abre nativamente como planilla. Nombre de archivo: `padron_{issuerCode}_{fecha}.{csv|xls}`.

**Distribución Local / Exterior** (card arriba de "Resumen por Instrumento"): tabla con una fila por emisor (Cresud, IRSA) y columnas Emitido / Exterior / Local.
- `PADRON_EMITIDO` — `{ IRSA: 668194581, CRES: 372483542 }` — stock total emitido en circulación por emisor; valor fijo hardcodeado (no viene de ningún CSV), actualizar a mano cuando cambie el stock de deuda.
- `Local` = Holding de ONs del padrón consultado (`_padronAdjHolding(r)` sumado sobre las filas cuyo `instrumentDescription` empieza con `"ON "`, ajustado por outstanding) **menos** lo clasificado como `Euroclear` en `clasificacionPropia` (ver mapeo Euroclear arriba: EUROCLEAR BANK SANV, CLEARSTREAM BANKING, GOLDMAN SACHS CLEARANCE).
  - **Importante**: el padrón de BYMA trae, bajo el mismo `issuerCode`, tenencia de ONs mezclada con tenencia accionaria (`"... ORD. 1 VOTO ESCRITURAL"`) y ADR (`"ADR CRESUD S.A. (CRESY)"`) — el `holding` de estas filas es cantidad de acciones, no USD, y sumarlas junto con los bonos rompe la cuenta por completo (verificado 2026-08-03: total sin filtrar daba ~1.107M vs. `Emitido` real de 372.483.542 para Cresud). Por eso `_padronUpdateLocalExterior` filtra explícitamente a filas `instrumentDescription` que empiezan con `"ON "` antes de sumar.
- `Exterior` = `Emitido − Local`. Cierra siempre exacto contra `Emitido` por construcción (no es una suma independiente). Verificado 2026-08-03 contra una respuesta real de BYMA (Cresud, balanceDate 2026-07-29): holding de ONs ajustado por outstanding = 372.491.542 vs. `Emitido` hardcodeado 372.483.542 (diff ~8.000, 0.002% — redondeo esperable, no bug).
- Cada consulta (`consultarPadron()`) solo trae datos de **un** emisor a la vez — `_padronUpdateLocalExterior(issuerCode)` recalcula y persiste la fila de ese emisor en `_padronLocalExteriorByIssuer` (global de sesión); la fila del otro emisor conserva el último valor consultado (o `—` si nunca se consultó en la sesión). No hace falta consultar ambos emisores para ver la tabla completa, pero las dos filas no necesariamente reflejan la misma fecha de balance si se consultaron en momentos distintos.
- `_padronRenderLocalExterior()` — pinta las dos filas; se llama tanto al terminar `_padronFetch()` como una vez al cargar la página (con ambas filas en `—`).

**Diagnóstico 2026-07-21 → resuelto 2026-07-24 (Cresud) → resuelto 2026-08-03 (IRSA)**: se probó el endpoint real contra producción con credenciales válidas (token OAuth se obtiene correctamente, 401 sin token confirma que la capa de auth funciona) pero `GET /holdings.csv/` devolvía `500 {"type":"unexpected-error"}` con cualquier valor de `issuerCode`. Se escaló a soporte de BYMA; confirmaron que era falta de entitlement/whitelist del `client_id` para el recurso `/holdings` — habilitaron el acceso para `issuerCode=CRES` (Cresud) el 2026-07-24 y se verificó con una consulta real end-to-end (token → 202 con `uuid` → polling con `X-UUID` → CSV final con filas de tenedores reales). `IRSA` quedó habilitado después y se confirmó funcionando end-to-end el 2026-08-03 (177.992 filas de tenedores reales, balanceDate 2026-07-31). **Ambos `issuerCode` (`IRSA` y `CRES`) están confirmados funcionando en producción.** Si alguno vuelve a dar 500, repetir el mismo pedido de whitelist a BYMA para ese código.

### Automatización de descarga del padrón (`Padron/descargar_padron_semanal.ps1`)

Script PowerShell que llama a `/api/padron` (el mismo endpoint que usa el frontend) y guarda el CSV crudo de BYMA en una carpeta de red, sin intervención manual. Corre vía **Task Scheduler local** (no GitHub Actions, porque la carpeta destino es una unidad de red `T:\` accesible solo desde dentro de la red corporativa — GitHub Actions no tiene forma de llegar a esa ruta).

**Destino**: `T:\Finanzas\TODOS\Mercado de Capitales\04 - Reportes MC\Tenedores ONs\BASE CAJA\Padron\` — subcarpetas `IRSA\` y `Cresud\` (mapeo `$SubcarpetaPorIssuer` en el script: `IRSA`→`IRSA`, `CRES`→`Cresud`).

**Modos de uso**:
- `-IssuerCode IRSA` / `-IssuerCode CRES` — corre un solo emisor (proceso independiente; si uno falla no afecta al otro). Sin este parámetro corre ambos secuencialmente (uso manual).
- `-BalanceDateOverride "YYYY-MM-DD"` — fuerza una fecha de balance específica (pruebas).
- `-Mensual` — activa el modo de cierre de mes (ver abajo).

**Archivo generado**: `Padron_{subcarpeta}_{balanceDate}.csv` (semanal) o `Padron_{subcarpeta}_{balanceDate}_CierreMes.csv` (mensual) — mismo formato `;`-delimited que devuelve BYMA, sin ningún procesamiento adicional (sin ajuste de outstanding ni clasificación propia — eso es exclusivo del frontend).

**Polling**: igual que `_padronFetch` del frontend — primera request sin `uuid`, reintentos con `X-UUID` hasta `status:'ready'`. `TimeoutSec 150` por request (el segundo call, el que ya trae `X-UUID`, puede tardar 50-90s reales en responder — con timeouts más cortos el script tira falsos positivos de "colgado"). Hasta 24 intentos x 15s de espera entre polls (~360s de margen total) — mismo motivo que en el frontend: 15s respeta el rate limit documentado de BYMA (5/min); el intervalo viejo de 3s (80 intentos) violaba ese límite y podía colgar el polling sin resolver, ver nota en la sección "Padrón — JS" arriba. Los timeouts de red a nivel request individual no abortan el emisor — se loguean como aviso y se reintenta.

**Log**: `Padron/descargar_padron_semanal[_<IssuerCode>][_Mensual].log` — un archivo por combinación de emisor/modo para que las corridas en paralelo no escriban al mismo archivo a la vez.

#### Job semanal (lunes 11:00)

- Tareas de Task Scheduler: **"Descarga Padron IRSA"** y **"Descarga Padron Cresud"**, ambas `WEEKLY /D MON /ST 11:00`, cada una invoca el script con su `-IssuerCode` respectivo.
- `balanceDate` = hoy − 3 días calendario → si corre un lunes, pide el viernes previo (BYMA no tiene el cierre del propio lunes listo a las 11am).

#### Job mensual — cierre de mes (`-Mensual`)

- Tareas de Task Scheduler: **"Descarga Padron Mensual IRSA"** y **"Descarga Padron Mensual Cresud"**, `DAILY /MO 1 /ST 11:00` — corren **todos los días**, no solo a fin de mes.
- Por qué es un trigger diario: `schtasks` en este Windows no acepta una lista de días específicos para triggers `MONTHLY` (`/D 1,2,3...` da error `valor incorrecto para la opción /D`), así que en vez de intentar acotar el trigger, el script mismo decide si corresponde actuar ese día.
- Lógica interna (`Get-LastBusinessDayOfMonth` + `Add-BusinessDays`): calcula el último día hábil (lun-vie, sin calendario de feriados) del mes recién cerrado, le suma 3 días hábiles, y solo si "hoy" coincide con esa fecha llama a la API — el resto de los días loguea `"no es el dia de corrida"` y termina sin red. El delay de 3 días hábiles es a propósito: el cierre de mes de BYMA no está disponible el mismo día ni al día siguiente.
- Ejemplo: el cierre de julio 2026 (último hábil = viernes 31/07) se descarga el miércoles 05/08/2026 (3er día hábil después).
- No contempla feriados bursátiles (mismo alcance limitado que el resto del sistema — ver "Año fiscal" y otras convenciones de este documento) — si un feriado corre el cálculo, ajustar manualmente ese mes con `-BalanceDateOverride`.

**Firewall / bot protection**: en Vercel hacía falta una Custom Rule de Bypass para `/api/`. En Cloudflare Pages no hay Attack Challenge por defecto, pero si se activa "Bot Fight Mode" o "Under Attack Mode" en el dominio, hay que excluir `/api/*` (WAF → Custom rules → Skip) para que este script (PowerShell, sin JS) pueda llamar a `/api/login` y `/api/padron`. El bypass solo evita el challenge; `/api/padron` sigue exigiendo cookie de sesión válida.

**Requisito de credenciales del script**: desde que se agregó el login real, este script necesita autenticarse igual que un browser antes de poder pegarle a `/api/padron` — ver `Get-DashboardSession` en el script y la sección "Autenticación" abajo para cómo configurar `Padron\padron_auth.local.ps1` (gitignoreado) o las variables de entorno `PADRON_AUTH_USER` / `PADRON_AUTH_PASSWORD` en la máquina que corre Task Scheduler.

**Requisito de la máquina**: la tarea corre en la PC del usuario (no hay servidor dedicado) — necesita estar prendida y con sesión iniciada a las 11:00 los días que corresponda para que Task Scheduler la ejecute.

### Autenticación (login real, server-side)

El dashboard antes tenía un login puramente cosmético: un overlay de JS que solo escondía el `<div>` del contenido en el browser, mientras `index.html` y todos los CSVs seguían siendo archivos estáticos servidos sin ningún control de acceso real (cualquiera con la URL directa los podía pedir). Se reemplazó por autenticación real a nivel de servidor:

- **`functions/_middleware.js`** — middleware de Cloudflare Pages Functions. Corre antes de servir *cualquier* archivo estático (`index.html`, los CSV de `IRSA/`, `Cresud/`, `SGR/`, `Padron/mapeo_clasificacion.csv`, etc.) y antes de invocar *cualquier* función en `/api/*`. Sin una cookie `auth` válida, no se llega a nada de eso — a diferencia del login viejo. Deja pasar sin auth únicamente `/login` (Pages sirve `login.html` como `/login`), `/login.html`, `/api/login` y `/api/logout` (`PUBLIC_PATHS`). Si el path pedido empieza con `/api/` y no hay sesión válida, responde `401` JSON en vez de redirigir (para no romper `fetch()` del frontend).
- **`api/login.js`** — recibe `{ user, password }` por `POST`, valida contra `AUTH_USER` / `AUTH_PASSWORD_HASH` (usuario único, hash PBKDF2-HMAC-SHA256 con 210.000 iteraciones, formato `saltHex:hashHex` — elegido en vez de scrypt/bcrypt porque se genera con PowerShell puro, sin instalar Node localmente; ver comentario en el archivo para el comando exacto). Si es válido, emite la cookie `auth` (`HttpOnly; Secure; SameSite=Lax`, 7 días) firmada con HMAC-SHA256 (`SESSION_SECRET`) sobre `${AUTH_USER}.${expiry}`.
- **`api/logout.js`** — limpia la cookie (`Max-Age=0`).
- **`login.html`** — página de login standalone (mismo estilo visual que tenía el overlay viejo, CSS inline, sin dependencias externas salvo Google Fonts). Postea a `/api/login`; si hay `?next=/ruta` en la URL y es una ruta relativa propia (protección anti open-redirect), redirige ahí tras loguear.
- La cookie se firma en `api/login.js` (Node runtime, módulo `crypto` de Node) y se verifica en `middleware.js` (Edge runtime, Web Crypto `crypto.subtle`) — es la misma lógica HMAC-SHA256 duplicada en los dos runtimes porque el Edge Runtime no tiene acceso al módulo `crypto` de Node.

**Env vars requeridas en Cloudflare** (Pages → Settings → Variables and Secrets, como Secrets, no commitear): `AUTH_USER` (usuario único), `AUTH_PASSWORD_HASH` (formato `saltHex:hashHex`, generado localmente — ver comentario en `functions/api/login.js`; **PBKDF2 de 10.000 iteraciones sobre `AUTH_PEPPER:contraseña`**, liviano para entrar en los 10 ms de CPU del plan gratis de Workers; un hash de la época Vercel no sirve), `AUTH_PEPPER` (secreto solo de este login), `SESSION_SECRET` (string random largo, ej. `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"`).

**Scripts no-browser que pegan a `/api/padron`** (`Padron/descargar_padron_semanal.ps1`): ya no alcanza con el bypass del Firewall — ahora también necesitan loguearse. El script hace `POST /api/login` con `-SessionVariable` y reusa esa cookie (`-WebSession`) en los requests a `/api/padron`. Las credenciales se leen de `Padron/padron_auth.local.ps1` (gitignoreado, define `$PadronAuthUser` / `$PadronAuthPassword`) o, si no existe ese archivo, de las variables de entorno `PADRON_AUTH_USER` / `PADRON_AUTH_PASSWORD` en la máquina que corre Task Scheduler.

**Cambiar la contraseña**: generar un hash nuevo con el comando del comentario en `functions/api/login.js`, actualizar `AUTH_PASSWORD_HASH` en Cloudflare, y actualizar `padron_auth.local.ps1` (o la env var de la máquina) para que el script de descarga del padrón siga pudiendo loguearse.

## Qué es dinámico vs hardcodeado

| Componente | Fuente |
|---|---|
| Maturity wall IRSA (barras + tooltips) | `irsa_deuda.csv` — dinámico |
| Maturity wall Cresud (barras + tooltips) | `cresud_deuda.csv` — dinámico |
| KPI boxes (tasa y vida prom. ponderada) | Dinámico desde CSV; se recalcula con descubiertos |
| Pie charts de moneda | Dinámico desde CSV; se recalcula con descubiertos |
| Timeline IRSA (capital) | `irsa_deuda.csv` — dinámico |
| Timeline IRSA (capital + intereses) | `irsa_deuda_total.csv` — dinámico |
| Timeline Cresud (capital) | `cresud_deuda.csv` — dinámico |
| Timeline Cresud (capital + intereses) | `cresud_completo.csv` + `cresud_deuda.csv` (banking) — dinámico |
| Tabla detalle IRSA | `irsa_deuda.csv` — **completamente dinámico** via `_renderIrsaTableBase()`; agregar ON al CSV actualiza la tabla automáticamente |
| Tabla detalle Cresud | `cresud_deuda.csv` — **completamente dinámico** via `_renderCresudTableBase()`; agregar ON al CSV actualiza la tabla automáticamente |
| Columna Call Option (ambas tablas) | `IRSA/irsa_call_data.csv` + `IRSA/irsa_call_schedule.csv` (IRSA); `Cresud/cresud_call_data.csv` + `Cresud/cresud_call_schedule.csv` (Cresud) — dinámico via `_loadCallData()` |
| Card "ONs Calleadas" (debajo de tabla de detalle) | `IRSA/irsa_calls_ejecutados.csv` + `Cresud/cresud_calls_ejecutados.csv` — dinámico via `_loadCalledOns()`; oculto si no hay filas |
| SGR — Stock de Garantías chart | `garantia_sgr.csv` — dinámico |
| SGR — Mora/Garantías chart (individual) | `mora_sobre_garantias.csv` — dinámico |
| SGR — Mora por Antigüedad donut | `mora_antiguedad.csv` — dinámico |
| SGR — Garantías por Sector donut | `garantias_sector_sgr.csv` — dinámico |
| SGR — Mercado: tendencia mora (4 SGRs + Promedio) | `mora_sobre_garantias.csv` — dinámico |
| SGR — Mercado: mora por plazo | `plazo_mora_mercado.csv` — dinámico |
| SGR — Mercado: ranking SGRs | `Total_sgr.csv` — dinámico |
| SGR — KPI foto (Aporte, Posición, Weight, P&L, Mora) | `foto_sgr.csv` — dinámico; histórico multi-período; siempre muestra el mes más reciente por SGR |
| Deals — tabla de emisiones (filas, filtros, subtotales) | `emisiones_obligaciones_negociables.csv` — dinámico |
| Deals — Curvas ONs: scatter Ley Arg + scatter Ley NY + tabla | `curvas_on.csv` — dinámico; generado por `scraper_curvas.py` (fuente BYMA Educa) |
| Deals — Propias: evolución Precio + YTM por instrumento | `curvas_propias_historico.csv` — dinámico; appendeado diario por `scraper_curvas.py` |
| Padrón — tabla de tenedores | API de Custodia BYMA vía `api/padron.js` — dinámico, consulta on-demand (no carga sola al iniciar la página) |
| Padrón — columna Clasificación (propia) | `Padron/mapeo_clasificacion.csv` (match exacto) + `PADRON_CLASIF_RULES` (heurística de fallback) — dinámico |

## Diseño responsive (mobile + desktop)

El dashboard **debe verse bien tanto en desktop como en mobile** (celulares y tablets). Los jefes del equipo lo consultan desde el celular.

### Breakpoints
- **≤ 900px (tablet)**: grids colapsan a 1 columna; tablas con scroll horizontal; padding reducido
- **≤ 600px (phone)**: layout completamente simplificado — nav condensado, fuentes y padding reducidos, charts más bajos, KPI boxes apilados verticalmente, pie chart apilado, modal en columna

### Reglas CSS clave
- `.mat-table`: `display: block; overflow-x: auto; -webkit-overflow-scrolling: touch` — permite scroll horizontal en tablas largas sin cambiar el HTML
- `.kpi-row`: clase en el contenedor `div` de los KPI boxes (IRSA y Cresud) — aplica `flex-direction: column` en mobile. **Importante**: el div tiene `style="display:flex"` inline, por lo que la clase es necesaria para poder sobrescribir `flex-direction` via media query (no se puede hacer solo con clase si el inline style lo pisa)
- `.chart-wrap`: forzado a `height: 200px !important` en mobile para no ocupar demasiado espacio vertical
- `.currency-row`: pasa de horizontal a `flex-direction: column` en mobile, apilando el pie chart arriba y la leyenda abajo
- `.grid-2`, `.grid-40-60`, `.grid-35-65`: colapsan a `1fr` en tablet via `grid-template-columns: 1fr !important`

### Elementos ocultos en mobile
- `.header-title` (≤ 900px): texto largo del header
- `.nav-logo` (≤ 600px): logo en la barra de navegación (elemento eliminado del HTML; clase CSS sigue definida)
- `.header-ir` (≤ 600px): texto "Investor Relations" del header
- Columnas **Outstanding** (col 7) y **Año Fiscal** (col 8) de `.mat-table` (≤ 600px): ocultadas con `display: none` via `nth-child(7/8)` en `thead th`, `tbody td` y `tfoot td`
- `thead` de `.deals-table` (≤ 600px): oculto; reemplazado por `data-label` en cada `td`

### Lo que NO debe cambiar en mobile
- Las timelines de cashflows se mantienen horizontales con scroll (no se rediseñan para mobile)
- Los Chart.js bars siguen siendo responsivos (Chart.js lo maneja solo con `maintainAspectRatio: false`)
- Los popovers de Call Option se posicionan con `position: fixed` — funcionan en mobile pero pueden no ser ideales en pantallas muy chicas

## Workflow de scrapers — dos operadores

El repo tiene dos scrapers con operadores distintos:
- **`scraper_curvas.py`** (curvas ONs, BYMA Educa): corre vía GitHub Actions automáticamente (lun-vie 10am ART), y también puede correrse manualmente con `python scraper_curvas.py`.
- **`StoneX/actualizar_deals.py`** (emisiones de ONs): lo corre un compañero de trabajo desde su propio directorio local (Windows + Outlook). No tiene GitHub Actions — es manual, semanal.

**Git pull antes de push en `actualizar_deals.py`**: el script hace `git pull --rebase origin main` antes de `git push`. Esto es necesario porque cuando el compañero corre el script, el repo local puede estar detrás de `origin/main` (e.g., commits del scraper de curvas o commits manuales pusheados en el ínterin). Sin el pull, el push falla con "non-fast-forward" silenciosamente.

## Notas importantes
- **Hosting dividido (desde 2026-11-14)**: el dashboard (HTML, CSVs, login) se sirve desde **Cloudflare Pages** (`functions/` + `_headers`, sin build step, output = raíz). **Vercel queda solo como backend del Padrón**: `api/padron.js` (con las credenciales BYMA), protegido por `middleware.js`/`vercel.json`. `functions/api/padron.js` en Cloudflare es un **proxy** hacia Vercel (env `PADRON_UPSTREAM`): reenvía la consulta firmando una cookie `auth` de 5 min con `SESSION_SECRET`/`AUTH_USER`, que **deben ser iguales en Cloudflare y en Vercel**. El frontend y `Padron/descargar_padron_semanal.ps1` hablan solo con Cloudflare. `api/login.js`, `api/logout.js` y los HTML/CSV que Vercel también sirve ya no se usan. Ambas plataformas redespliegan en cada push a `main` y cada una ignora los archivos de la otra. Al migrar el padrón a Workers: borrar `api/`, `middleware.js`, `vercel.json` y reemplazar el proxy por la lógica BYMA (ver historial git de `functions/api/padron.js`).
- **Cache CDN de Cloudflare**: Cloudflare puede cachear assets estáticos en el edge CDN. Todos los `fetch()` de CSVs usan el helper `_csvFetch(name)` que agrega `?v=YYYYMMDD` (fecha del día) como parámetro anti-cache. Si se agrega un nuevo `fetch()` de CSV, usar siempre `_csvFetch()` en lugar de `fetch()` directamente.
- Los CSV de los maturity walls son la fuente de verdad — editarlos es suficiente para actualizar esos charts
- **Criterio de valuación de montos**: los CSVs de vencimientos (`irsa_deuda.csv`, `cresud_deuda.csv`) muestran el valor económico ajustado por brecha de tipo de cambio para instrumentos HD s/MULC (MEP/cable) — `Monto USD` puede diferir del nominal para estos instrumentos. Los CSVs completos (`irsa_deuda_total.csv`, `cresud_completo.csv`) muestran el valor nominal (par value) sin ajuste de brecha. Por eso los montos de capital en el timeline "Solo Capital" (fuente: CSV de vencimientos) pueden diferir de los del timeline "+ Intereses" (fuente: CSV completo) exactamente cuando el instrumento es HD s/MULC. Esto es intencional: cada timeline refleja la perspectiva de su CSV fuente.
- **Clasificación S/MULC en IRSA y Cresud**: la columna `MONEDA` (en `irsa_deuda.csv` y `cresud_deuda.csv`) es la fuente de verdad. La clasificación se hace con `MONEDA.includes('S/MULC')`. La columna `TC` fue eliminada del CSV. El monto efectivo USD de estos instrumentos se calcula en runtime via `_rowUsdAmt(r)` aplicando la brecha de sesión (`_brechaMEP` o `_brechaCC`) sobre el nominal (`Monto Webcast`), ignorando el `Monto USD` del CSV para S/MULC.
- Los demás datos financieros siguen embebidos en el HTML/JS hasta que se migren
- Montos expresados en millones de USD (MM USD) salvo aclaración
- Año fiscal de IRSA/Cresud: julio–junio (FY termina en junio)
- El archivo original se llamaba `dashboard (1).html` y fue renombrado a `index.html`
- Encoding de los CSV: UTF-8 (los archivos originales tenían corrupción de encoding que fue corregida al guardarlos)
- **Tab Padrón / API BYMA**: requiere que las env vars `BYMA_OKTA_TOKEN_URL`, `BYMA_CLIENT_ID`, `BYMA_CLIENT_SECRET`, `BYMA_SCOPE`, `BYMA_API_BASE` estén configuradas en el proyecto de Cloudflare Pages (Settings → Variables and Secrets) — nunca commitear estos valores al repo. Los `issuerCode` (`IRSA` / `CRES`) ya están cargados en `PADRON_ISSUERS` (`index.html`) y verificados funcionando end-to-end para ambos (`CRES` 2026-07-24, `IRSA` 2026-08-03); ver diagnóstico en la sección "Padrón" arriba.
