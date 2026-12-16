# EPN Event Manager — Mantenimiento y Calidad

Repositorio grupal del equipo (**Emilio, Karen, Mateo y Jhair**) en la organización [`epn-ces-grupo-2026B`](https://github.com/epn-ces-grupo-2026B).

---

## Taller Actual: Contratos de API, Pruebas E2E y Documentación Viva

Para empezar desde el primer día, revisa la guía completa con la estructura, reglas de PR, revisión cruzada y entregables individuales/grupales:

👉 **[Ver Guía Completa del Taller (`GUIA-TALLER-API-E2E.md`)](./GUIA-TALLER-API-E2E.md)**

### Resumen de Issues Asignados ([Project #1 — Sprint Board](https://github.com/orgs/epn-ces-grupo-2026B/projects/1))

| Responsable | Issue | Alcance | Rama sugerida |
|---|---|---|---|
| **Emilio** (`Emilio-Camino`) | [#16](https://github.com/epn-ces-grupo-2026B/epn-event-manager-mantenimiento/issues/16) | Base `docs/openapi.yaml`, `bruno/`, `test/e2e/`, CI (E2E + lint) y CD GitHub Pages | `feature/infra-openapi-bruno-e2e-pages` |
| **Emilio** (`Emilio-Camino`) | [#17](https://github.com/epn-ces-grupo-2026B/epn-event-manager-mantenimiento/issues/17) | OpenAPI, Bruno y E2E de `POST /events` | `feature/events-post-openapi-bruno-e2e` |
| **Karen** (`2005Kamt`) | [#18](https://github.com/epn-ces-grupo-2026B/epn-event-manager-mantenimiento/issues/18) | OpenAPI, Bruno y E2E de `GET /health`, `GET /` y rutas `404` | `feature/health-openapi-bruno-e2e` |
| **Mateo** (`Mateo-Aguirre-04`) | [#19](https://github.com/epn-ces-grupo-2026B/epn-event-manager-mantenimiento/issues/19) | OpenAPI, Bruno y E2E de `GET /events` y `GET /events/source/:source` | `feature/events-source-openapi-bruno-e2e` |
| **Jhair** (`Jahir13`) | [#20](https://github.com/epn-ces-grupo-2026B/epn-event-manager-mantenimiento/issues/20) | OpenAPI, Bruno y E2E de `GET /events/entity/:entity` y `GET /stats` | `feature/stats-entity-openapi-bruno-e2e` |

### Tableros y Plantilla Individual

- **Sprint Board Grupal (Scrum):** [EPN Event Manager — Sprint Board](https://github.com/orgs/epn-ces-grupo-2026B/projects/1)
- **Kanban de CRUDs Personales:** [CRUDs Personales — Kanban del Equipo](https://github.com/orgs/epn-ces-grupo-2026B/projects/3) *(ver Issues [#9](https://github.com/epn-ces-grupo-2026B/PokeCare/issues/9)–[#12](https://github.com/epn-ces-grupo-2026B/PokeCare/issues/12) de `PokeCare` como plantilla para tu CRUD personal)*

---

## Código Fuente de la Aplicación

El servicio NestJS se encuentra en [`epn-event-manager/`](./epn-event-manager) — consulta [`epn-event-manager/README.md`](./epn-event-manager/README.md) para instrucciones de instalación, ejecución y pruebas.
