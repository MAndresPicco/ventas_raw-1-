# ventas_raw-1-
# Script de limpieza – Lenguaje M (Editor Avanzado)

> Reemplazar TODO el contenido del Editor Avanzado por el siguiente código
> (incluyendo el `let Origen = Table.FromRows(...) in Origen` que genera
> Power BI automáticamente al cargar los datos manualmente). Debe quedar
> un único bloque `let ... in`.

```m
let
    // Paso 1: Fuente de datos original, cargada manualmente vía "Especificar datos"
    // en Power BI Desktop. No se modifica: es el punto de partida crudo,
    // tal como llegó del sistema legacy de TechStore, con sus problemas de calidad.
    Origen = Table.FromRows(
        {
            {1, " Laptop Pro 15 ", "Computación", 1200.00, #date(2024,1,5)},
            {2, "Mouse Inalámbrico", "accesorios", 28.00, #date(2024,1,8)},
            {3, " Teclado Mecánico", "PRUEBA", 95.00, #date(2024,1,12)},
            {4, "Monitor 4K ", "computación", 450.00, #date(2024,2,3)},
            {5, " Auriculares BT", "Audio", 120.00, #date(2024,2,10)},
            {6, "SSD Externo 1TB ", "PRUEBA", 130.00, #date(2024,3,5)},
            {7, "Webcam HD", "Accesorios", 85.00, #date(2024,3,12)}
        },
        {"id_venta", "nombre_producto", "categoria", "precio", "fecha_venta"}
    ),

    // Paso 2: Eliminar espacios en blanco al inicio y al final de nombre_producto.
    // Se usa Text.Trim porque el problema puntual son espacios sobrantes
    // en los extremos (ej. " Laptop Pro 15 "), no caracteres de control ni
    // espacios internos: Text.Trim es la función más específica y liviana
    // para ese caso, sin arriesgarse a alterar espacios válidos dentro del texto.
    LimpiarEspacios = Table.TransformColumns(Origen, {{"nombre_producto", Text.Trim, type text}}),

    // Paso 3: Estandarizar la columna categoria a Title Case.
    // El sistema legacy exportó la misma categoría con mayúsculas inconsistentes
    // ("Computación", "computación", "Accesorios", "accesorios"). Sin unificar
    // el formato, un análisis o visual en Power BI trataría a "Accesorios" y
    // "accesorios" como dos categorías distintas. Text.Proper normaliza todo
    // a un único formato consistente antes de cualquier filtro o agrupación.
    EstandarizarCategoria = Table.TransformColumns(LimpiarEspacios, {{"categoria", Text.Proper, type text}}),

    // Paso 4: Eliminar los registros de prueba (categoria = "Prueba").
    // Este filtro se aplica DESPUÉS de estandarizar, no antes: en los datos
    // crudos "PRUEBA" está en mayúsculas, y como M es Case Sensitive, comparar
    // contra "Prueba" (Title Case) antes de la estandarización dejaría esos
    // registros sin filtrar. Al filtrar sobre la columna ya normalizada,
    // una sola condición captura todas las variantes de mayúsculas/minúsculas.
    EliminarPruebas = Table.SelectRows(EstandarizarCategoria, each [categoria] <> "Prueba"),

    // Paso 5: Definir los tipos de datos correctos por columna.
    // El origen (Table.FromRows) no infiere tipos automáticamente, así que
    // sin este paso id_venta, precio y fecha_venta quedarían como texto o
    // "any", impidiendo cálculos numéricos y ordenamientos cronológicos
    // correctos en los reportes de Power BI.
    TiparColumnas = Table.TransformColumnTypes(EliminarPruebas, {
        {"id_venta", Int64.Type},
        {"nombre_producto", type text},
        {"categoria", type text},
        {"precio", type number},
        {"fecha_venta", type date}
    })
in
    TiparColumnas
```
