# Data Analytics Prácticas — RetailPro / TechStore

Proyecto académico de análisis de ventas de Coderhouse. El caso RetailPro plantea investigar una posible caída de ventas en la región Norte; los scripts de TechStore implementan una base de práctica para desarrollar y validar consultas reutilizables.

## Herramientas

- Microsoft SQL Server y SQL Server Management Studio (SSMS): modelo relacional, carga de datos y consultas T-SQL.
- Power BI Desktop: archivo de pipeline ETL disponible en el repositorio.
- GitHub: control de versiones y documentación.

## Archivos del repositorio

| Archivo | Contenido |
|---|---|
| [ventas tech db.sql](ventas%20tech%20db.sql) | M3: crea Ventas_Tech_DB, tablas, claves, datos de ejemplo y validaciones. |
| [m4_consultas_negocio.sql](m4_consultas_negocio.sql) | M4: resumen mensual, ranking de productos, clientes recurrentes y comparación frente al promedio. |
| [m5_consultas_joins.sql](m5_consultas_joins.sql) | M5: integra ventas, clientes, productos y categorías; identifica clientes y productos sin ventas y compara períodos. |
| [Pipeline_ETL_Naranjo_Oscar.pbix](Pipeline_ETL_Naranjo_Oscar.pbix) | Archivo Power BI del checkpoint de pipeline ETL. |
| [modulo2_unidad1_diseno.sql](modulo2_unidad1_diseno.sql) | Práctica adicional de diseño. |
| [bodegatech_inventario.sql](bodegatech_inventario.sql) | Práctica independiente de inventario BodegaTech; no es requisito de RetailPro. |

## Cómo ejecutar

1. Conectar SSMS a una instancia de SQL Server con permisos para crear la base de práctica y sus tablas.
2. Ejecutar completamente `ventas tech db.sql` (M3). **Advertencia:** contiene `DROP TABLE IF EXISTS`; recrea las tablas y restablece los datos de práctica. No ejecutar sobre producción.
3. Validar que existan 4 categorías, 5 clientes, 6 productos y 10 ventas.
4. Ejecutar `m4_consultas_negocio.sql` y contrastar los resultados con la tabla `ventas`.
5. Ejecutar `m5_consultas_joins.sql`. Verificar que la consulta 1 conserve las 10 ventas y el importe total de 6.444,00 en la muestra.
6. Si se usa el archivo PBIX, abrirlo con Power BI Desktop y revisar el origen de datos y las credenciales antes de actualizar. Ajustar la conexión local cuando corresponda.

## Alcance y controles de calidad

La muestra contiene 10 registros de venta entre el 5 y el 15 de marzo de 2024; la moneda no está definida. El total se calcula con el precio histórico de cada venta (`cantidad * precio_unitario`).

La columna `region` de M5 corresponde a `clientes.ciudad`, no al territorio donde ocurrió la venta. Los datos no incluyen una dimensión territorial ni historial suficiente para confirmar la caída trimestral del 20 % de Norte planteada en M1. Tampoco identifican un canal comercial real ni permiten probar causas por stock histórico.

Antes de ampliar el dashboard, incorporar datos de ventas por territorio y períodos comparables, comprobar las claves y conciliar los totales. Las sugerencias generadas con IA requieren validación técnica y de negocio antes de aplicarse.

## Autor

Oscar Andrés Naranjo Forero — Data Science, Coderhouse.
