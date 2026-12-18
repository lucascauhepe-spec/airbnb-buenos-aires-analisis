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
- [x] 2. Limpieza y EDA
- [x] 3. Preprocesamiento y feature engineering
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

### Etapa 2 - Limpieza y EDA (15/12/2026)
- Criterio anti-leakage: acá solo transformaciones que no aprenden de los datos. Imputación, escalado y encoding van en el Pipeline después del split (Etapa 4).
- `price` convertido a número; descartadas 2.119 filas sin precio (7,1%). No se imputa el target.
- Descartadas 37 columnas (14 vacías, 6 de leakage, 8 ids/URLs, 4 metadatos, 5 texto libre/datos personales) + `has_availability` por constante.
- Tipos: booleanos t/f a 1/0, fechas de reseñas a datetime, `banos` y `bano_compartido` desde `bathrooms_text`, `tiene_licencia` desde `license`.
- Duplicados: 31 filas idénticas (habitaciones de hotel publicadas por separado) eliminadas para no sobrerrepresentarlas ni repetirlas entre train y test.
- Nulos: review_scores_*/first/last_review = 11,1%, coinciden 100% con anuncios sin reseñas. `reviews_per_month` = 0 por regla lógica. El resto se imputa en el Pipeline.
- Outliers del target: umbrales fijos de negocio $10.000 a $1.500.000 por noche (181 filas, 0,66%). Arriba había precios de bloqueo de hasta $160M. No se usó IQR porque borraría ~8% de anuncios caros legítimos.
- Outliers de predictoras: documentados, no se borran filas.
- Dataset limpio: 27.422 filas x 53 columnas (`df`). Mediana $105.972, media $133.123.
- 5 gráficos interpretados: distribución (lineal y log), precio por tipo de alojamiento, mediana por barrio, precio por capacidad y tipo, correlación de Spearman con el precio.
- Hallazgos: precio asimétrico (modelar log); tipo de alojamiento y capacidad son lo más fuerte; Puerto Madero duplica la mediana; la reputación casi no se relaciona con el precio (Spearman < 0,15).

### Etapa 3 - Preprocesamiento y feature engineering (18/12/2026)
- Trabajo sobre `df_modelo` (copia de `df`). Solo features fila por fila con reglas fijas antes del split; todo lo que aprende de los datos queda en un ColumnTransformer sin entrenar.
- Features nuevas (17): `sin_resenas`, `antiguedad_anuncio_anios` (desde first_review, fecha fija 27/09/2026), `experiencia_anfitrion_anios` (años + meses/12), `tipo_propiedad` (property_type sin la parte de room_type: 57 a 31 categorías), `n_amenities` y 12 indicadores `am_*` de amenities premium elegidos por criterio de negocio (no mirando el precio).
- Selección (70 columnas a 33 predictoras), sin usar la correlación con el target: una por grupo redundante (Spearman 0,72-1,00); excluidas variables de demanda (ocupación, availability_*, reseñas recientes, reviews_per_month) y review_scores_value por ser consecuencia del precio; excluidas casi constantes (profile_pic, identity_verified) y maximum_nights*.
- Se mantienen barrio y coordenadas (barrio para la lineal, lat/lon para el RF).
- `X` (27.422 x 33) y `y = price`. Asserts: sin target ni leakage en X.
- `crear_preprocesador()`: numéricas (mediana + StandardScaler), asimétricas (mediana + log1p + StandardScaler), binarias (más frecuente), categóricas (más frecuente + OneHotEncoder min_frequency=30, handle_unknown="infrequent_if_exist"). No se recortan outliers de predictoras.
- Target: log del precio con TransformedTargetRegressor en la Etapa 4.

### Pendientes para la Etapa 4
- Split train/test 80/20 con RANDOM_STATE; Pipeline(crear_preprocesador() + modelo) ajustado solo con train.
- Baseline (mediana) vs Regresión Lineal vs Random Forest, con TransformedTargetRegressor (log / exp).
- Métricas RMSE, MAE y R² en pesos; gráfico real vs predicho e importancia de variables.
