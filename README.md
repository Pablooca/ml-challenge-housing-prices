# ML Challenge · Housing Prices

Predicción del precio de venta (`SalePrice`) de viviendas de Ames (Iowa) a partir de 79 variables.
Competición de Kaggle: https://www.kaggle.com/competitions/home-data-for-ml-course

## Integrantes

- Enzo Fernando Rivera Guadamuz
- Juan José Jiménez De Juan
- Julián Esteban Sopeña Domínguez
- María Ruiz Ramos
- Pablo Oca Galeano

## Estructura

```
project/
├── data/              # datos originales de Kaggle
│   └── processed/     # datos ya preprocesados (salida del notebook 01)
├── notebooks/         # EDA, preprocesado, modelos y evaluación
├── models/            # modelo final guardado (salida del notebook 02)
├── results/           # figuras, métricas y submission.csv
├── informe/           # informe en LaTeX (main.tex + un fichero por capítulo)
├── README.md
└── requirements.txt
```

## Métrica

La competición evalúa con el **RMSE entre el logaritmo del precio predicho y el del real**. Al usar logaritmos, un error del 10 % pesa lo mismo en una casa barata que en una cara. Por eso los modelos se entrenan sobre `log1p(SalePrice)` y las predicciones se devuelven a dólares con `expm1` antes de generar `submission.csv`. Para interpretar los errores se calcula además el MAE en dólares.

## Datos

Se descargan desde la pestaña *Data* de la competición (hay que aceptar las reglas) y se dejan en `data/`.

- `train.csv`: 1.460 viviendas con `SalePrice`.
- `test.csv`: 1.459 viviendas sin precio (para el envío).
- `data_description.txt`: significado de cada variable y categoría.

## Cómo ejecutar

```bash
pip install -r requirements.txt
jupyter notebook notebooks/
```

Los notebooks se ejecutan en orden. Todas las semillas están fijadas (`random_state=42`).

## Notebooks

Se ejecutan en orden; cada uno lee lo que exporta el anterior.

| Notebook | Secciones | Responsable |
|---|---|---|
| `01_eda_y_preprocesamiento.ipynb` | 1. Configuración y carga de datos · 2. Inspección estructural · 3. EDA | Pablo Oca |
| | 4. Limpieza e imputación de nulos · 5. Ingeniería de características · 6. Codificación y escalado · 7. Exportación de datos procesados | Enzo Rivera |
| `02_modelado_y_optimizacion.ipynb` | 1. Carga y partición train/validation · 2. Baseline · 3. Comparativa con validación cruzada | María Ruiz |
| | 4. Modelado no supervisado · 5. Optimización de hiperparámetros · 6. Control del sobreajuste y guardado del modelo | Juan José Jiménez |
| `03_evaluacion_y_resultados.ipynb` | 1. Carga del modelo y predicciones · 2. Métricas · 3. Visualización · 4. Interpretabilidad y análisis de errores · 5. `submission.csv` | Julián Sopeña |

## Resultados

_Pendiente._
