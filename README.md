# exportaciones-cafe
## Obtención de datos

Los datos se obtuvieron del Ministerio de Desarrollo Agrario y Riego del Perú (MIDAGRI), a través de su plataforma [SICOEXA](https://sicoexa.midagri.gob.pe/SICOEXA/).

Se descargaron los registros de exportaciones correspondientes a las subpartidas arancelarias relacionadas con el café, desde enero de 2016 hasta octubre de 2026, último mes disponible al momento de la recopilación de los datos.

Las subpartidas consideradas comprenden café sin tostar, café tostado y productos derivados del café.

| Subpartida | Descripción | Categoría |
|---|---|---|
| `0901111000` | Café sin tostar, sin descafeinar, para siembra | Café sin tostar |
| `0901119000` | Café sin tostar, sin descafeinar, los demás | Café sin tostar |
| `0901120000` | Café sin tostar, descafeinado | Café sin tostar |
| `0901211000` | Café tostado, sin descafeinar, en grano | Café tostado |
| `0901212000` | Café tostado, sin descafeinar, molido | Café tostado |
| `0901220000` | Café tostado, descafeinado | Café tostado |
| `0901900000` | Los demás productos de café, incluidas cáscaras y cascarillas | Derivados |
| `2101110000` | Extractos, esencias y concentrados de café | Derivados |
| `2101120000` | Preparaciones a base de extractos, esencias, concentrados o café | Derivados |

## Limpieza de datos (`01_limpieza_datos.ipynb`)

**Actividades realizadas:**
- Normalización de nombres de columnas y destinos.
- Corrección de caracteres especiales y tildes.
- Conversión de tipos de datos (numéricos y fechas).
- Creación de la columna `Fecha`.
- Clasificación de exportaciones por tipo de café (café sin tostar, café tostado y derivados).

**Verificaciones:**
- Valores nulos y registros duplicados.
- Consistencia de tipos de datos.
- Validación de años y meses.
- Identificación de valores negativos.
- Revisión de partidas sin clasificar.

**Resultado:** dataset limpio y estructurado, guardado en `data/cleaned/`, listo para el análisis exploratorio.