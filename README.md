# Análisis de Ventas 2023 – Power BI

Proyecto final del Módulo 2. Informe en Power BI que analiza las ventas de una cadena de tiendas de mejoramiento del hogar en Chile (20.000 ventas, 200 productos, 50 tiendas).

## Objetivo

Responder con un solo vistazo:
- ¿Cuánto vendimos, cuánto nos costó y cuánto ganamos (margen)?
- ¿Cómo cambian las ventas mes a mes?
- ¿Qué categorías y qué zonas venden más?

## Datos de origen

| Archivo | Contenido |
|---|---|
| `HechoVentas.csv` | 20.000 ventas: ID_Venta, ID_Producto, ID_Tienda, Fecha, Cantidad, Precio, Costo, Total_Venta |
| `DimProductos.xlsx` | Catálogo de 200 productos con su categoría |
| `DimTiendas.xlsx` | 50 tiendas con ciudad y zona |

## Limpieza de datos (Power Query)

| Tabla | Problema | Solución |
|---|---|---|
| Productos | 206 filas para 200 IDs (duplicados) | Quitar duplicados por `ID_Producto` |
| Productos | Categorías con mayúsculas/minúsculas mezcladas | Texto en mayúsculas, recortar espacios y limpiar → 7 categorías |
| Productos | 3 valores nulos | Se dejan tal cual (no afectan las medidas) |
| Tiendas | Encabezado en la fila 2 y 54 filas para 50 tiendas | Subir encabezados y quitar duplicados por `ID_Tienda` |
| Tiendas | Ciudades mal escritas (ej. "SERENA") | Reemplazar valores con coincidencia exacta de celda → 5 ciudades, 3 zonas |
| Ventas | Valores negativos | Valor absoluto |
| Ventas | 200 filas sin `Precio` | `Precio = Total_Venta / Cantidad` (columna condicional) |
| Ventas | Decimales con punto leídos como miles (×10) | Configuración regional del archivo en **Inglés (Estados Unidos)** |

## Modelo de datos

Esquema estrella: **Ventas** (hechos) conectada a **Productos**, **Tiendas** y **Calendario**, todas con relación 1 a muchos y filtro en una dirección.

La tabla `Calendario` se crea con DAX y se marca como tabla de fechas:

```DAX
Calendario =
ADDCOLUMNS(
    CALENDAR(MIN(Ventas[Fecha]), MAX(Ventas[Fecha])),
    "Año", YEAR([Date]),
    "Mes N", MONTH([Date]),
    "Mes", FORMAT([Date], "mmmm"),
    "Trimestre", "T" & QUARTER([Date])
)
```

La columna `Mes` se ordena por `Mes N` para que los meses salgan en orden de calendario.

## Medidas

```DAX
Ventas Totales = SUM(Ventas[Total_Venta])
Costo Total    = SUMX(Ventas, Ventas[Cantidad] * Ventas[Costo])
Margen         = [Ventas Totales] - [Costo Total]
Margen %       = DIVIDE([Margen], [Ventas Totales])
```

`Costo` es por unidad, por eso se multiplica por `Cantidad` con `SUMX`.

## Resultados de control

| Indicador | Valor |
|---|---|
| Ventas Totales | $1.925.404.513 |
| Costo Total | $1.236.705.011 |
| Margen | $688.699.502 |
| Margen % | 35,77 % |

Hallazgos principales:
- **Zona:** Centro ($897,9 M) > Norte ($530,2 M) > Sur ($497,3 M).
- **Categoría:** Jardinería es la que más vende ($334,9 M); Baño la que menos ($221,5 M).
- **Mes:** agosto es el mejor ($171,3 M) y diciembre el más bajo ($153,5 M).

## Contenido del informe

- Segmentador por **Zona**
- 4 tarjetas: Ventas Totales, Costo Total, Margen y Margen %
- Barras: ventas por **Mes**
- Barras: ventas por **Categoría**
- Circular: ventas por **Zona**

## Estructura del repositorio

```
├── Proyecto final módulo 2.pbix
├── data/
│   ├── HechoVentas.csv
│   ├── DimProductos.xlsx
│   └── DimTiendas.xlsx
├── img/
│   └── dashboard.png
└── README.md
```

## Cómo abrirlo

1. Clonar el repositorio.
2. Abrir el `.pbix` con Power BI Desktop.
3. Si las rutas de los archivos cambian: *Transformar datos → Configuración de origen de datos* y apuntar a la carpeta `data/`.

## Herramientas

Power BI Desktop · Power Query · DAX
