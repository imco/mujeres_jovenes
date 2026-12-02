# Mujeres en la Economía - Micrositio Dashboard

Micrositio en **JavaScript + Vite** con 4 pestañas:
- `Resultados nacionales`
- `Resultados por entidad`
- `Resultados CDMX`
- `Resultados STEM` (Ciencia, Tecnología, Ingeniería y Matemáticas)

El sitio consume datos JSON y renderiza mapas y gráficas interactivas.

## Stack
- `Vite`
- `JavaScript` (sin framework)
- `d3-geo` (proyecciones/cartografía)
- `CSS` custom

## Estructura del proyecto

```txt
.
├── assets/
│   ├── css/styles.css        # Estilos globales, responsive y componentes de charts
│   └── js/app.js             # Lógica completa del dashboard
├── public/
│   └── data/
│       ├── dashboard-nacional/   # JSON y Excel para pestaña nacional
│       ├── estadisticas-entidad/ # JSON para pestaña entidad
│       ├── cdmx-alcaldia/        # JSON y GeoJSON para CDMX
│       ├── stem/                 # JSON y Excel para pestaña STEM
│       └── world.geojson         # GeoJSON del mapa mundial (servido local)
├── logos/
│   └── stem-plus-white-horizontal.png  # Logo de Movimiento STEM+
├── index.html                # Shell principal
├── package.json
└── vercel.json               # Config de build para Vercel
```

## Importante: dónde sí editar

- Edita **fuente**:
  - `assets/js/app.js`
  - `assets/css/styles.css`
  - `index.html`
  - `public/data/...`

- No edites:
  - `dist/...` (se regenera en cada build)

## Flujo de datos y render

1. `assets/js/app.js` define las pestañas en `const TABS`.
2. Cada sección tiene su archivo `file: "data/...json"`.
3. `loadTab()` carga los JSON con `fetchJSON()`.
4. `renderSection()` decide qué renderer usar según `section.type`.
5. La sección se pinta en el `#dashboard`.

## Guía rápida de mantenimiento

## 1) Cambiar títulos, subtítulos o pestañas

Editar `const TABS` en `assets/js/app.js`.

Ejemplos de campos:
- `label`: texto de la pestaña
- `title`: encabezado principal de la vista
- `subtitle`: subtítulo del encabezado (opcional; solo la pestaña STEM lo usa actualmente)
- `pill`: texto del badge superior derecho
- `brandLogoSrc` / `brandLogoAlt`: logo de marca partner junto al botón de descarga (opcional; usado en STEM)
- `downloadHref` / `downloadLabel` / `downloadFilename`: archivo de descarga de datos
- `sections[]`: bloques internos

## 2) Cambiar fuente de datos de una sección

En `TABS.sections[].file`, apunta al nuevo JSON dentro de `public/data/...`.

Ejemplo:
- `file: "data/dashboard-nacional/participacion_economica_mujeres_por_pais.json"`

## 3) Agregar una nueva sección

1. Agrega un objeto en `TABS[].sections`.
2. Define `type` existente:

| Tipo | Descripción |
|------|-------------|
| `line` | Gráfica de líneas temporales |
| `stacked-bars` | Barras apiladas |
| `world-map-ranking` | Mapa mundial + ranking |
| `mexico-indicator-map` | Mapa de México por entidad |
| `cdmx-indicator-map` | Mapa CDMX por alcaldía |
| `stem-nivel-matematicas` | Barras horizontales agrupadas (STEM) |
| `stem-matricula-area` | Barras 100% apiladas por área (STEM) |
| `stem-map` | Mapa choropleth STEM con toggle mapa/barras |
| `stem-mercado-laboral` | Barras verticales agrupadas (STEM) |

3. Si necesitas un nuevo tipo:
   - agrega un bloque en `renderSection()`
   - crea función render dedicada.

## 4) Ajustar mapa de mundo (países en español)

Puntos clave en `assets/js/app.js`:
- `COUNTRY_ALIASES`
- `SPANISH_DATASET_ALIASES`
- `resolveCountryMatch()`

Si un país no cruza bien entre mapa y dataset, agrega alias ahí.

## 5) Ajustar mapas de México y CDMX

