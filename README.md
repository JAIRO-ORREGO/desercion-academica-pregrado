# Deserción académica de pregrado en una institución de educación superior de Boyacá, 2020–2025

Proyecto de grado de la Especialización en Analítica de Datos (CUN), curso Proyecto 2.
Autor: Jairo Andrés Orrego Claros · Director: Andrés Felipe Solís Pino.

## Objetivo

Desarrollar un análisis de la deserción académica de pregrado (pérdida de cupo por rendimiento académico) en una
institución de educación superior de Boyacá, en el periodo 2020–2025, mediante técnicas de analítica de datos, como
apoyo al fortalecimiento de la gestión institucional y de las estrategias de permanencia. El estudio es descriptivo
y sigue la metodología CRISP-DM.

## Datos

- **Fuente:** Universidad Pedagógica y Tecnológica de Colombia (2025a). *Deserción académica pregrado y posgrado*
  [Conjunto de datos]. Portal de Datos Abiertos de Colombia. https://www.datos.gov.co/d/3iew-7wpx
- **Matrícula (denominador de las tasas, ACA 3):** Universidad Pedagógica y Tecnológica de Colombia (2025b). *Total de
  matrículas acumuladas* [Conjunto de datos]. https://www.datos.gov.co/d/3v96-qv64 · Universidad Pedagógica y
  Tecnológica de Colombia (2024). *Estudiantes matriculados UPTC* [Conjunto de datos]. https://www.datos.gov.co/d/ytq7-fiqn
  (usada solo para 2021-1, incompleto en la primera).
- **Licencia de los datos:** CC BY-SA 4.0. Los datos derivados de este repositorio se publican bajo la misma licencia.
- **Tamaño:** 3.372 registros y 13 columnas en la fuente; 3.091 registros de pregrado después de la ETL.
- La base no contiene nombres ni números de documento. En la ETL se excluyeron el tipo de identificación, el lugar
  de expedición y la fecha de nacimiento exacta (que se transformó en edad y rango de edad).

## Estructura

```
├── README.md
├── notebooks/        cuadernos de Google Colab (ACA 1, ACA 2 y ACA 3)
├── data/
│   ├── raw/          enlace y código de descarga de la fuente
│   └── processed/    base limpia, base del ACA 2 y modelo estrella (1 tabla de hechos + 6 dimensiones)
├── results/
│   ├── tables/       tablas de resultados en CSV (ETL, diccionario, selección, pruebas, KPI, IC, residuos, SUS, tasas, modelo multinomial, clases latentes, sensibilidad, concentración, recomendaciones)
│   ├── figures/      figuras del documento
│   └── experiments.csv  una fila por corrida: fecha, cuaderno, parámetros, semilla y resultado
├── models/           ficha técnica del tablero (model_card.md)
├── dashboard/        tableros de Power BI (.pbix): versión del ACA 2 y versión final del ACA 3
├── requirements.txt  versiones de las librerías
└── LICENSE           licencia MIT del código
```

## Cómo reproducir los resultados

Cuadernos en Google Colab (solo lectura):

- ACA 1 (ETL y EDA): https://colab.research.google.com/drive/1a0DUz9_L0Y7MGKslB-zcXdlnLU2NX86T?usp=sharing
- ACA 2 (características, pruebas, modelo dimensional y KPI): https://colab.research.google.com/drive/1IB5YbhyJ1wt5MLLVADcRSXKTF2O3xowz?usp=sharing
- ACA 3 (intervalos de confianza, residuos, SUS, estratos, tasas, modelo multinomial, clases latentes, sensibilidad y concentración): https://colab.research.google.com/drive/1o0In2WPRlpxivfRSVXk8ppeXt88OvyeW?usp=sharing

1. Abrir en Google Colab el cuaderno `notebooks/Desercion_academica_ETL_EDA.ipynb` (ACA 1) y ejecutarlo completo
   (**Entorno de ejecución › Ejecutar todas**). Descarga los datos de la API y genera la base limpia.
2. Abrir `notebooks/Desercion_academica_ACA2.ipynb` (ACA 2) y ejecutarlo completo. Lee la base limpia desde este
   repositorio (versión v0.1) y genera las tablas de `results/tables` y el modelo estrella.
3. Abrir `notebooks/Desercion_academica_ACA3.ipynb` (ACA 3) y ejecutarlo completo. Lee la base del ACA 2 desde este
   repositorio (versión v0.2) y genera los intervalos de confianza, los residuos ajustados y la distribución por
   estrato (bloques 1 a 4). Los bloques 5 a 9 descargan la matrícula de datos.gov.co y generan las tasas, el modelo
   logístico multinomial, las clases latentes (instala `stepmix` con pip), la sensibilidad sin 2021-1 y la concentración. La celda del SUS pide subir el CSV de respuestas del formulario (anónimo); sus resultados ya están en
   `results/tables/sus_*.csv`.
4. Abrir `dashboard/ACA3_Proyecto2_Tablero.pbix` (versión final) en Power BI Desktop. El tablero usa los CSV de
   `data/processed/modelo_estrella`.

