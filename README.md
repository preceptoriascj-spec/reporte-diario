# Reporte diario de preceptoría

Formulario web para completar, guardar e imprimir el **Reporte Diario de Preceptoría** del Colegio Sagrado Corazón de Jesús (La Rioja). Es una sola página (`index.html`): no necesita servidor, instalación ni base de datos.

## Qué permite hacer

- **Datos del día:** fecha, curso (1° a 5° año), preceptor/a (lista desplegable) y momento espiritual.
- **Control de asistencia, tardanzas y retiros anticipados:** tabla con autocompletado del nombre del estudiante según el curso elegido, condición (A, T, RA), hora de ingreso y justificación (lista desplegable). Los contadores de ausentes, tardanzas y retiros se calculan solos, y presentes se calcula como total menos ausentes.
- **Dispositivos móviles / celulares:** unidades en guarda, requerimiento docente, docente o espacio y estudiantes que no entregaron el celular.
- **Llamados de atención** y **observaciones generales.**
- **Guardado:** autoguardado de borrador, reportes guardados por fecha y curso, y copia de seguridad en archivo `.json` (descargar y volver a cargar).
- **Salida:** descarga directa en **PDF** (con el logo del colegio) o impresión.
- **Listas de estudiantes:** importación desde Excel (`.xlsx`), CSV o TXT, edición manual y traspaso de todas las listas al año siguiente en el cambio de ciclo (con opción de deshacer).

## Opciones de justificación

Licencia deportiva, Enfermedad, Trámite, Duelo, Turno médico, Motivo personal, Razones particulares, Problema de transporte, Injustificada y Otros (con campo para especificar).

## Cómo usarlo

1. Abrí la página publicada (o el archivo `index.html` en el navegador).
2. En **Listas de estudiantes**, elegí un curso e importá la lista con **Importar listas…** (ver formato más abajo).
3. Completá el reporte del día y tocá **Guardar reporte**.
4. Descargá el **PDF** o imprimilo.
5. De vez en cuando, descargá la **copia de seguridad**.

### Formato de las listas a importar

- **Excel:** una planilla con columnas **Nombre** y **Apellido** (las filas anteriores al encabezado, como «CURSO: 1°Año A», se ignoran). Si el encabezado indica el curso, se asigna solo.
- **CSV / TXT:** un estudiante por línea, o columnas separadas por `;` o tabulación con encabezados Nombre y Apellido.
- Si subís **varios archivos a la vez**, cada uno se guarda en el curso que indique su encabezado o el número con el que empieza su nombre (por ejemplo `1__Año.xlsx` va a 1° año).
- Con **un solo archivo**, los nombres se cargan en el cuadro para revisarlos antes de guardar.

## Privacidad

- Todo se guarda **solo en el navegador** de quien usa la página (`localStorage`). No se envía ningún dato a ningún servidor.
- Por eso los datos **no se comparten entre dispositivos ni entre personas**: para pasarlos, usá la copia de seguridad.
- **Este repositorio no incluye nombres de estudiantes.** Las listas se importan localmente. Si publicás el sitio, no subas planillas con datos de estudiantes al repositorio.
- Si se borran los datos del navegador, se pierden los reportes guardados que no tengan copia de seguridad.

## Publicar en GitHub Pages

1. Creá un repositorio y subí `index.html` y `README.md` a la rama `main`.
2. Entrá a **Settings → Pages**.
3. En **Build and deployment**, elegí **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
4. Guardá. En unos minutos la página queda disponible en `https://<usuario>.github.io/<repositorio>/`.

Nota: un sitio de GitHub Pages es público, aunque el repositorio sea privado en algunos planes. La página incluye `noindex` para que los buscadores no la indexen, pero cualquier persona con el enlace puede abrirla. Como no contiene datos de estudiantes, esto no expone información personal.

## Personalización

Todo está en `index.html`:

| Qué | Dónde buscar |
| --- | --- |
| Preceptores/as | Elemento `<select id="preceptor">` |
| Cursos | Elementos `<select id="curso">` y `<select id="rCurso">` |
| Opciones de justificación | Constante `JUST` al comienzo del script |
| Filas iniciales de la tabla | Ciclo `for(let i=0;i<5;i++)addRow()` |
| Logo | Constante `LOGO` (imagen PNG en base64) |

## Tecnologías

HTML, CSS y JavaScript sin framework, con dos librerías cargadas desde cdnjs:

- [jsPDF](https://github.com/parallax/jsPDF) 2.5.1 para generar el PDF.
- [SheetJS (xlsx)](https://sheetjs.com/) 0.18.5 para leer planillas Excel.

Necesita conexión a internet la primera vez para cargar esas librerías.

## Licencia

Definila según el uso previsto (por ejemplo, MIT) y agregá el archivo `LICENSE`. El logo y el nombre del Colegio Sagrado Corazón de Jesús pertenecen a la institución.