Puntos clave:
- `attachMexicoIndicatorMap()`
- `attachCdmxIndicatorMap()`
- `MEXICO_STATE_ALIASES`
- `ALCALDIA_ALIASES`

GeoJSON usados:
- Mundo: `public/data/world.geojson` (local)
- Entidad: `public/data/mexico.geojson` (local; `MEXICO_GEOJSON_URL` como respaldo remoto)
- CDMX: `public/data/cdmx-alcaldia/cdmx_alcaldias_real.geojson` (local)

## 6) Ajustar tooltips

- Mapa mundial: `attachWorldMapTooltip()`
- Gráficas de línea: `attachLineChartTooltip()`
- Barras/segmentos: `attachBarChartTooltip()`

## 7) Ajustar vista móvil (tabs y barras)

En `assets/css/styles.css`:
- `@media (max-width: 760px)`
- `.tab-nav`, `.tab-scroll-hint`
- `.vbars-scroll`, `.vbars-plot`, `.bars-scroll-hint`
- `.stem-bar-scroll`, `.stem-scroll-hint` (barras STEM con scroll horizontal)
- `.stem-maps-grid` (mapas STEM: desktop 2 columnas, móvil 1 columna)

Los contenedores con scroll horizontal (`.line-chart-wrap`, `.care-stacked-wrap`) usan `touch-action: pan-x pan-y` para permitir tanto el scroll horizontal del gráfico como el vertical de la página en dispositivos táctiles.

## 8) Agregar o modificar la pestaña STEM

La pestaña STEM (`id: 'stem'`) tiene campos adicionales respecto a las otras pestañas:
- `subtitle`: texto debajo del título en el encabezado de vista
- `brandLogoSrc`: ruta al logo del partner (actualmente Movimiento STEM+)
- `brandLogoAlt`: texto alternativo del logo

Los mapas STEM usan `graphId` para identificar la gráfica dentro del JSON:
- `graphId: 'mapa_matricula_stem'`
- `graphId: 'mapa_profesionistas_stem'`

Las fuentes de datos de todas las gráficas (incluidas las STEM) deben usar `formatSourceWithNoteBreak()` para normalizar el formato "Nota: / Fuente:".

## Secciones y funciones relevantes

- Carga principal:
  - `init()`
  - `loadTab()`
  - `renderSection()`
  - `renderViewPill()`

- Renderers generales:
  - `renderWorldMapRanking()`
  - `renderLineChart()`
  - `renderStackedBars()`
  - `renderBarsStage()`
  - `renderMexicoIndicatorMapShell()`
  - `attachMexicoIndicatorMap()`
  - `attachCdmxIndicatorMap()`

- Renderers STEM:
  - `renderStemNivelMatematicas()`
  - `renderStemMatriculaArea()`
  - `renderStemMapShell()` + `attachStemMap()`
  - `renderStemMercadoLaboral()`

- Utilidades:
  - `normalizeSectionData()`
  - `normalizeCountry()`
  - `fetchJSON()`
  - `escapeHtml()`
  - `formatSourceWithNoteBreak()`

## Ligas por pestaña

Cada pestaña tiene una liga propia con el parámetro `?tab=<slug>`:

| Pestaña | Liga |
|---------|------|
| Nacional | `?tab=nacional` |
| Estatal | `?tab=estatal` |
| CDMX | `?tab=cdmx` |
| STEM | `?tab=stem` |
| Brecha salarial | `?tab=brecha-salarial` |
| Investigaciones | `?tab=investigaciones` |

El slug se define en el campo `slug` de cada pestaña en `const TABS` (`assets/js/app.js`). Un slug desconocido abre Nacional.

Funciona en dos niveles:
- **App suelto** (Vercel o local): al cambiar de pestaña, la URL se actualiza con `history.replaceState`.
- **Embebido en WordPress** (`template_Monitor_mujeres_jovenes.php`): la plantilla lee `?tab=` de la página y lo pasa al `src` del iframe. Al navegar, el app manda `postMessage({ type: 'mj:tab', tab })` y la plantilla actualiza la URL de WordPress. Cualquier cambio a la plantilla hay que pegarlo a mano en el tema de WordPress.

El botón **Copiar liga** del encabezado copia la liga de la pestaña activa: la de `imco.org.mx` cuando el app está embebido, la propia cuando corre suelto.

