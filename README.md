# Seguimiento Ambiental Ferroviario

Plataforma de seguimiento de trámites y condicionantes ambientales (SEMARNAT/DGIRA)
de los proyectos ferroviarios de la ARTF.

## Cómo se usa

Abrir **`Seguimiento-Ambiental-Ferroviario.html`**. Es un solo archivo: lleva dentro
sus estilos, sus tipografías, Leaflet y todos los datos. No necesita internet,
ni servidor, ni instalación.

Si el repositorio está publicado con GitHub Pages, la raíz del sitio redirige
a ese archivo.

## Qué contiene

| Pestaña | Para qué sirve |
|---|---|
| Tablero | Vencimientos próximos y lo que está vencido |
| Proyectos | 5 proyectos y sus 15 trámites (MIA-R, exenciones, modificaciones, CONAGUA) |
| Matriz | Cumplimiento de cada condicionante **por segmento de obra y consorcio** |
| Documentos | Acuses y oficios cargados |
| Obligaciones | Las 61 condicionantes con su plazo y su estado |
| Calendario | Vencimientos por mes, con días inhábiles del DOF |
| Catálogos | Tipos, dependencias, consorcios y demás listas editables |

Desde la ficha de cada trámite hay un botón **Resolutivo PDF** que abre el oficio
original guardado en las carpetas de este repositorio.

## Dónde se guardan los datos

En el navegador de cada persona (`localStorage`), bajo la clave
`seg-amb-ferroviario-v1`. Los cambios **no se comparten** entre computadoras ni
entre navegadores: cada quien ve lo suyo sobre la misma información de arranque.

## Carpetas

Cada carpeta guarda los resolutivos de un proyecto, tal como los emitió la DGIRA:

- `AIFA. Pachuca/`
- `CDMX-Querétaro/`
- `Querétaro - Irapuato/`
- `Saltillo - Nuevo Laredo/`

## Pendiente

- Los estados de la **Matriz** se derivaron del texto de la hoja de seguimiento,
  no de su código de colores. Están marcados como provisionales dentro de la app.
- Faltan en las carpetas los resolutivos DG-05286-25, DG-03847-25, DG-05053-25
  y el título de concesión de CONAGUA.
