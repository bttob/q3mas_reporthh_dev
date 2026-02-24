# CLAUDE.md — Contexto del Proyecto Q3+ Report (Módulo Horas Hombre)

> Leer este archivo al inicio de cada sesión para entender el proyecto rápidamente.
> Actualizar este archivo cuando haya cambios arquitectónicos o de funcionalidad relevantes.

---

## ¿Qué es este proyecto?

**Q3+ Report – Módulo Horas Hombre (HH)** es una PWA (Progressive Web App) para el reporte de Horas Hombre en faenas de construcción y minería. Permite a supervisores registrar horas trabajadas, tiempos normales, sobretiempos e interrupciones/reposos por trabajador, contrato, centro de costo e ítem. Funciona completamente offline y sincroniza automáticamente cuando hay conexión.

**Usuarios objetivo:** Supervisores de terreno en obras de construcción/minería.
**Contexto de uso:** Principalmente móvil, entornos sin conectividad estable.

---

## Arquitectura General

### Patrón: Offline-First PWA + Sync Queue

```
USUARIO (móvil/desktop)
    ↓ [ingresa datos]
[IndexedDB local: q3plus_db]
    ↓ [cuando online]
[Service Worker → sync_queue]
    ↓ [HTTP POST]
[AWS API Gateway → Lambda (Python)]
    ↓
[AWS DynamoDB / RDS PostgreSQL]
```

**IMPORTANTE:** El backend AWS aún NO está implementado. Todo queda en IndexedDB local por ahora.

---

## Estructura de Archivos

```
/
├── index.html          ← ARCHIVO PRINCIPAL: toda la app (HTML + CSS + JS inline, ~55KB)
├── sw.js               ← Service Worker (offline caching + background sync)
├── manifest.json       ← PWA manifest (instalación en móvil)
├── README.md           ← Documentación para usuarios
├── CLAUDE.md           ← ESTE ARCHIVO (contexto para Claude)
├── q3plus-report.zip   ← Paquete de distribución
├── .github/
│   └── workflows/
│       └── deploy.yml  ← CI/CD: auto-deploy a GitHub Pages (push a main)
└── docs/
    └── modulo_hh_arquitectura_mvp.docx  ← Arquitectura detallada
```

**Todo el código de la aplicación vive en `index.html`** — no hay build process, no hay node_modules, no hay bundler.

---

## Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| Frontend | HTML5 + CSS3 + Vanilla JavaScript (sin frameworks) |
| Almacenamiento local | IndexedDB (base de datos: `q3plus_db`) |
| Offline/PWA | Service Worker (`sw.js`), Web App Manifest |
| Backend (PLANIFICADO) | AWS API Gateway + Lambda (Python) |
| Base de datos cloud (PLANIFICADA) | AWS DynamoDB o RDS PostgreSQL |
| Despliegue | GitHub Pages (estático) |
| CI/CD | GitHub Actions |
| Fuentes | DM Sans + JetBrains Mono (Google Fonts) |

**Design System:** Tema oscuro, acento naranja `#e87b35`, responsive.

---

## Modelo de Datos (IndexedDB)

Base de datos: `q3plus_db` (versión 1), con 10 object stores:

```
proyectos         → Proyectos/obras (incluye mandante)
contratos         → Contratos (vincula proyecto + contratista)
contratistas      → Empresas contratistas
centros_costo     → Frentes de trabajo / centros de costo
trabajadores      → Perfil de trabajadores (con RUT)
items             → Partidas presupuestarias / actividades
cargos            → Cargos / posiciones de trabajo
tipos_ir          → Tipos de interrupción/reposo (lluvia, material, equipo, permiso)
reportes          → Reportes de HH (entidad principal)
sync_queue        → Cola de sincronización pendiente hacia el backend
```

### Relaciones principales:
```
mandante (1) → (N) proyecto (1) → (N) contrato (N) → (1) contratista
                                         ↓
                              (1) → (N) centro_costo (1) → (N) item
                              (1) → (N) trabajador_contrato → (1) trabajador → (1) cargo
                                                ↓
                                     (1) → (N) registro_horas → tipo_ir
```

---

## Flujo de Datos del Reporte

1. **Usuario llena formulario** → selecciona contrato, fecha, hora inicio/cierre
2. **Agrega trabajadores** → RUT, nombre, cargo, centro costo, HH-TN, HH-ST, HH-I/R, tipo IR
3. **Calcula automáticamente:**
   - `Horas T.N. = hora_cierre - hora_inicio`
   - `HH Total = SUM(HH_TN + HH_ST)` por trabajador
   - `HH I/R Total = SUM(HH_IR)` por trabajador
