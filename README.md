# Defensa-Final-ADS-ProyectoSHP

Proyecto final de **Análisis y Diseño de Sistemas**: 8 diagramas UML del sistema SHP.

## Estructura

```
Defensa-Final-ADS-ProyectoSHP/
├── README.md                  ← este archivo (referencia general)
├── diagramas/
│   ├── 01-casos-de-uso/
│   ├── 02-clases/
│   ├── 03-comunicacion/       ← comunicación = colaboración
│   ├── 04-secuencia/
│   ├── 05-actividades/
│   ├── 06-paquetes/
│   ├── 07-componentes/
│   └── 08-despliegue/
└── documento-final/           ← documento/presentación de la defensa
```

Cada carpeta de diagrama tiene:

- `feap/` → el archivo .feap del diagrama
- `pdf/` → la imagen del diagrama exportada en PDF
- `documentacion/` → la documentación del diagrama

## Los 8 diagramas

| # | Diagrama | Carpeta | Responsable | Estado |
|---|---|---|---|---|
| 1 | Casos de uso | [01-casos-de-uso](diagramas/01-casos-de-uso/) | | ⬜ Pendiente |
| 2 | Clases y sus relaciones | [02-clases](diagramas/02-clases/) | | ⬜ Pendiente |
| 3 | Comunicación (Colaboración) | [03-comunicacion](diagramas/03-comunicacion/) | | ⬜ Pendiente |
| 4 | Secuencia | [04-secuencia](diagramas/04-secuencia/) | | ⬜ Pendiente |
| 5 | Actividades | [05-actividades](diagramas/05-actividades/) | | ⬜ Pendiente |
| 6 | Paquetes | [06-paquetes](diagramas/06-paquetes/) | | ⬜ Pendiente |
| 7 | Componentes | [07-componentes](diagramas/07-componentes/) | | ⬜ Pendiente |
| 8 | Despliegue | [08-despliegue](diagramas/08-despliegue/) | | ⬜ Pendiente |

Estados: ⬜ Pendiente · 🟨 En progreso · ✅ Terminado

---

## Requerimientos que se modelan

> **Esta sección es la referencia única.** Antes de dibujar cualquier diagrama, revisa que diga lo mismo que esta tabla: actor, datos, reglas y estados. Si un diagrama y esta sección no coinciden, se corrige el diagrama.

### Modelo del sistema: uso personal

- El SHP es un **expediente personal**. Cada estudiante registra y controla **sus propias** horas, y nadie más ve sus registros.
- El **coordinador no valida, no aprueba y no rechaza** horas ni actividades, y **no ve** los registros de los estudiantes.
- La **única función del coordinador** es **publicar actividades en la tabla general**: anuncios de actividades oficiales con su categoría y horas equivalentes.
- El estudiante puede **tomar una actividad de la tabla general** para registrarla (se autocompletan los datos) o **registrar una actividad propia**.

### Actores

| Actor | Qué hace en el sistema |
|---|---|
| **Estudiante** | Registra actividades, adjunta evidencias, marca sus actividades como completadas, ve su progreso y genera su reporte PDF. |
| **Coordinador** | Publica, edita y desactiva actividades en la tabla general. Nada más. |
| **Sistema** (no es actor humano) | Valida datos, calcula el progreso y genera el PDF. |

### Datos base

**Categorías de horas (fijas):** Beca laboral · Partidos y eventos · Créditos académicos · Voluntariado · Extracurricular.

**Estados de una actividad personal (los cambia solo el estudiante):**

| Estado | Cuándo | ¿Suma horas? | ¿Editable? |
|---|---|---|---|
| **Borrador** | Faltan datos obligatorios (RF-05). | No | Sí |
| **Pendiente** | Datos completos, pero todavía sin evidencia o sin finalizar. | Sí, como **pendientes** | Sí |
| **Completada** | Tiene al menos 1 evidencia y el estudiante la finalizó. | Sí, como **completadas** | No |

Transiciones válidas: `Borrador → Pendiente → Completada`. No se puede volver atrás desde *Completada*.

**Cálculo del progreso (por categoría y total):**
- Horas completadas = suma de las actividades *Completadas*.
- Horas pendientes = suma de las actividades *Pendientes*.
- Horas faltantes = meta − horas completadas (mínimo 0).
- % de cumplimiento = horas completadas ÷ meta × 100.
- Color de la barra: rojo si es menor a 50 %, amarillo de 50 a 89 %, verde desde 90 %.