## Ejecutar local

Requiere **Node ≥ 18**. Si el sistema tiene una versión anterior, usar nvm:

```bash
nvm use 18
npm install
npm run dev
```

Sin nvm, ejecutar Vite directamente con el binario correcto:

```bash
~/.nvm/versions/node/v18.20.8/bin/node node_modules/vite/bin/vite.js
```

## Build producción

```bash
npm run build
npm run preview
```

## Actualización estandarizada de datos (Google Sheets -> JSON)

Sí, el proyecto ya quedó preparado para actualizar datos desde Google Sheets.

Archivos nuevos:
- `scripts/sync-data-from-sheets.mjs`
- `scripts/data-sources.config.json`

Comandos:

```bash
# Simulación (no escribe archivos)
npm run data:sync:dry

# Sincronización real
npm run data:sync
```

Qué pasa cuando agregas/actualizas fuentes en el config:
1. `npm run data:sync:dry`
   - Lee `scripts/data-sources.config.json`.
   - Descarga y valida cada fuente habilitada (`enabled: true`).
   - Muestra cuántas filas procesaría.
   - **No escribe archivos**.
2. `npm run data:sync`
   - Descarga los CSV desde Google Sheets.
   - Aplica la transformación configurada.
   - Sobrescribe los JSON destino en `public/data/...`.
3. El sitio se actualiza al recargar localmente (`npm run dev`) o después de hacer commit + deploy.
4. Si una fuente falla (permisos, `gid` incorrecto o columnas distintas), esa fuente no se actualiza.

### Brecha salarial (`npm run data:brecha`)

Genera `public/data/brecha-salarial/monitor_brecha.json`. Acepta dos fuentes:

```bash
# JSON ya armado (forma preferida): toma el más reciente de scripts/sources/brecha/monitor_brecha_*.json
npm run data:brecha
# o un archivo específico
npm run data:brecha -- ruta/monitor_brecha_4T2026.json

# Desde los Excel (Base_monitor_brecha_*.xlsx + Cortes y textos_*.xlsx)
npm run data:brecha -- --excel
```

El JSON debe tener las llaves `meta` (con `periodo`), `nacional`, `cortes`, `unicos`, `combinados` y `textos`; el script las valida antes de escribir.
También puede copiarse directamente el JSON a `public/data/brecha-salarial/monitor_brecha.json`: el sitio lo lee tal cual.

Cómo funciona:
1. Configuras cada fuente en `scripts/data-sources.config.json`.
2. Marcas `enabled: true` en las fuentes que quieres actualizar.
3. El script descarga CSV de Google Sheets y transforma al formato esperado por cada sección.
4. Escribe el JSON en `public/data/...`.

Requisitos de Google Sheets:
- La hoja debe estar compartida como **“Cualquier persona con el enlace”** (al menos lectura).
- Debes indicar en cada fuente:
  - `spreadsheetId`
  - `gid`
  - o `csvUrl` directo

Tipos de transformación soportados:
- `array`: salida como arreglo JSON.
- `sheet-wrapper`: salida tipo `{ source_file, sheets: { Hoja1: [...] } }`.
- `scope-data-wrapper`: salida tipo `{ source_file, scope, data: [...] }`.
- `entity-enriched`: salida enriquecida para Entidad (`entidades`, `variables`, `values`, `data`).

Ejemplo mínimo de fuente:

```json
{
  "id": "participacion-global",
  "enabled": true,
  "source": {
    "spreadsheetId": "TU_SPREADSHEET_ID",
    "gid": "0"
  },
  "transform": {
    "type": "array"
  },
  "output": "public/data/dashboard-nacional/participacion_economica_mujeres_por_pais.json"
}
```

## Deploy en Vercel

El proyecto ya incluye `vercel.json`:
- `buildCommand`: `npm run build`
- `outputDirectory`: `dist`

Pasos:
1. Push a GitHub.
2. Importar repo en Vercel.
3. Deploy (Vercel detecta Vite automáticamente).

## Checklist antes de hacer push

1. `npm run build` sin errores.
2. Verificar que los JSON estén en `public/data/...`.
3. Confirmar cambios en `assets/js/app.js` y `assets/css/styles.css`.
4. No editar manualmente `dist/`.
