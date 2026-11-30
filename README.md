# Defensa-Final-ADS-ProyectoSHP

Proyecto final de **Análisis y Diseño de Sistemas**: 8 diagramas UML del sistema SHP.

## Presentación de la defensa

Guía de la presentación (Canva): <https://canva.link/32fuvqh7rifmamq>

Las imágenes de cada diagrama para las diapositivas están en la carpeta `imagenes-png/` de cada tipo de diagrama.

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
└── documento-final/           ← documento final de la defensa (la presentación está en Canva, ver arriba)
```

Cada carpeta de diagrama tiene:

- `modelo-ea/` → el archivo .feap de Enterprise Architect, uno por RF (o uno solo en los diagramas globales)
- `documentacion-pdf/` → el reporte PDF que genera Enterprise Architect (incluye la imagen del diagrama y la descripción de sus elementos)
- `imagenes-png/` → la imagen del diagrama en PNG, exportada del mismo `.feap` (para la presentación)

## Los 8 diagramas

| # | Diagrama | Carpeta | Responsable | Estado |
|---|---|---|---|---|
| 1 | Casos de uso | [01-casos-de-uso](diagramas/01-casos-de-uso/) | Cada integrante, su RF | 🟨 En corrección |
| 2 | Clases y sus relaciones | [02-clases](diagramas/02-clases/) | Javier Suazo | 🟨 En corrección |
| 3 | Comunicación (Colaboración) | [03-comunicacion](diagramas/03-comunicacion/) | Cada integrante, su RF | 🟨 En corrección |
| 4 | Secuencia | [04-secuencia](diagramas/04-secuencia/) | Cada integrante, su RF | 🟨 En corrección |
| 5 | Actividades | [05-actividades](diagramas/05-actividades/) | Cada integrante, su RF | 🟨 En corrección |
| 6 | Paquetes | [06-paquetes](diagramas/06-paquetes/) | José Baca | ✅ Terminado |
| 7 | Componentes | [07-componentes](diagramas/07-componentes/) | José Baca | ✅ Terminado |
| 8 | Despliegue | [08-despliegue](diagramas/08-despliegue/) | Javier Suazo | 🟨 En corrección (nombre del archivo) |

Estados: ⬜ Pendiente · 🟨 En corrección · ✅ Terminado

### Avance por RF (diagramas individuales)

| RF | Responsable | Casos de uso | Comunicación | Secuencia | Actividades |
|---|---|---|---|---|---|
| RF-03 | Javier Suazo | 🟨 | 🟨 | 🟨 | ✅ |
| RF-04 | José Almendarez | 🟨 | ✅ | 🟨 | 🟨 |
| RF-07 | José Baca | ✅ | ✅ | ✅ | ✅ |
| RF-10 | Maykel Cruz | ✅ | ✅ | ✅ | ✅ |
| RF-12 | Humberto Ruiz | 🟨 | 🟨 | 🟨 | ✅ |

🟨 = subido, pero con correcciones pendientes para que coincida con este README.

Clases, paquetes, componentes y despliegue son globales: un solo diagrama para todo el sistema.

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

El **sistema no es un actor**: es lo que se modela. No se dibuja como actor ni como objeto "Sistema"; lo que hace el sistema (validar, calcular el progreso, generar el PDF) lo hacen sus clases (ver *Clases que debe usar cada diagrama*).

### Datos base

**Categorías de horas (fijas):** Beca laboral · Partidos y eventos · Créditos académicos · Voluntariado · Extracurricular.

**Estados de una actividad personal (los cambia solo el estudiante):**

| Estado | Cuándo | ¿Suma horas? | ¿Editable? |
|---|---|---|---|
| **Borrador** | Faltan datos obligatorios. | No | Sí |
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

Estos son los **5 RF que se usan** en todos los diagramas.

| RF | Nombre | Actor | Qué hace |
|---|---|---|---|
| **RF-03** | **Registrar actividad** | Estudiante | Registra una actividad que hizo, tomándola de la tabla general o escribiéndola él mismo. |
| **RF-04** | **Adjuntar evidencias** | Estudiante | Sube fotos o PDF de la actividad y la marca como Completada. |
| **RF-07** | **Mostrar panel de progreso** | Estudiante | Ve sus horas completadas, pendientes y faltantes por categoría, con barra de color. |
| **RF-10** | **Publicar actividades en la tabla general** | Coordinador | Publica actividades oficiales (anuncios) que los estudiantes pueden tomar. |
| **RF-12** | **Generar reporte consolidado en PDF** | Estudiante | Genera su expediente en PDF con resumen, actividades y evidencias. |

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
6. El sistema guarda la actividad como **Pendiente** y recalcula el progreso.
7. El sistema ofrece adjuntar evidencia ahora (RF-04).

**Flujos alternos:**
- *5a. Faltan datos:* el sistema avisa. El estudiante puede corregir o guardar como **Borrador**, que no suma horas.
- *5b. Horas o fecha inválidas:* el sistema muestra el motivo y no guarda.

#### RF-04 · Adjuntar evidencias
**Descripción:** el estudiante respalda una actividad con fotos o PDF y, cuando ya la respaldó, la marca como completada.
**Datos:** archivo (JPG, PNG o PDF), tomado con la cámara o seleccionado del dispositivo.
**Reglas:**
- Máximo 5 evidencias por actividad, de hasta 10 MB cada una.
- Las imágenes se comprimen antes de subirse (RNF-05).
- Para marcar la actividad como **Completada** se necesita al menos 1 evidencia.
- Solo se adjunta a actividades en estado Borrador o Pendiente, pero solo una actividad **Pendiente** se puede finalizar (un Borrador primero debe completar sus datos).

**Flujo principal:**
1. El estudiante abre una actividad Pendiente y elige *Adjuntar evidencia*.
2. Elige el origen: *cámara* o *archivo*.
3. El sistema comprime la imagen (si es foto) y valida el formato y el tamaño.
4. El sistema muestra una vista previa y el estudiante confirma.
5. El sistema guarda la evidencia y la asocia a la actividad.
6. El estudiante puede repetir desde el paso 2 (hasta 5 archivos).
7. El estudiante elige *Finalizar actividad*. El sistema verifica que haya al menos 1 evidencia, cambia el estado a **Completada** y recalcula el progreso.

**Flujos alternos:**
- *3a. Formato o tamaño no válido, o ya hay 5 archivos:* el sistema muestra el motivo y no guarda.
- *4a. El estudiante no confirma la vista previa:* el archivo se descarta.
- *7a. El estudiante no finaliza:* la actividad queda Pendiente con sus evidencias.

#### RF-07 · Mostrar panel de progreso
**Descripción:** al iniciar sesión, el estudiante ve cuánto lleva y cuánto le falta en cada categoría.
**Datos que muestra:** por categoría y en total, las horas completadas, pendientes y faltantes, el % de cumplimiento y una barra de color.
**Reglas:** las fórmulas y colores de la sección *Datos base*. Los borradores no se cuentan. Se muestran solo los datos del semestre vigente.

**Flujo principal:**
1. El estudiante inicia sesión.
2. El sistema obtiene las metas del semestre y las actividades del estudiante.
3. El sistema calcula el progreso por categoría y el total.
4. El sistema muestra las barras con su color y los accesos a *Registrar actividad* y *Generar reporte*.

**Flujos alternos:**
- *2a. No tiene metas configuradas:* el sistema muestra solo las horas acumuladas, sin % ni color, y sugiere configurar las metas.
- *2b. No tiene actividades:* las barras se muestran en 0.
- *4a. El estudiante elige una categoría:* el sistema muestra el detalle de esa categoría (horas completadas, pendientes y faltantes).

#### RF-10 · Publicar actividades en la tabla general
**Descripción:** el coordinador publica actividades oficiales (anuncios) que cualquier estudiante puede tomar para registrar.
**Datos:** título, descripción, categoría y horas equivalentes (obligatorios) · fecha de la actividad (opcional). El sistema agrega la fecha de publicación y el estado activa.
**Reglas:**
- Horas equivalentes mayores a 0 y no más de 24.
- La categoría debe ser una de las 5 fijas.
- La tabla general es visible para **todos** los estudiantes. El coordinador **no** ve quién tomó cada actividad ni sus registros.
- Editar o desactivar una actividad **no cambia** los registros que los estudiantes ya hicieron.

**Flujo principal:**
1. El coordinador inicia sesión y ve la tabla general.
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
3. El sistema reúne sus datos, calcula el resumen y ordena las actividades por fecha.
4. El sistema genera el PDF con las evidencias como anexo.
5. El sistema muestra el reporte y ofrece *Descargar*.

**Flujos alternos:**
- *3a. No hay actividades en el período:* el sistema avisa y no genera el PDF.

---

### Clases que debe usar cada diagrama

Los objetos de los diagramas de comunicación y secuencia **deben ser instancias de estas clases**, y los mensajes, **operaciones de estas clases**. Así todos los diagramas cuentan la misma historia. El diagrama de clases dibuja **exactamente** estas clases, con estos nombres, atributos, operaciones y relaciones; no agrega otras (por ejemplo, gestores o servicios extra).

| Clase | Tipo | Responsabilidad | Atributos principales |
|---|---|---|---|
| `Usuario` (abstracta) | entity | Datos comunes e inicio de sesión. La heredan `Estudiante` y `Coordinador`. | id, nombre, correoInstitucional, activo |
| `Estudiante` | entity | Registra actividades, configura metas y genera reportes. | carnet, carrera, tipoBeca |
| `Coordinador` | entity | Publica actividades en la tabla general. **No se relaciona con `Actividad`.** | (los de `Usuario`) |
| `ActividadOficial` | entity | Actividad publicada en la tabla general (el "anuncio"). | titulo, descripcion, horasEquivalentes, fechaActividad [0..1], fechaPublicacion, activa |
| `Actividad` | entity | Registro personal del estudiante, con estado. Puede basarse en una `ActividadOficial`. | nombre, fecha, horas, horario [0..1], descripcion [0..1], estado : EstadoActividad |
| `Evidencia` | entity | Foto o PDF de una actividad (composición con `Actividad`). | nombreArchivo, tipo (JPG, PNG o PDF), tamanoBytes, fechaRegistro |
| `Categoria` | entity | Una de las 5 categorías de horas. | nombre |
| `Semestre` | entity | Período académico al que pertenecen metas, actividades y reportes. | periodo, fechaInicio, fechaFin, vigente |
| `MetaSemestral` | entity | Horas objetivo por categoría y semestre. | horasObjetivo |
| `Reporte` | entity | PDF consolidado del estudiante. | fechaGeneracion, archivoPDF |
| `EstadoActividad` | enumeration | BORRADOR, PENDIENTE, COMPLETADA. | — |
| `ServicioProgreso` | control | Calcula horas completadas, pendientes, faltantes, % y color. | — |
| `PanelPrincipal` | boundary | Pantalla principal del usuario (estudiante o coordinador). | — |

**Relaciones (con multiplicidad):**
- `Estudiante` y `Coordinador` heredan de `Usuario`.
- `Estudiante` 1 — 0..* `Actividad` (realiza).
- `Actividad` 1 ◆— 0..5 `Evidencia` (composición: si se borra la actividad, se borran sus evidencias).
- `Actividad` 0..* — 1 `Categoria` · `Actividad` 0..* — 1 `Semestre` · `Actividad` 0..* — 0..1 `ActividadOficial` (basada en).
- `Coordinador` 1 — 0..* `ActividadOficial` (publica) · `ActividadOficial` 0..* — 1 `Categoria`.
- `Estudiante` 1 — 0..* `MetaSemestral` (configura) · `MetaSemestral` 0..* — 1 `Categoria` · `MetaSemestral` 0..* — 1 `Semestre`.
- `Estudiante` 1 — 0..* `Reporte` (genera) · `Reporte` 0..* — 1 `Semestre`.
- Dependencias («usa»), que permiten los enlaces de los diagramas de comunicación:
  - `PanelPrincipal` usa `Estudiante`, `Coordinador`, `Actividad`, `Evidencia`, `ActividadOficial`, `Reporte` y `ServicioProgreso`.
  - `ServicioProgreso` usa `MetaSemestral` y `Actividad`.
  - `Reporte` usa `ServicioProgreso` (reutiliza el cálculo del progreso).
- En un diagrama de comunicación, cada línea entre dos objetos debe corresponder a una de estas relaciones.

| RF | Operaciones (mensajes) |
|---|---|
| RF-03 | `PanelPrincipal.mostrarTablaGeneral()` · `Estudiante.agregarActividadOficial(oficial)` · `PanelPrincipal.capturarActividad()` · `Estudiante.registrarActividad()` · `Actividad.validarObligatorios()` · `Actividad.registrar()` · `Actividad.guardarBorrador()` · `ServicioProgreso.calcularProgreso(estudiante, semestre)` (recalcular) |
| RF-04 | `Evidencia.comprimir()` · `Evidencia.previsualizar()` · `Evidencia.adjuntar()` · `Actividad.cambiarEstado(COMPLETADA)` · `ServicioProgreso.calcularProgreso(estudiante, semestre)` (recalcular) |
| RF-07 | `ServicioProgreso.calcularProgreso(estudiante, semestre)` · `MetaSemestral.obtenerMetas(estudiante, semestre)` · `Actividad.obtenerHorasPorCategoria(estudiante, semestre)` · `PanelPrincipal.mostrarProgreso(avance)` |
| RF-10 | `Coordinador.publicarActividadOficial(titulo, descripcion, categoria, horas)` · `ActividadOficial.publicar()` · `ActividadOficial.editar()` · `ActividadOficial.desactivar()` |
| RF-12 | `Estudiante.generarReporte(semestre)` · `Reporte.generar()` · `ServicioProgreso.calcularProgreso(estudiante, semestre)` · `Reporte.exportarPDF()` · `Reporte.descargar()` |

Cada operación va en la clase que indica su prefijo; en el diagrama de clases, cada clase lleva todas las operaciones que aparecen aquí con su nombre.

### Cómo se dibuja cada diagrama (para que todos se vean igual)

- **Nombre del diagrama dentro de EA:** `CU-XX`, `DC-XX`, `DS-XX` o `DA-XX` + nombre del RF. Ejemplo: `DC-07 Mostrar panel de progreso`.
- **Casos de uso:**
  - Las relaciones «include» y «extend» se trazan con la herramienta **Include** / **Extend** de EA, no con Dependency ni escribiendo el estereotipo a mano.
  - «include» va del caso base al incluido; «extend» va del caso que extiende **hacia** el caso base y lleva su condición. Ejemplo: `[sin metas]`.
  - *Iniciar sesión* puede aparecer solo como caso de uso independiente, unido al actor con una asociación simple; no se conecta al caso del RF con Dependency, Realization ni «include».
- **Comunicación y secuencia del mismo RF:** mismos objetos y mismos mensajes, en el mismo orden.
  - Los objetos son rectángulos con el nombre de la instancia en minúscula (`panelPrincipal`, `actividad`), sin íconos.
  - Los mensajes son operaciones de la tabla de arriba, con paréntesis. El actor solo puede enviar acciones de usuario a `panelPrincipal` (por ejemplo, `seleccionarGenerarReporte()`), nunca frases.
  - En comunicación, los mensajes se numeran 1, 1.1, 1.2…
  - En secuencia, las respuestas se dibujan con línea punteada (Return).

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

1. Antes de subir algo, hacer `git pull` para traer los cambios de los demás.
2. Cada diagrama va en la carpeta de su tipo: el `.feap` en `modelo-ea/`, su reporte en `documentacion-pdf/` y su imagen en `imagenes-png/`.
3. Nombres (iguales para el `.feap`, el `.pdf` y el `.png`): Casos de uso → `Caso de uso RF-XX`; Comunicación → `Diagrama de Comunicación RF-XX`; Secuencia → `Diagrama de Secuencia RF-XX`; Actividades → `Diagrama de Actividades RF-XX`; globales → `Diagrama de Clases SHP`, `Diagrama de Paquetes SHP`, `Diagrama de Componentes SHP`, `Diagrama de Despliegue SHP`. Ejemplos con RF-07: `Caso de uso RF-07.feap` y `Caso de uso RF-07.pdf`; `Diagrama de Comunicación RF-07.feap` y `Diagrama de Comunicación RF-07.pdf`; `Diagrama de Secuencia RF-07.feap` y `Diagrama de Secuencia RF-07.pdf`; `Diagrama de Actividades RF-07.feap` y `Diagrama de Actividades RF-07.pdf`.
   El nombre del archivo debe ser exactamente ese (por ejemplo, el despliegue es `Diagrama de Despliegue SHP.feap`, no `SHP_VistaDespliegue.feap`). No se suben `.xmi`.
4. Un `.feap` por diagrama, guardado en Enterprise Architect 13.5 o superior. No subir `.EAP`, `.ldb` ni copias `_v1`, `_v2`: al corregir, se reemplaza el mismo archivo.
5. El reporte se genera en Enterprise Architect: clic derecho en el paquete del diagrama → Documentation → Generate Documentation (F8) → formato PDF → Generate. Ese PDF es la documentación; no hace falta Word aparte.
   La imagen se exporta con el diagrama abierto: clic derecho en el fondo del diagrama → *Save Image to File* → formato PNG. Al corregir un diagrama, se vuelven a generar su PDF y su PNG.
6. Solo se suben los 5 RF de la tabla de requerimientos (RF-03, RF-04, RF-07, RF-10, RF-12).
7. Al terminar un diagrama, actualizar la tabla de avance.