### RF que se modelan

Los **5 RF principales** son los que llevan diagramas de comunicación, secuencia y actividades. Los **RF de apoyo** no llevan diagrama propio: aparecen dentro de los principales como `«include»`, `«extend»` o reglas.

| RF | Nombre | Actor | Tipo | Se relaciona con |
|---|---|---|---|---|
| **RF-03** | **Registrar actividad** | Estudiante | Principal | «include» RF-01 · «extend» RF-05 · usa RF-10 (tabla general) · dispara RF-06 |
| **RF-04** | **Adjuntar evidencias** | Estudiante | Principal | «include» RF-01 · cambia el estado (RF-09) · dispara RF-06 |
| **RF-07** | **Mostrar panel de progreso** | Estudiante | Principal | «include» RF-01 · «include» RF-06 · usa RF-02 (metas) |
| **RF-10** | **Publicar actividades en la tabla general** | Coordinador | Principal | «include» RF-01 · alimenta a RF-03 |
| **RF-12** | **Generar reporte consolidado en PDF** | Estudiante | Principal | «include» RF-01 · «include» RF-06 · «extend» RF-13 |
| RF-01 | Autenticación institucional | Estudiante, Coordinador | Apoyo | Inicio de sesión con correo `@uamv.edu.ni`. |
| RF-02 | Configurar metas semestrales | Estudiante | Apoyo | Una meta de horas por categoría y semestre. Sin meta no hay %. |
| RF-05 | Guardar borrador | Estudiante | Apoyo | Flujo alterno de RF-03. |
| RF-06 | Calcular progreso | Sistema | Apoyo | Fórmulas de la sección anterior. |
| RF-09 | Estados de la actividad | Estudiante / Sistema | Apoyo | Tabla de estados de la sección anterior. |
| RF-13 | Descargar reporte | Estudiante | Apoyo | Flujo opcional de RF-12. |

> **No se modelan:** RF-08 (Consultar historial) y RF-11 (Recordatorios y alertas). Siguen siendo parte del sistema, pero no llevan diagramas.
> **Eliminado:** RF-14 (Catálogo de actividades) quedó **unido a RF-10**, porque publicar un anuncio de actividad y agregarla al catálogo son lo mismo.

---

### Ficha de cada RF principal

#### RF-03 · Registrar actividad
**Descripción:** el estudiante registra una actividad que realizó, tomándola de la tabla general o escribiéndola por su cuenta.
**Datos:** nombre, categoría, fecha y horas (obligatorios) · horario y descripción (opcionales) · actividad oficial de origen (opcional).
**Reglas:**
- Horas mayores a 0 y no más de 24 por registro.
- La fecha no puede ser futura.
- Si viene de la tabla general, el nombre, la categoría y las horas se **autocompletan y no se pueden cambiar**.
- La actividad se guarda en estado **Pendiente**; para pasar a Completada necesita evidencia (RF-04).

**Flujo principal:**
1. El estudiante abre *Registrar actividad* desde el panel.
2. El sistema pregunta el origen: *tabla general* o *actividad propia*.
3. **Tabla general:** el sistema muestra las actividades oficiales activas; el estudiante elige una y el sistema autocompleta el nombre, la categoría y las horas.
   **Actividad propia:** el estudiante escribe el nombre, elige la categoría e ingresa las horas.
4. El estudiante ingresa la fecha y, si quiere, el horario y la descripción.
5. El sistema valida los datos obligatorios, las horas y la fecha.
6. El sistema guarda la actividad como **Pendiente** y recalcula el progreso (RF-06).
7. El sistema ofrece adjuntar evidencia ahora (RF-04).

**Flujos alternos:**
- *5a. Faltan datos:* el sistema avisa. El estudiante puede corregir o guardar como **Borrador** (RF-05), que no suma horas.
- *5b. Horas o fecha inválidas:* el sistema muestra el motivo y no guarda.

#### RF-04 · Adjuntar evidencias
**Descripción:** el estudiante respalda una actividad con fotos o PDF y, cuando ya la respaldó, la marca como completada.
**Datos:** archivo (JPG, PNG o PDF), tomado con la cámara o seleccionado del dispositivo.
**Reglas:**
- Máximo 5 evidencias por actividad, de hasta 10 MB cada una.
- Las imágenes se comprimen antes de subirse (RNF-05).
- Para marcar la actividad como **Completada** se necesita al menos 1 evidencia.
- Solo se adjunta a actividades en estado Borrador o Pendiente.

