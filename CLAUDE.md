# CLAUDE.md — Dashboard SGSST Clínica Indisa

Dashboard del Sistema de Gestión de Seguridad y Salud en el Trabajo (SGSST) de Clínica Indisa,
alineado con ISO 45001:2018 y el D.S. N°44 (2024). Lo usa el Departamento de Prevención de Riesgos
para seguir el estado documental, los indicadores y el cumplimiento normativo.

## Versión oficial

- **`src/SGSSTDashboard.jsx` es la única versión vigente del dashboard.** Toda modificación se hace
  sobre este archivo. No partir de copias antiguas ni de versiones pegadas en otros chats, salvo que
  el usuario diga explícitamente que una versión nueva reemplaza a esta.
- El archivo se originó como un artifact de Claude. Mantenerlo **autocontenido en un solo archivo**
  (datos + componente) y con imports solo de `react`, `recharts` y `lucide-react`, para que siga
  pudiendo pegarse en un artifact de Claude si el usuario lo necesita.

## Comandos

```bash
npm install      # dependencias
npm run dev      # desarrollo en http://localhost:5173
npm run build    # compila a dist/ (no se versiona)
```

Antes de dar un cambio por terminado: `npm run build` debe compilar sin errores y el dashboard debe
abrirse en el navegador sin errores de consola en las 5 pestañas (Chromium está disponible vía
Playwright). Verificar también el ancho de celular (~390 px).

## Estructura

- `src/SGSSTDashboard.jsx` — datos y componente del dashboard.
- `src/main.jsx`, `src/index.css`, `index.html` — arranque de Vite/React y Tailwind.
- `tailwind.config.js`, `postcss.config.js`, `vite.config.js` — configuración (`base: "./"` para
  poder publicar en una subruta, p. ej. GitHub Pages).

## Datos (constantes al inicio de `SGSSTDashboard.jsx`)

| Constante | Contenido |
|---|---|
| `NIVELES` | Pirámide documental de 4 niveles. Cada doc: `c` código, `t` título, `e` estado (`Completado`/`Pendiente`), `r` resumen, `b` base normativa |
| `INDICADORES` | KPIs Memoria Anual 2025 vs meta (`mejorEsMenor`) |
| `DIAGNOSTICO` | Resultados del diagnóstico del Informe Final: MIPER (RG-SST-01), matriz legal (RG-SST-08) y siniestralidad estimada |
| `INDICADORES_TENDENCIA` | Comparativo 2024 → 2025 (TRIR, DART) |
| `FASES_BASE` → `FASES` | Hoja de ruta con pasos y responsables. `pct` y `estado` de cada fase se **calculan** desde sus pasos |
| `CAPITULOS`, `CLAUSULAS` | Matriz ISO 45001 (cláusula → documentos; `brecha` si no hay; `nota` si la cobertura es parcial) |
| `DS44_TITULOS`, `DS44_ARTICULOS` | Matriz D.S. N°44 (artículo → documentos, equivalencia ISO, `brecha`, `nota`; `noAplica` excluye el bloque del índice) |
| `HITOS` | Hitos del proyecto |
| `TAG_RULES`, `CODE_REGEX` | Etiquetado por marco legal y detección de códigos para enlazar documentos |

Los totales y porcentajes (`TOTAL_DOCS`, `TOTAL_DONE`, índices de cobertura, avance de fases) se
**calculan** a partir de estos datos; no escribir porcentajes a mano. Si se agrega un código de documento con un
prefijo nuevo, actualizar `CODE_REGEX` para que se enlace.

## Convenciones

- Todo el texto visible, los comentarios, los commits y las respuestas al usuario van **en español**.
- Estilo: Tailwind para layout y colores en línea (`style={{ color: "#..." }}`) siguiendo la paleta
  existente (azules `#0E3379`, `#0E64C4`, `#009DDD`; verde cumplimiento `#1B6E52`; naranjo brecha
  `#B5541F`). Tipografías: Fraunces (títulos, `font-display`), IBM Plex Sans / Mono.
- Íconos: verificar que el nombre exista en la versión de `lucide-react` instalada antes de usarlo.
- No inventar datos normativos ni cifras de la clínica: si falta información, preguntar al usuario.

## Contexto del proyecto (decisiones ya tomadas)

- **Coherencia con el Informe Final del Proyecto APT** (diciembre 2026): el dashboard debe decir lo
  mismo que el informe y sus anexos. Ante una diferencia, manda el informe.
- Alcance del SGSST: matriz y filiales operativas, sedes **Providencia y Maipú**, y contratistas.
  PT-075 cubre Providencia; el plan de emergencia de Maipú está en verificación (D.S. N°44 Art. 19,
  acción a 60 días en RG-SST-10).
- Contenido documental: 81/81 documentos completados según la Lista Maestra (RG-SST-07).
- Cláusula 5.3 ISO / Art. 50-55 D.S. N°44: cobertura **parcial** (MN-SST-01 y DO-SST-04). Falta la
  matriz consolidada de roles, a la espera del organigrama institucional.
- PO-SST-01 (política institucional, enero 2026) y OB-SST-01 se mantienen sin cambios; la línea base
  2025 queda documentada en CT-SST-01.
- El índice D.S. N°44 excluye el Título 4 (Art. 64-66, no aplica a la clínica).
- Los índices miden **cobertura documental**, no cumplimiento verificado. El cumplimiento legal está
  en RG-SST-08: 2 de 16 normas cumplen, 3 con brecha, 11 sin evidencia; 5 de 8 exigencias clave del
  D.S. N°44 con brecha.

## Flujo de trabajo en Git

- Trabajar en una rama y abrir un pull request hacia `main`; `main` debe tener siempre la versión
  vigente, porque las sesiones nuevas parten desde ahí.
- No versionar `dist/` ni `node_modules/`.

## Publicación

- El dashboard se publica en https://matiasbarreranavarro.github.io/SGSST-CLINICA-INDISA/ mediante
  `.github/workflows/deploy.yml`, que compila y despliega en cada push a `main`.
- **El sitio es público** (el usuario lo autorizó). Todo lo que se agregue al dashboard queda visible
  en internet al integrarse en `main`: advertir al usuario antes de incorporar información sensible
  (datos personales, nombres de trabajadores, casos individuales).
