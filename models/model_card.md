# Ficha técnica del tablero de control

Este proyecto es descriptivo: no entrena modelos predictivos. Esta ficha adapta el formato de *model card* al
producto analítico entregado, el tablero de control en Power BI.

## Detalles

- **Producto:** tablero de control de la pérdida de cupo por rendimiento académico en pregrado.
- **Versión:** final (ACA 3), `dashboard/ACA3_Proyecto2_Tablero.pbix`.
- **Autor:** Jairo Andrés Orrego Claros. Proyecto de grado, Especialización en Analítica de Datos (CUN).
- **Herramienta:** Power BI Desktop, sobre un modelo dimensional en esquema estrella (1 tabla de hechos y 6
  dimensiones en `data/processed/modelo_estrella`).

## Uso previsto

- Identificar en qué facultades, sedes, modalidades y periodos se concentra la pérdida de cupo.
- Priorizar acciones de permanencia y hacer seguimiento semestral.
- Usuarios previstos: directivos y equipos de permanencia y de planeación institucional.

## Usos no previstos

- Mostrar tasas de deserción: el tablero trabaja con conteos y proporciones. Las tasas por cada 1.000 matriculados
  se calcularon en el cuaderno del ACA 3, cruzando la base con las bases de matrícula de la institución
  (`results/tables/tasas_*.csv`).
- Explicar causas o predecir qué estudiante perderá el cupo: el estudio es descriptivo.
- Identificar personas: la base no contiene nombres ni documentos.

## Datos

- Fuente: datos abiertos de datos.gov.co (`3iew-7wpx`), licencia CC BY-SA 4.0.
- 3.091 registros de pregrado, periodos 2020-1 a 2025-1 (2020-2 y 2021-2 sin registros; 2020-1 con 4).

## Indicadores

Participación por categoría, variación entre periodos consecutivos, concentración en las tres facultades y en los
diez programas con más registros, y participación por causal (fórmulas en la Tabla 2 del documento de grado;
resultados en `results/tables/kpi_resultados.csv`, `kpi_referencias.csv` y `kpi_ic95.csv`).

## Evaluación

- **Validación de totales:** la fuente, la tabla de hechos, las seis dimensiones y el tablero suman 3.091 registros
  (diferencia 0; `results/tables/validacion_totales.csv`).
- **Usabilidad (SUS):** 88 puntos (DE 2,7; IC 95 % 84,6–91,4; n = 5), por encima de la referencia de 68; 100 % de
  aciertos en las dos tareas (`results/tables/sus_resumen.csv`, `sus_tareas.csv`).

## Limitaciones

- Solo registra estudiantes que perdieron el cupo; no hay matriculados (las tasas exigieron cruzar bases) ni retiros
  voluntarios.
- Las asociaciones encontradas fueron pequeñas (V de Cramér entre 0,09 y 0,14).
- La prueba SUS tuvo 5 participantes, no moderada en su mayoría, sin directivos de la institución; el ítem 8 mostró
  respuestas contradictorias (análisis de sensibilidad: 96 puntos).
- Las 9 limitaciones de calidad de la base están en `results/tables/limitaciones_calidad.csv`.

## Consideraciones éticas

Datos abiertos sin información personal identificable; la fecha de nacimiento exacta se transformó en edad y rango
de edad. El tablero no se publicó en Power BI Service: se distribuye como archivo `.pbix`.