**Flujo principal:**
1. El estudiante abre una actividad Pendiente y elige *Adjuntar evidencia*.
2. Elige el origen: *cámara* o *archivo*.
3. El sistema comprime la imagen (si es foto) y valida el formato y el tamaño.
4. El sistema muestra una vista previa y el estudiante confirma.
5. El sistema guarda la evidencia y la asocia a la actividad.
6. El estudiante puede repetir desde el paso 2 (hasta 5 archivos).
7. El estudiante elige *Finalizar actividad*. El sistema verifica que haya al menos 1 evidencia, cambia el estado a **Completada** y recalcula el progreso (RF-06).

**Flujos alternos:**
- *3a. Formato o tamaño no válido, o ya hay 5 archivos:* el sistema muestra el motivo y no guarda.
- *4a. El estudiante no confirma la vista previa:* el archivo se descarta.
- *7a. El estudiante no finaliza:* la actividad queda Pendiente con sus evidencias.

#### RF-07 · Mostrar panel de progreso
**Descripción:** al iniciar sesión, el estudiante ve cuánto lleva y cuánto le falta en cada categoría.
**Datos que muestra:** por categoría y en total, las horas completadas, pendientes y faltantes, el % de cumplimiento y una barra de color.
**Reglas:** las fórmulas y colores de la sección *Datos base*. Los borradores no se cuentan. Se muestran solo los datos del semestre vigente.

**Flujo principal:**
1. El estudiante inicia sesión (RF-01).
2. El sistema obtiene las metas del semestre (RF-02) y las actividades del estudiante.
3. El sistema calcula el progreso por categoría y el total (RF-06).
4. El sistema muestra las barras con su color y los accesos a *Registrar actividad* y *Generar reporte*.

**Flujos alternos:**
- *2a. No tiene metas configuradas:* el sistema muestra solo las horas acumuladas, sin % ni color, y sugiere configurar las metas.
- *2b. No tiene actividades:* las barras se muestran en 0.

#### RF-10 · Publicar actividades en la tabla general
**Descripción:** el coordinador publica actividades oficiales (anuncios) que cualquier estudiante puede tomar para registrar.
**Datos:** título, descripción, categoría y horas equivalentes (obligatorios) · fecha de la actividad (opcional). El sistema agrega la fecha de publicación y el estado activa.
**Reglas:**
- Horas equivalentes mayores a 0 y no más de 24.
- La categoría debe ser una de las 5 fijas.
- La tabla general es visible para **todos** los estudiantes. El coordinador **no** ve quién tomó cada actividad ni sus registros.
- Editar o desactivar una actividad **no cambia** los registros que los estudiantes ya hicieron.

**Flujo principal:**
1. El coordinador inicia sesión (RF-01) y ve la tabla general.
2. Elige *Publicar actividad*.
3. Ingresa el título, la descripción, la categoría, las horas equivalentes y, si quiere, la fecha.
4. El sistema valida los datos.
5. El sistema publica la actividad como **activa** y la muestra en la tabla general.

**Flujos alternos:**
- *4a. Datos inválidos:* el sistema muestra el motivo y no publica.
- *Editar:* el coordinador modifica una actividad publicada; los cambios solo aplican a registros futuros.
- *Desactivar:* la actividad deja de aparecer para los estudiantes; los registros anteriores se conservan.

#### RF-12 · Generar reporte consolidado en PDF
**Descripción:** el estudiante obtiene un PDF de su expediente para presentarlo él mismo en la universidad.
**Contenido del PDF:**
- Datos del estudiante: nombre, carnet, carrera y tipo de beca.
- Resumen por categoría: horas completadas, pendientes, meta y %.
- Lista cronológica de actividades con su estado.
- Evidencias como anexo.

**Reglas:** incluye solo las actividades Pendientes y Completadas del período elegido (los borradores no). Se genera con un solo botón.

**Flujo principal:**
1. El estudiante elige *Generar reporte*.
2. Selecciona el período (semestre).
3. El sistema reúne sus datos, calcula el resumen (RF-06) y ordena las actividades por fecha.
4. El sistema genera el PDF con las evidencias como anexo.
5. El sistema muestra el reporte y ofrece *Descargar* (RF-13).

