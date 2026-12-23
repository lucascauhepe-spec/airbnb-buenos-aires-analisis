# ¿Qué determina el precio de un Airbnb en Buenos Aires?

[![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/lucascauhepe-spec/airbnb-buenos-aires-analisis/blob/main/analisis_airbnb_caba.ipynb)

Análisis de casi 30.000 anuncios de Airbnb en la Ciudad de Buenos Aires y un modelo que estima un **precio de referencia por noche** a partir de las características del alojamiento.

Proyecto final de Data Science 1 (Coderhouse), diciembre de 2026.

**➡️ [Ver el notebook completo](analisis_airbnb_caba.ipynb)**

## El problema

Muchos anfitriones fijan el precio "a ojo", mirando un par de anuncios del barrio. Si cobran de más, pierden reservas. Si cobran de menos, pierden ingresos. La pregunta del proyecto es:

> ¿Qué factores determinan el precio por noche de un Airbnb en CABA y con qué precisión podemos estimarlo?

Es un problema de **regresión**: la variable a predecir es el precio por noche, en pesos argentinos.

## Resultados

| Modelo | Error promedio (MAE) | RMSE | R² | Error % mediano |
|---|---|---|---|---|
| Baseline (siempre la mediana) | $57k | $118k | -0,05 | 30% |
| Regresión Lineal | $40k | $90k | 0,38 | 21% |
| **Random Forest (elegido)** | **$35k** | **$83k** | **0,48** | **18%** |

*Medido sobre 5.485 anuncios de test que el modelo no vio al entrenar. "k" = miles de pesos por noche.*

- **El tamaño es lo que más pesa** (capacidad, dormitorios, camas y baños). La ubicación influye menos de lo esperado y la reputación, muy poco.
- **El modelo baja el error un 38%** frente a usar el precio mediano de la ciudad.
- **Cada estimación tiene un rango**, del 67% al 150% del precio de referencia, que contiene al 83% de los anuncios de test.
- **Dónde no usarlo:** en propiedades de más de $400k por noche se queda corto, con un error mediano del 48%.

![Variables que más usa el modelo](img/variables_importantes.png)

![Precio mediano por barrio](img/precio_por_barrio.png)

## Qué se hizo

1. **Definición del problema y carga** de los datos.
2. **Limpieza y análisis exploratorio:** precio de texto a número, nulos, duplicados y precios imposibles (había anuncios de más de $100 millones por noche).
3. **Feature engineering:** 17 variables nuevas y selección de 33 predictoras.
4. **Modelado y evaluación:** comparación de tres modelos, ajuste de hiperparámetros con validación cruzada y análisis de errores.
5. **Conclusiones y recomendaciones** para anfitriones, inversores y la plataforma.

**Cómo se evitó el data leakage**
- Se excluyeron las columnas calculadas a partir del precio.
- Train y test se separaron antes de ajustar cualquier transformación, y todo el preprocesamiento va dentro de un `Pipeline`.
- Se hizo una validación aparte con anfitriones que el modelo no conocía: el error sube de $35k a $38k, y se informa como limitación.

## Limitaciones

- Los datos muestran el precio **publicado**, no el que se cobró.
- Son una foto de septiembre de 2026: no captan la temporada, y con inflación los valores quedan viejos rápido.
- Faltan datos importantes, como los metros cuadrados, el estado del departamento y la calidad de las fotos.
- Los resultados muestran asociaciones, no causas.

## Cómo correrlo

**En el navegador:** abrir el notebook con el botón de Colab de arriba y elegir *Entorno de ejecución > Ejecutar todas*. Los datos se descargan solos. Hace falta una cuenta de Google.

**En la computadora** (Python 3.12 o superior):

```bash
git clone https://github.com/lucascauhepe-spec/airbnb-buenos-aires-analisis.git
cd airbnb-buenos-aires-analisis
pip install -r requirements.txt
jupyter notebook analisis_airbnb_caba.ipynb
```

La ejecución completa tarda unos minutos. Con otras versiones de las librerías, como las de Colab, las métricas pueden variar mínimamente sin cambiar las conclusiones.

## Contenido del repositorio

| Archivo | Qué es |
|---|---|
| [`analisis_airbnb_caba.ipynb`](analisis_airbnb_caba.ipynb) | El informe completo, con código, gráficos e interpretación |
| `data/listings.csv.gz` | Datos originales, sin modificar |
| [`BITACORA.md`](BITACORA.md) | Registro de decisiones de cada etapa |
| `requirements.txt` | Librerías y versiones usadas |

**Herramientas:** Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn y Jupyter.

## Datos

[Inside Airbnb](https://insideairbnb.com/get-the-data/), Buenos Aires, relevamiento de septiembre de 2026. Licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Autor

**Lucas Cauhepé** · [GitHub](https://github.com/lucascauhepe-spec)