4. **Guardar como Borrador** → IndexedDB, `status="borrador"`, NO va a sync_queue
5. **Guardar y Enviar** → IndexedDB (`status="pendiente"`) + se agrega a `sync_queue`
6. **Al detectar conexión** → Service Worker dispara sync → POST al API → `status="sincronizado"`

---

## Funciones JavaScript Clave (en index.html)

| Función | Propósito |
|---------|-----------|
| `dbPut(store, data)` | INSERT/UPDATE en IndexedDB |
| `dbGet(store, key)` | SELECT por clave primaria |
| `dbGetAll(store)` | SELECT todos los registros |
| `dbGetByIndex(store, index, val)` | SELECT por índice |
| `dbDelete(store, key)` | DELETE |
| `initDB()` | Inicializa IndexedDB, crea object stores |
| `loadDemoData()` | Carga datos de demo (si DB vacía) |
| `processSyncQueue()` | Intenta enviar reportes pendientes al API |
| `renderReportesList()` | Muestra lista de reportes guardados |
| `calcularHorasReporte()` | Calcula totales del formulario |

---

## Datos de Demo (precargados al iniciar)

Se cargan automáticamente si la base de datos está vacía:
- **1 Proyecto:** "Expansión Planta Concentradora" (Minera Los Andes)
- **2 Contratistas:** Constructora San Pedro, Montajes del Norte
- **2 Contratos:** CON-2025-001 (Civil), CON-2025-002 (Mecánico)
- **5 Centros de Costo:** CC-1110 (Excavación), CC-1140 (Hormigón), CC-1150 (Moldaje), CC-1160 (Armadura), CC-2110 (Montaje)
- **4 Ítems:** Excavación, Relleno, Hormigón H30, Curado
- **6 Cargos:** Maestro Primera/Segunda/Mayor, Ayudante, Operador, Capataz
- **4 Tipos IR:** Lluvia, Falta Material, Equipo, Permiso
- **11 Trabajadores:** Con RUT chileno, distribuidos entre contratistas

---

## Funcionalidades Implementadas (Estado Actual)

- [x] Crear/editar reportes de HH
- [x] Tabla de trabajadores dinámica en formulario
- [x] Cálculo automático de totales HH
- [x] Almacenamiento offline en IndexedDB
- [x] Cola de sincronización (sync_queue)
- [x] Detección online/offline con badge en UI
- [x] Service Worker para caché offline
- [x] PWA instalable en móvil
- [x] Datos de demo precargados
- [x] Lista de reportes con estados (borrador/pendiente/sincronizado)
- [ ] Backend AWS (Lambda + DynamoDB) — NO implementado
- [ ] Autenticación (AWS Cognito) — Planificado Sprint 2
- [ ] Dashboard de métricas — Planificado Sprint 4
- [ ] Exportación PDF — Planificado Sprint 6

---

## ¿Dónde se guardan los datos?

**LOCALMENTE** en el navegador del dispositivo:
- **Ubicación:** IndexedDB del browser, base de datos `q3plus_db`
- **Persistencia:** Sobrevive cierre del browser y reinicio del dispositivo
- **Límite:** ~50MB+ (depende del navegador y dispositivo)
- **Ver datos:** `DevTools (F12) → Application → IndexedDB → q3plus_db`
- **No hay sincronización cloud activa todavía** (el backend AWS no está implementado)

---

## Despliegue

- **URL de producción:** GitHub Pages (auto-deploy al hacer push a `main`)
- **Workflow:** `.github/workflows/deploy.yml`
- **Branch de trabajo Claude:** `claude/code-review-documentation-HWSVz`

---

## Historial de Cambios Recientes

> Actualizar esta sección en cada sesión con los cambios relevantes realizados.

| Fecha | Cambio |
|-------|--------|
| 2026-02-24 | Creación del archivo CLAUDE.md con contexto completo del proyecto |

---

## Convenciones de Código

- Todo el código en un solo `index.html` (sin split de archivos por ahora)
- JavaScript vanilla, sin transpilación ni bundling
- Async/await para operaciones de IndexedDB
- Nombres de variables y comentarios en español
- Clases CSS con prefijo de componente (ej: `.report-card`, `.worker-row`)
- Toast notifications para feedback al usuario
- IDs generados con `Date.now() + Math.random()`

---

## Para Sesiones Nuevas

1. Leer este archivo completo primero
2. Revisar el historial de cambios recientes (sección de arriba)
3. El archivo principal a editar es siempre `index.html`
4. Branch activo: `claude/code-review-documentation-HWSVz`
