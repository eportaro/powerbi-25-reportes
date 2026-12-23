# Distribuidora Valle — Migración ERP y cartera

Caso de demostración con empresa y datos ficticios. Enero–junio 2026, soles sin
IGV. ERP legacy en CSV, ERP nuevo exportado a cabeceras/líneas CSV y Excel de
metas/cartera/equivalencias/ajuste de cierre. Conexión SQL real no ejecutada.

## Abrir

1. Abra `reporte/valle-com-03.pbip` en Power BI Desktop.
2. En Transformar datos → Administrar parámetros, configure **DataFolder** con
   la ruta absoluta de `datos/modelo` de esta copia.
3. Actualice y guarde. Esta copia portable no se ha refrescado en otra PC.

Modelo de tres hechos, cinco dimensiones y ocho relaciones unidireccionales.
26 medidas DAX en cinco carpetas: 23 indicadores y 3 que solo dan color. Dos páginas:
Resultado comercial y Conciliación. Los 23 indicadores se comprobaron en el motor contra
RAW independiente: 98 contextos / 2.262 controles.

Los datos originales se conservan en `datos/fuentes`; el modelo procesado está
en `datos/modelo`. Desktop refresca el modelo procesado, no ejecuta el ETL.
Reglas, definiciones y guía están en `documentacion`. El PBIP es la revisión
visual 3: conserva la distribución de la 2, comprobada en Desktop, y cambia colores por
estado y textos. Falta abrir la 3 en Desktop. PDF/PNG son de una exportación anterior y no
muestran esos cambios.

## English

Fictional ERP migration and account-assignment case. Open the PBIP, set DataFolder
to this package's absolute `datos/modelo` directory, then refresh and save.
The package contains synthetic RAW sources, eight model tables, 26 DAX measures
(23 indicators and 3 that only set colors), two native report pages and the original PDF
export. For the 23 indicators, 98 engine contexts / 2,262 checks match an independent RAW
reconstruction. The portable copy has not been
refreshed on another computer. The PBIP is the third visual revision: it keeps the
Desktop-reviewed layout of the second and changes status colors and wording. The third has
not been opened in Desktop yet. PDF/PNG files come from an earlier export and do not show
those changes.

Publication is handled separately; the gallery card remains `ready:false`.