**Flujos alternos:**
- *3a. No hay actividades en el período:* el sistema avisa y no genera el PDF.

---

### Clases que debe usar cada diagrama

Los objetos de los diagramas de comunicación y secuencia **deben ser instancias de estas clases**, y los mensajes, **operaciones de estas clases**. Así todos los diagramas cuentan la misma historia.

| Clase | Tipo | Responsabilidad |
|---|---|---|
| `Usuario` (abstracta) | entity | Datos comunes e inicio de sesión. La heredan `Estudiante` y `Coordinador`. |
| `Estudiante` | entity | Registra actividades, configura metas y genera reportes. |
| `Coordinador` | entity | Publica actividades en la tabla general. **No se relaciona con `Actividad`.** |
| `ActividadOficial` | entity | Actividad publicada en la tabla general (el "anuncio"). |
| `Actividad` | entity | Registro personal del estudiante, con estado. Puede basarse en una `ActividadOficial`. |
| `Evidencia` | entity | Foto o PDF de una actividad (composición con `Actividad`). |
| `Categoria` | entity | Una de las 5 categorías de horas. |
| `MetaSemestral` | entity | Horas objetivo por categoría y semestre. |
| `Reporte` | entity | PDF consolidado del estudiante. |
| `EstadoActividad` | enumeration | BORRADOR, PENDIENTE, COMPLETADA. |
| `ServicioProgreso` | control | Calcula horas, faltantes y %. |
| `PanelPrincipal` | boundary | Pantalla principal del usuario. |

| RF | Operaciones (mensajes) |
|---|---|
| RF-03 | `PanelPrincipal.mostrarTablaGeneral()` · `Estudiante.agregarActividadOficial(oficial)` · `PanelPrincipal.capturarActividad()` · `Estudiante.registrarActividad()` · `Actividad.validarObligatorios()` · `Actividad.registrar()` · `Actividad.guardarBorrador()` |
| RF-04 | `Evidencia.comprimir()` · `Evidencia.adjuntar()` · `Evidencia.previsualizar()` · `Actividad.cambiarEstado(COMPLETADA)` |
| RF-07 | `Estudiante.mostrarPanelPrincipal()` · `PanelPrincipal.mostrarProgreso()` · `ServicioProgreso.sumarHorasPorCategoria()` · `ServicioProgreso.calcularFaltantes()` · `ServicioProgreso.calcularPorcentaje()` |
| RF-10 | `Coordinador.publicarActividadOficial(titulo, descripcion, categoria, horas)` · `ActividadOficial.publicar()` · `ActividadOficial.editar()` · `ActividadOficial.desactivar()` |
| RF-12 | `Estudiante.generarReporte()` · `Reporte.generar()` · `Reporte.exportarPDF()` · `Reporte.descargar()` |

### Qué diagrama lleva cada RF

| Diagrama | Alcance |
|---|---|
| 1. Casos de uso | Un diagrama por cada RF principal (5), con sus «include» y «extend» de apoyo. |
| 2. Clases | **Uno** para todo el sistema (tabla de clases de arriba). |
| 3. Comunicación | Uno por cada RF principal (5). |
| 4. Secuencia | Uno por cada RF principal (5). |
| 5. Actividades | Uno por cada RF principal (5), siguiendo su flujo principal y sus alternos. |
| 6. Paquetes | **Uno** para todo el sistema. |
| 7. Componentes | **Uno** para todo el sistema. |
| 8. Despliegue | **Uno** para todo el sistema. |

---

## Reglas para subir archivos

1. Cada diagrama va **solo en su carpeta**.
2. Nombre de archivo: `NN-nombre-diagrama_vX.ext` (sin espacios ni tildes).
   - Ejemplo: `01-casos-de-uso_v1.feap`, `01-casos-de-uso_v1.pdf`
3. Si hay varios diagramas del mismo tipo (por ejemplo, una secuencia por caso de uso), agregar el nombre del caso:
   - Ejemplo: `04-secuencia-iniciar-sesion_v1.pdf`
4. Siempre subir **el .feap, el PDF y la documentación** del diagrama.
5. Al terminar un diagrama, actualizar su estado en la tabla de arriba.
