# Bitácora - Entrega Final Data Science 1

## Datos del proyecto
- Dataset: Inside Airbnb - Buenos Aires (listings.csv.gz detallado, snapshot 23/09/2026, licencia CC BY 4.0)
- Tamaño: 29.753 filas x 90 columnas
- Tipo de problema: Regresión (predecir precio por noche)
- Pregunta de negocio: ¿Qué factores determinan el precio por noche de un Airbnb en CABA?
- Repo: https://github.com/lucascauhepe-spec/airbnb-buenos-aires-analisis
- Fecha de entrega: 24/12/2026

## Etapas
- [x] 0. Setup: repo, entorno, carga del dataset
- [x] 1. Definición del problema y carga
- [ ] 2. Limpieza y EDA
- [ ] 3. Preprocesamiento y feature engineering
- [ ] 4. Modelado y evaluación
- [ ] 5. Conclusiones y recomendaciones
- [ ] 6. Revisión final (Restart & Run All, README, link de entrega)

## Registro
### Etapa 0 - Setup (11/12/2026)
- Repo público creado en GitHub con README y .gitignore (plantilla Python).
- Estructura: data/listings.csv.gz (comprimido, se lee directo con pandas), notebook en la raíz.
- Entorno virtual venv + requirements.txt (pandas, numpy, matplotlib, seaborn, scikit-learn, jupyter).
- Carga verificada: df.shape = (29753, 90).

### Etapa 1 - Definición del problema y carga (11/12/2026)
- Markdown de portada, contexto, pregunta analítica, stakeholders y tipo de problema (regresión; métricas RMSE, MAE y R²).
- Plan de modelos: baseline (mediana) vs Regresión Lineal vs Random Forest.
- Imports y configuración centralizados; semilla RANDOM_STATE = 42.
- Carga reproducible: ruta relativa `data/listings.csv.gz` con respaldo a la URL raw de GitHub (funciona en Colab). El crudo queda en `df_raw` sin modificar.
- Descripción de la fuente (Inside Airbnb, snapshot 23/09/2026, scraping 25-27/09, CC BY 4.0, moneda ARS).
- Diccionario de datos automático (tipo, % nulos, únicos, ejemplo) y agrupación de columnas por tema.
- Hallazgos: 29.753 anuncios únicos (sin duplicados por id), 14.623 anfitriones, 47 barrios; 14 columnas 100% nulas; `price` viene como texto ("$186,530.00") y tiene 7,1% de nulos; reseñas ≈12% nulos.
- Leakage detectado y a excluir en Etapa 3: `price_quote_total_price`, `price_quote_price_per_night`, `price_quote_raw`, `estimated_revenue_l365d`.

### Pendientes para la Etapa 2
- Convertir `price` a numérico y descartar filas sin precio (no imputar el target).
- Eliminar columnas 100% nulas, identificadores/URLs y texto libre.
- Extraer cantidad de baños de `bathrooms_text`; revisar tipos (fechas, booleanos "t"/"f").
- Tratar outliers de precio y hacer al menos 3 gráficos interpretados.
