# Guía del Taller: Contratos de API, Pruebas E2E y Documentación Viva

**Organización en GitHub:** [`epn-ces-grupo-2026B`](https://github.com/epn-ces-grupo-2026B)  
**Repositorio grupal:** [`epn-event-manager-mantenimiento`](https://github.com/epn-ces-grupo-2026B/epn-event-manager-mantenimiento)  
**Tablero Grupal (Scrum):** [EPN Event Manager — Sprint Board (Project #1)](https://github.com/orgs/epn-ces-grupo-2026B/projects/1)  
**Tablero Individual (Kanban):** [CRUDs Personales — Kanban del Equipo (Project #3)](https://github.com/orgs/epn-ces-grupo-2026B/projects/3)

---

## 1. Propósito y Pilares del Taller

Cerrar el ciclo de calidad validando el comportamiento externo de nuestros servicios REST (tanto el proyecto grupal como los 4 CRUDs REST personales) mediante **tres pilares técnicos** y **despliegue continuo de documentación**:

1. **Contrato de API (OpenAPI 3.0+ / Swagger):**
   - Definición formal en `docs/openapi.yaml` (o `.json`).
   - Debe incluir descripción del servicio, `servers`/entornos, todos los endpoints, parámetros, esquemas Request/Response (DTOs), ejemplos reales de payload y códigos de estado HTTP (`200`, `201`, `204`, `400`, `404`, `409`, `500`, `503` según aplique).
2. **Colección Versionada en Bruno (`/bruno`):**
   - Peticiones guardadas en texto plano (`.bru`) como Ítems de Configuración auditables en Git.
   - Incluye entorno `bruno/environments/Local.bru` (`baseUrl`, etc.), carpetas por recurso y peticiones listas para ejecutar tanto **casos felices** como **casos de error** al clonar el repo.
3. **Pruebas End-to-End (E2E) de Caja Negra (`test/e2e/`):**
   - Levantan la aplicación real y su base de datos de prueba real (en memoria o SQLite de prueba).
   - Mínimo obligatorio: al menos un ciclo de vida completo (ej. Crear → Consultar y verificar persistencia → Actualizar/Filtrar → Eliminar/Verificar `404`) + validaciones de entrada inválida (`400`) y recurso inexistente (`404`).
4. **Automatización CI/CD:**
   - **CI en cada Pull Request (`.github/workflows/ci.yml`):** instala dependencias, levanta BD de prueba + API, ejecuta la suite E2E y valida sintácticamente `docs/openapi.yaml` (linting OpenAPI) antes de permitir el merge.
   - **CD en cada merge a `main` (`.github/workflows/docs.yml`):** empaqueta `docs/openapi.yaml` con Swagger UI, Redoc o Scalar y lo publica automáticamente en **GitHub Pages**.

---

## 2. Estructura Mínima Esperada en Cada Repositorio

```text
/
├── docs/
│   └── openapi.yaml          # Contrato oficial OpenAPI 3.0+
├── bruno/                    # Colección de Bruno (Ítem de Configuración)
│   ├── bruno.json
│   ├── environments/
│   │   └── Local.bru         # Variables (baseUrl, tokens, etc.)
│   └── [modulo]/             # Peticiones .bru organizadas por recurso
├── epn-event-manager/        # (En el repo grupal) código fuente + test/e2e/
│   ├── src/
│   └── test/
│       └── e2e/              # Suite de pruebas E2E de caja negra
└── .github/
    └── workflows/
        ├── ci.yml            # Lint -> Build -> Unit Tests -> E2E + OpenAPI lint
        └── docs.yml          # Publicación automática a GitHub Pages
```

> **Nota para los CRUDs personales:** si el código fuente vive en la raíz (`src/` y `test/e2e/`), mantengan igualmente `docs/openapi.yaml`, `bruno/` y `.github/workflows/{ci.yml,docs.yml}` en la raíz del repositorio.

---

## 3. Parte Grupal (`epn-event-manager-mantenimiento`) — Asignación de Issues

Todo el trabajo del módulo grupal está trazado en **5 Issues** ya creados y agregados en **`Ready (DoR)`** dentro del [Project #1](https://github.com/orgs/epn-ces-grupo-2026B/projects/1):

| Integrante | Issue | Módulo / Endpoints | Qué debe entregar | Rama sugerida |
|---|---|---|---|---|
| **Emilio** (`Emilio-Camino`) | [#16](https://github.com/epn-ces-grupo-2026B/epn-event-manager-mantenimiento/issues/16) | Infraestructura base, CI E2E y CD Pages | Esqueleto `docs/openapi.yaml`, base `bruno/` + `Local.bru`, config `test/e2e/` con SQLite aislada, job E2E + lint OpenAPI en `ci.yml`, y workflow `docs.yml` a GitHub Pages. | `feature/infra-openapi-bruno-e2e-pages` |
| **Emilio** (`Emilio-Camino`) | [#17](https://github.com/epn-ces-grupo-2026B/epn-event-manager-mantenimiento/issues/17) | `POST /events` | Contrato OpenAPI de `POST /events` (`CreateEventDto`, ejemplos `CREATE`/`UPDATE`/`DELETE`/`QUERY`, `201`/`400`/`500`), peticiones `.bru` felices + `400`, y `events-create.e2e-spec.ts`. | `feature/events-post-openapi-bruno-e2e` |
| **Karen** (`2005Kamt`) | [#18](https://github.com/epn-ces-grupo-2026B/epn-event-manager-mantenimiento/issues/18) | `GET /health`, `GET /` y rutas `404` | Contrato OpenAPI de `GET /health` y `GET /` (`200`/`503`/`404`), peticiones `.bru` en `bruno/health/` (incluyendo ruta inexistente `404`), y `health.e2e-spec.ts`. | `feature/health-openapi-bruno-e2e` |
| **Mateo** (`Mateo-Aguirre-04`) | [#19](https://github.com/epn-ces-grupo-2026B/epn-event-manager-mantenimiento/issues/19) | `GET /events` y `GET /events/source/:source` | Contrato OpenAPI de ambos endpoints (`200`/`400`/`500`), peticiones `.bru` (listado, `source` válido, `source` inexistente, `source` inválido `400`), y `events-source.e2e-spec.ts`. | `feature/events-source-openapi-bruno-e2e` |
| **Jhair** (`Jahir13`) | [#20](https://github.com/epn-ces-grupo-2026B/epn-event-manager-mantenimiento/issues/20) | `GET /events/entity/:entity` y `GET /stats` | Contrato OpenAPI de ambos endpoints (`200`/`400`/`500`), peticiones `.bru` en `bruno/stats/` y `bruno/events/`, y `stats-entity.e2e-spec.ts`. | `feature/stats-entity-openapi-bruno-e2e` |

> **Recomendación de orden:** Emilio mergea primero el **#16** (infraestructura base) para que Karen, Mateo y Jhair hagan `git pull origin main` y trabajen sobre la estructura común de `docs/openapi.yaml`, `bruno/` y `test/e2e/` sin conflictos. Mientras tanto, cada uno puede avanzar en su rama con su especificación y pruebas.

---

## 4. Flujo de Trabajo Obligatorio (DoR → Rama → PR → Review → DoD)

1. **Mover tarjeta:** al iniciar tu ticket en el [Project #1](https://github.com/orgs/epn-ces-grupo-2026B/projects/1), pásalo de `Ready (DoR)` a **`En Progreso`**.
2. **Crear rama desde `main` actualizado** (nunca hacer push directo a `main`):
   ```bash
   git checkout main
   git pull origin main
   git checkout -b feature/<tu-rama>
   ```
3. **Implementar y probar localmente:**
   - Contrato en `docs/openapi.yaml`
   - Peticiones `.bru` en `bruno/` ejecutables contra `http://localhost:3000`
   - Suite E2E en `epn-event-manager/test/e2e/` (`npm run test:e2e`)
   - Verificar que `npm run lint:check`, `npm run build` y `npm test` sigan en verde.
4. **Abrir Pull Request hacia `main`:**
   - Incluir `Closes #<numero-del-issue>` en la descripción del PR.
   - Mover la tarjeta a **`En Review`**.
5. **Revisión cruzada (mínimo 1 Approval obligatorio):**
   - **Emilio** revisa a **Karen**
   - **Karen** revisa a **Mateo**
   - **Mateo** revisa a **Jhair**
   - **Jhair** revisa a **Emilio**
6. **Merge (DoD):** solo hacer Merge cuando el pipeline de CI (unitarias + E2E + lint OpenAPI) esté en verde y exista al menos **1 aprobación**.

---

## 5. Parte Individual (CRUDs REST Personales)

Cada integrante debe replicar exactamente el estándar completo en su repositorio personal dentro de `epn-ces-grupo-2026B`:
- **Emilio:** [`PokeCare`](https://github.com/epn-ces-grupo-2026B/PokeCare) *(Issues [#9](https://github.com/epn-ces-grupo-2026B/PokeCare/issues/9)–[#12](https://github.com/epn-ces-grupo-2026B/PokeCare/issues/12) ya creados como plantilla en [Project #3](https://github.com/orgs/epn-ces-grupo-2026B/projects/3))*
- **Karen:** [`crud-catalogo-peluches`](https://github.com/epn-ces-grupo-2026B/crud-catalogo-peluches)
- **Mateo:** [`Libreria-Aurora`](https://github.com/epn-ces-grupo-2026B/Libreria-Aurora)
- **Jhair:** *(subir/vincular su CRUD personal a la organización `epn-ces-grupo-2026B` y al [Project #3](https://github.com/orgs/epn-ces-grupo-2026B/projects/3))*

### Los 4 Issues que cada uno debe crear en su CRUD personal y vincular al Project #3:
1. `[Taller API/E2E] Definir contrato OpenAPI 3.0+ en docs/openapi.yaml`
2. `[Taller API/E2E] Crear colección versionada de Bruno en bruno/ (entorno Local + casos felices y error)`
3. `[Taller API/E2E] Implementar pruebas E2E de caja negra (ciclo CRUD completo + 400/404) e integrar en CI`
4. `[Taller API/E2E] Configurar despliegue continuo de documentación viva en GitHub Pages (.github/workflows/docs.yml)`

---

## 6. Definition of Done (DoD) y Sustentación (10 min)

Antes de la sustentación grupal, verificamos en **los 5 repositorios** (4 individuales + 1 grupal):
- [ ] **Documentación Viva (GitHub Pages):** URL pública accesible mostrando Swagger UI / Redoc / Scalar con todos los endpoints, esquemas, ejemplos y códigos de error.
- [ ] **Colección Bruno en Git:** carpeta `/bruno` versionada con entorno `Local.bru` y peticiones ejecutables al clonar sin configuración manual compleja.
- [ ] **Pruebas E2E en Pipeline:** ejecución en verde en GitHub Actions probando flujos CRUD completos y errores (`400`, `404`) contra la API real.
- [ ] **Trazabilidad en GitHub:** Issues cerrados mediante PRs desde ramas `feature/*` revisados por pares.
- [ ] **Demo en vivo (10 min):** navegación por GitHub Pages, ejecución rápida de peticiones en Bruno y evidencia del pipeline E2E en GitHub Actions.
