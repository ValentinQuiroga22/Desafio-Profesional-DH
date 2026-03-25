#  Análisis del Mercado Airbnb — Buenos Aires 2020

**Proyecto Final de Análisis de Datos | Digital House**

---

##  Descripción

Análisis exploratorio del mercado de alquileres temporarios de Airbnb en la Ciudad de Buenos Aires
con enfoque en oportunidades de inversión inmobiliaria.
Los datos corresponden a abril de 2020 y fueron obtenidos de [Inside Airbnb](http://insideairbnb.com/).

---

##  Preguntas de Negocio

1. ¿Cuáles son las **características más rentables** de las propiedades en Airbnb?
2. ¿Qué **tipo de propiedades y en qué ubicaciones** presentan mejores oportunidades de inversión?
3. ¿Qué **relación existe entre los precios** de las propiedades y sus valoraciones?

---

##  Estructura del Proyecto

```
Proyecto DH/
│
├── analisis.ipynb              ← Notebook principal (análisis completo)
├── README.md                   ← Este archivo
│
├── listings.csv                ← Dataset principal (23.729 alojamientos, 106 columnas)
├── calendar.csv                ← Disponibilidad y precios diarios
├── reviews.csv                 ← Reseñas de huéspedes
│
├── airbnb_limpio.csv           ← Dataset limpio exportado (35 columnas, 23.491 filas)
├── rentabilidad_barrio.csv     ← Rentabilidad estimada por barrio (29 filas)
├── tipo_propiedad.csv          ← Métricas por tipo de propiedad (4 filas)
├── superhost.csv               ← Comparativa Superhost vs No-Superhost (2 filas)
├── precio_por_rating.csv       ← Precio mediano por rango de calificación (5 filas)
├── precio_vs_rating.csv        ← Muestra de 3.000 listings para scatter plot
├── rentabilidad_habitaciones.csv ← Rentabilidad por cantidad de habitaciones (5 filas)
│
└── Dashboard_Airbnb_BuenosAires.pbix  ← Dashboard interactivo Power BI
```

---

##  Proceso de Análisis

### Fase 1 — Carga de Datos
- `listings.csv`: `pd.read_csv()` con `encoding='utf-8'`, `low_memory=False`
- `calendar.csv`: carga con `usecols` para seleccionar solo las 4 columnas necesarias
- `reviews.csv`: carga completa con `parse_dates=['date']`

### Fase 2 — Exploración Inicial
- Inspección con `df.info()`, `df.shape`, `df.head()`
- Conteo de nulos por columna: `df.isnull().sum()`
- Configuración de display: `pd.set_option('display.max_columns', None)`

### Fase 3 — Limpieza de Datos

#### 3.1 Selección de columnas
De las 106 columnas originales, se seleccionaron **35 columnas relevantes** para el análisis de inversión.
Se descartaron URLs, descripciones de texto libre, columnas con >89% de nulos y metadatos internos.

#### 3.2 Conversión de tipos
```python
# Precios: string con '$' y ',' → float64
df[col] = df[col].str.replace('$', '', regex=False)\
                  .str.replace(',', '', regex=False)\
                  .astype(float)

# Fechas: object → datetime64
df['first_review'] = pd.to_datetime(df['first_review'])

# Booleanos: 't'/'f' → True/False
df['host_is_superhost'] = df['host_is_superhost'].map({'t': True, 'f': False})

# Porcentajes: string con '%' → float64
df['host_response_rate'] = df['host_response_rate'].str.replace('%', '', regex=False).astype(float)
```

#### 3.3 Tratamiento de nulos
| Columna | Criterio | Decisión |
|---|---|---|
| `neighbourhood_group_cleansed` | 100% nulos | Eliminada |
| `weekly_price`, `monthly_price` | >89% nulos | Eliminadas |
| `security_deposit`, `cleaning_fee` | 28-34% nulos | Imputar con 0 (ausencia = sin cobro) |
| `beds`, `bathrooms`, `bedrooms` | <1% nulos | Imputar con mediana |
| `name` | <0.1% nulos | Imputar con "Sin nombre" |

#### 3.4 Tratamiento de outliers
- Se descartó el método IQR (eliminaría el 8.8% del mercado, incluyendo propiedades premium legítimas)
- Se aplicó **filtro por Percentil 99**: `price <= df['price'].quantile(0.99)`
- Resultado: se eliminaron 238 listings (1.0%), precio máximo queda en $30.203 ARS

### Fase 4 — Creación de métricas derivadas
```python
# Tasa de ocupación estimada
df['tasa_ocupacion'] = (365 - df['availability_365']) / 365

# Ingreso mensual estimado
df['ingreso_mensual_est'] = df['price'] * df['tasa_ocupacion'] * 30
```

**Nota metodológica:** `availability_365` registra días configurados como disponibles por el host.
Los días "no disponibles" pueden ser reservas reales O días bloqueados manualmente por el host.
Por eso la tasa de ocupación es una **estimación conservadora**, no un dato exacto.

### Fase 5 — Análisis Exploratorio (EDA)

#### Análisis 1: Precio por barrio
```python
precio_por_barrio = df.groupby('neighbourhood_cleansed')['price']\
                      .agg(['mean', 'median', 'count'])\
                      .sort_values('median', ascending=False)
```

#### Análisis 2: Rentabilidad por barrio
```python
rentabilidad_barrio = df.groupby('neighbourhood_cleansed').agg(
    precio_mediana   = ('price', 'median'),
    ocupacion_media  = ('tasa_ocupacion', 'mean'),
    ingreso_mensual  = ('ingreso_mensual_est', 'median'),
    cantidad         = ('price', 'count')
).query('cantidad >= 50')
```

#### Análisis 3: Tipo de propiedad
Agrupación por `room_type` calculando métricas de precio, ocupación e ingreso.

#### Análisis 4: Superhost vs No-Superhost
Comparación de las mismas métricas entre `host_is_superhost == True` y `== False`.

#### Análisis 5: Rentabilidad por tamaño de propiedad
```python
# Filtrado a Entire home/apt, agrupado por bedrooms
rentabilidad_habitaciones = (
    df[df['room_type'] == 'Entire home/apt']
    .groupby('bedrooms')
    .agg(
        precio_mediana   = ('price', 'median'),
        ocupacion_media  = ('tasa_ocupacion', 'mean'),
        ingreso_mensual  = ('ingreso_mensual_est', 'median'),
        cantidad_listings= ('price', 'count')
    )
    .query('cantidad_listings >= 50')
)

```

#### Análisis 6: Precio vs Valoraciones
```python
# Correlación de Pearson
correlaciones = df.dropna(subset=['review_scores_rating'])\
                  [['price', 'review_scores_rating', 'review_scores_value']]\
                  .corr()['price']
# Resultado: correlaciones cercanas a 0 en todos los casos
```

### Fase 6 — Exportación para Power BI
```python
df.to_csv('airbnb_limpio.csv', index=False, encoding='utf-8-sig')
rentabilidad_barrio.reset_index().to_csv('rentabilidad_barrio.csv', ...)
tipo_propiedad.reset_index().to_csv('tipo_propiedad.csv', ...)
superhost.reset_index().to_csv('superhost.csv', ...)
rentabilidad_habitaciones.to_csv('rentabilidad_habitaciones.csv', ...)
```
**Nota:** Se usa `encoding='utf-8-sig'` (UTF-8 con BOM) para que Power BI interprete
correctamente tildes y caracteres especiales como ñ.

---

##  Dashboard Power BI

El archivo `Dashboard_Airbnb_BuenosAires.pbix` contiene 3 páginas:

| Página | Pregunta que responde | Visualizaciones |
|---|---|---|
| ¿Dónde invertir? | Ubicaciones más rentables | Treemap, Barras, KPIs, Slicer |
| Características Rentables | Qué tipo y características | Barras, Dona, Tarjetas |
| Precio vs Calificaciones | Relación precio-rating | Barras, Scatter, Texto |

### Fuentes de datos en Power BI:
- `airbnb_limpio.csv` → Base para KPIs y slicer
- `rentabilidad_barrio.csv` → Análisis geográfico
- `tipo_propiedad.csv` → Comparativa por tipo
- `superhost.csv` → Análisis de superhost
- `precio_por_rating.csv` → Precio por rango de calificación
- `precio_vs_rating.csv` → Scatter precio vs rating

---

##  Hallazgos Principales

| Pregunta | Hallazgo |
|---|---|
| Mejor barrio | Colegiales: mismo ingreso que Palermo ($23.910/mes) con menor inversión inicial |
| Mejor tipo | Entire home/apt: 2.5x más que Private room ($25.362 vs $10.157/mes) |
| Superhost | +16.6% de ingreso mensual vs no-superhost, gracias a precios 17% mayores |
| Mejor tamaño | 1 habitación: $24.097/mes con la misma ocupación (40%) que todos los tamaños |
| Precio-Rating | Correlación = 0.012: precio y calificación son variables independientes |

---

## Valentin Quiroga

**Proyecto Final | Digital House**
Carrera: Análisis de Datos  
Año: 2026