La semilla está fijada en 42 (`SEMILLA = 42`), por lo que la selección de variables y los intervalos bootstrap
se reproducen igual. Ninguna cifra del documento de grado se escribió a mano: todas salen de `results/tables`. Las figuras del tablero
(Power BI) y los diagramas (Mermaid, en mermaid.live) se elaboraron fuera de los cuadernos; están en `results/figures`.

## Arquitectura de la solución

```mermaid
flowchart LR
    A["1. Ingesta<br/>API de datos.gov.co"] --> B["2. Procesamiento<br/>Python en Google Colab"]
    B --> C["3. Persistencia<br/>CSV en GitHub"]
    C --> D["4. Analítica<br/>chi-cuadrado, KPI, tasas,<br/>multinomial, clases latentes"]
    D --> E["5. Presentación<br/>tablero en Power BI"]
```

## Resultados principales (ACA 2)

- **Ingeniería de características:** 6 variables derivadas; la información mutua seleccionó 6 de 9 variables
  candidatas (umbral 0,01).
- **Pruebas de hipótesis (α = 0,05):** se rechazaron H1, H2 y H3 (p < 0,001), con asociaciones pequeñas según Cohen (1988)
  (V de Cramér entre 0,09 y 0,14; ningún IC 95 % bootstrap incluyó el cero).
- **KPI:** las tres facultades con más registros reúnen el 63,2 % de la pérdida de cupo (2,7 veces lo esperado con
  un reparto uniforme); los 10 programas principales, el 38,6 %.
- **Validación:** la fuente, la tabla de hechos, las seis dimensiones y el tablero coinciden en 3.091 registros
  (diferencia 0).
- **Calidad de los datos:** 9 limitaciones documentadas; la principal es que la base no incluye el número de
  matriculados (en el ACA 3 las tasas se calcularon cruzándola con las bases de matrícula).

## Resultados principales (ACA 3)

- **Precisión de los KPI (IC 95 % de Wilson):** Estudios a Distancia 36,8 % [35,1; 38,5]; tres facultades principales
  63,2 % [61,5; 64,9]; diez programas principales 38,6 % [36,9; 40,4].
- **Categorías que impulsan las diferencias (residuos ajustados, |z| > 1,96):** 2021-1 en H1 (606 frente a 385,9
  esperados; z = 11,21), Estudios a Distancia × causal 130-B en H2 (442 frente a 323,5; z = 9,80) y Virtual × 2025-1
  en H3 (151 frente a 89,5; z = 7,92).
- **Usabilidad del tablero (SUS, 5 participantes):** 88 puntos (DE 2,7; IC 95 % 84,6–91,4), por encima del
  promedio de referencia de 68; 100 % de aciertos en las dos tareas. Con base en los comentarios se amplió el tamaño
  de las letras, ejes y leyendas (versión final del tablero).
- **Recomendaciones (objetivo específico 4):** 13 recomendaciones, 5 para la permanencia estudiantil y 8 para el
  registro de la información (`results/tables/recomendaciones_oe4.csv`).

## Resultados de las recomendaciones del director (v1.1)

- **Tasas por cada 1.000 matriculados:** tasa global 12,15; 2021-1 = 21,50 [19,87; 23,26] (1,77 veces la global);
  Estudios a Distancia 28,01 (2,24 veces la global de 2022-1 a 2025-1); Virtual en 2025-1 = 38,68 (1,56 veces la de
  2022-1 a 2024-2).
- **Regresión logística multinomial de la causal** (referencia 130-C; n = 3.078): la edad fue la variable de mayor
  peso (χ² de razón de verosimilitud = 263,24); la modalidad virtual se asoció con la causal 130-B (OR 2,83
  [1,31; 6,09]); pseudo R² de McFadden = 0,082.
- **Clases latentes (StepMix):** seis perfiles (BIC mínimo; entropía relativa 0,946), diferenciados principalmente por
  la modalidad y la jornada.
- **Sensibilidad y concentración:** sin 2021-1, H1 y H3 se sostienen (p < 0,001) con asociaciones pequeñas; la
  concentración entre facultades fue máxima en 2025-1 (HHI 0,307) y mínima en 2021-1 (0,157).

## Entorno de cómputo

- Google Colab, máquina estándar con CPU (sin GPU).
- Python 3.13.18 (Linux). Librerías y versiones en `requirements.txt` (pandas, NumPy, SciPy, scikit-learn,
  statsmodels, matplotlib, seaborn y StepMix).
- Tiempo de ejecución completa del cuaderno del ACA 2: 53 segundos. El estudio es descriptivo: no se entrenan
  modelos predictivos.

## Versiones

| Entrega | Etiqueta | Contenido |
|---|---|---|
| ACA 1 | v0.1 | ETL, diccionario de datos y EDA |
| ACA 2 | v0.2 | Ingeniería de características, pruebas de hipótesis, calidad de los datos, modelo dimensional, KPI y tablero |
| ACA 3 | v1.0 | Intervalos de confianza, residuos ajustados, evaluación SUS, tablero final, recomendaciones y ficha técnica |
| ACA 3 | v1.1 | Recomendaciones del director: tasas por 1.000 matriculados, regresión multinomial, clases latentes, sensibilidad y concentración |

## Licencia

El código se publica bajo la licencia MIT (ver `LICENSE`). Los datos originales y derivados conservan la licencia
CC BY-SA 4.0 de la fuente.
