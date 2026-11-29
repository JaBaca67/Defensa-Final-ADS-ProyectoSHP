# CU-07 · Mostrar panel de progreso (RF-07)

Diagrama de casos de uso del RF-07 · Modelo de uso personal del SHP · Notación según Kendall y Kendall · Enterprise Architect 13.5

- Proyecto: `feap/01-casos-de-uso-rf07_v1.feap` → paquete **RF-07 Mostrar panel de progreso** → diagrama **CU-07 Mostrar panel de progreso**
- Imagen: `pdf/01-casos-de-uso-rf07_v1.pdf`

## Elementos del diagrama

| Elemento | Tipo | Descripción |
|---|---|---|
| SHP - Panel de progreso | Límite del sistema | Alcance del RF-07. |
| Estudiante | Actor | Estudiante de la UAM que lleva el control personal de sus horas. |
| Mostrar panel de progreso | Caso de uso principal | Muestra el avance de horas por categoría y en total. |
| Iniciar sesión | Caso de uso independiente | Autenticación con la cuenta institucional. Es la **precondición** del panel, no un paso de él. |
| Calcular progreso | Caso de uso incluido | Suma las horas completadas y pendientes, y calcula las faltantes, el % y el color. |
| Consultar metas del semestre | Caso de uso incluido | Obtiene las horas objetivo por categoría del semestre vigente. |
| Consultar actividades del semestre | Caso de uso incluido | Obtiene las actividades Pendientes y Completadas (sin borradores). |
| Sugerir configurar metas | Caso de uso de extensión | Se activa si el estudiante no tiene metas configuradas. |
| Ver detalle por categoría | Caso de uso de extensión | Se activa si el estudiante elige una barra. |

## Relaciones (Kendall y Kendall)

| Relación | Tipo | Por qué |
|---|---|---|
| Estudiante — Mostrar panel de progreso | Comunica (asociación) | El estudiante inicia el caso de uso. |
| Estudiante — Iniciar sesión | Comunica (asociación) | El estudiante se autentica antes de usar el sistema. **No** se usa «include» porque iniciar sesión no forma parte de mostrar el panel: es su precondición. |
| Mostrar panel → Calcular progreso | «include» | Siempre ocurre: sin cálculo no hay nada que mostrar. |
| Calcular progreso → Consultar metas del semestre | «include» | El % se calcula contra la meta. |
| Calcular progreso → Consultar actividades del semestre | «include» | Las horas salen de las actividades. |
| Sugerir configurar metas → Mostrar panel | «extend» `[sin metas]` | Comportamiento opcional que solo ocurre si no hay metas. |
| Ver detalle por categoría → Mostrar panel | «extend» `[elige una categoría]` | Comportamiento opcional que lo decide el estudiante. |

## Escenario del caso de uso

| Campo | Contenido |
|---|---|
| **Nombre del caso de uso** | Mostrar panel de progreso |
| **ID única** | CU-07 |
| **Área** | Seguimiento de horas del estudiante |
| **Actor(es)** | Estudiante |
| **Participante(s)** | Sistema (cálculo de progreso) |
| **Nivel** | Azul (objetivo del usuario) |
| **Descripción** | Al iniciar sesión, el sistema muestra al estudiante su avance de horas del semestre vigente por categoría y en total: horas completadas, pendientes y faltantes, % de cumplimiento y una barra de color. |
| **Evento activador** | El estudiante inicia sesión correctamente o regresa a la pantalla principal. |
| **Tipo de activador** | Externo |

**Pasos realizados (ruta principal)**

| # | Paso | Información para el paso |
|---|---|---|
| 1 | El sistema obtiene las metas del semestre vigente. | Semestre, categoría, horas objetivo |
| 2 | El sistema obtiene las actividades del semestre (sin borradores). | Fecha, horas, categoría y estado de cada actividad |
| 3 | Para cada categoría, el sistema suma las horas completadas y pendientes, y calcula las faltantes y el %. | Horas completadas, pendientes, faltantes, % |
| 4 | El sistema asigna el color de cada barra: rojo < 50 %, amarillo 50–89 %, verde ≥ 90 %. | %, color |
| 5 | El sistema calcula el total general. | Totales |
| 6 | El sistema muestra el panel con las barras y los accesos a *Registrar actividad* y *Generar reporte*. | — |

**Rutas alternativas**
- **1a. Sin metas configuradas:** se muestran solo las horas acumuladas, sin % ni color, y se sugiere configurar las metas (extiende: *Sugerir configurar metas*).
- **2a. Sin actividades:** las barras se muestran en 0.
- **6a. El estudiante elige una categoría:** se muestra su detalle (extiende: *Ver detalle por categoría*).

| Campo | Contenido |
|---|---|
| **Precondiciones** | El estudiante inició sesión con su cuenta institucional (caso de uso *Iniciar sesión*). |
| **Postcondiciones** | El estudiante visualizó su progreso actualizado. No se modifica ningún dato. |
| **Suposiciones** | Las categorías de horas son fijas (5). Solo se consideran actividades Pendientes y Completadas del semestre vigente. |
| **Requerimientos cumplidos** | RF-07 Mostrar panel de progreso |
| **Cuestiones pendientes** | Ninguna |
| **Prioridad** | Alta |
| **Riesgo** | Medio |

## Fórmulas que usa *Calcular progreso*

- Horas faltantes = meta − horas completadas (mínimo 0)
- % de cumplimiento = horas completadas ÷ meta × 100
