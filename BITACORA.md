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
- [x] 4. Modelado y evaluación
- [x] 5. Conclusiones y recomendaciones
- [x] 6. Revisión final (Restart & Run All, README, link de entrega)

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

### Etapa 4 - Modelado y evaluación (22/12/2026)
- Split 80/20 al azar con RANDOM_STATE = 42: 21.937 anuncios en train y 5.485 en test. Todo el preprocesamiento se ajusta dentro del Pipeline, solo con train.
- Modelos entrenados sobre log(precio) con TransformedTargetRegressor; métricas en pesos sobre test:
  - Baseline (mediana): MAE $57.325, RMSE $117.875, R² -0,05, error % mediano 30%.
  - Regresión Lineal: MAE $40.017, RMSE $90.198, R² 0,38, error % mediano 21%.
  - Random Forest (elegido): MAE $35.295, RMSE $83.128, R² 0,48, error % mediano 18%. Baja el MAE un 38% respecto del baseline.
- Hiperparámetros del RF elegidos con GridSearchCV de 3 partes dentro de train (max_features = 0,33, min_samples_leaf = 1); modelo final con 300 árboles. Hay sobreajuste (R² 0,85 en train), se informa siempre el resultado de test.
- Riesgo detectado: el 60% de los anuncios de test son de anfitriones con otros anuncios en train. Validación cruzada separando anfitriones (GroupKFold): el MAE del RF sube de $35k a $38k y el R² baja de 0,47 a 0,41. Sigue siendo el mejor modelo. Va como limitación en las conclusiones.
- Dónde falla: funciona bien entre $50k y $200k (error mediano 14% a 19%); en los de más de $400k se queda corto (error mediano 48%).
- Importancia por permutación (aumento del MAE por grupo): tamaño $21k, anfitrión y reglas $7k, equipamiento $6k, tipo de alojamiento $5k, ubicación $4k, reputación y antigüedad $2k.
- Coeficientes de la lineal (asociación, no causa): lavavajillas +23%, aire +16%, jacuzzi +13%, cochera +10%, superhost +8%, baño compartido -23%.
- 3 gráficos nuevos (6 a 8): error por modelo, real vs. predicho, importancia de variables.

### Etapa 5 - Conclusiones y recomendaciones (22/12/2026)
- Respuesta a la pregunta principal: el tamaño es lo que más determina el precio; la reputación, lo que menos. El Random Forest se equivoca en promedio $35k por noche (38% menos que el baseline) y sirve como precio de referencia para el anuncio típico, no para propiedades de lujo.
- Precio de referencia con rango: del 67% al 150% del precio estimado. Se calcula con los errores de validación cruzada por anfitrión dentro de train (percentiles 10 y 90) y se controla en test: contiene al 83% de los anuncios y al 78% de los de anfitriones nuevos.
- Función `precio_de_referencia()` y ficha por anuncio: en test, 9% publica por debajo del rango y 8% por encima. Marca qué revisar, no afirma que el precio esté mal.
- Recomendaciones para anfitriones, inversores y la plataforma, con el dato que respalda cada una. Primer paso sugerido: prueba controlada con un grupo de anfitriones.
- Limitaciones: precio publicado y no cobrado, foto de septiembre de 2026, anfitriones nuevos, extremos de precio, variables que faltan, asociación y no causa.
- Mejoras futuras: texto y fotos, distancias, varios relevamientos, Gradient Boosting y modelo de lujo, pasar de precio a ingresos.

### Etapa 6 - Revisión final (23/12/2026)
- Notebook controlado contra la consigna: están las 5 secciones, 8 gráficos con título, ejes, leyenda e interpretación, split antes del preprocesamiento y métricas de regresión. Sin data leakage detectado.
- Reproducibilidad: el notebook corrió completo sin errores en un entorno limpio con las versiones del proyecto. También con las versiones que publica Colab y descargando los datos desde GitHub: mismas conclusiones, con diferencias mínimas (MAE del Random Forest $35.352 en lugar de $35.295).
- Links probados sin iniciar sesión: el notebook abre en GitHub y en Colab.
- README completo: problema, resultados, limitaciones, cómo correrlo y botón de Colab. Dos gráficos del notebook copiados en `img/`.
- `requirements.txt`: `pywinpty` se instala solo en Windows (en Linux y Mac hacía fallar la instalación).
- Correcciones finales de Lucas en el notebook: portada y sección 2.6 (mediana y reseñas de los precios extremos).

### Pendiente
- Entregar el link del notebook (fecha límite: 24/12/2026): https://github.com/lucascauhepe-spec/airbnb-buenos-aires-analisis/blob/main/analisis_airbnb_caba.ipynb
