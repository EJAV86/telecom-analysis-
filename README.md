# Análisis de Clientes y Uso — EverPeak (ConnectaTel)

Proyecto de análisis exploratorio de datos (EDA) y segmentación de clientes para la compañía de telecomunicaciones ficticia **EverPeak**, desarrollado como parte del Sprint 6 del bootcamp de Análisis de Datos de TripleTen.

## 🎯 Objetivo

Analizar los datos de usuarios y uso del servicio (mensajes, llamadas, minutos) para:
- Limpiar y preparar los datos originales.
- Explorar distribuciones y detectar outliers.
- Segmentar a los clientes por edad y nivel de uso.
- Generar recomendaciones de negocio para ConnectaTel.

## 📂 Datos utilizados

El proyecto utiliza tres datasets:
- `plans` — información sobre los planes disponibles (Básico, Premium).
- `users` — datos demográficos de los usuarios (edad, ciudad, fecha de registro, plan, etc.).
- `usage` — registros individuales de mensajes y llamadas por usuario.

## 🧹 Limpieza de datos

Se identificaron y trataron los siguientes problemas en los datos originales:
- Valores centinela `-999` en la columna `age`.
- Símbolo `'?'` como marcador de ciudad desconocida en `city`.
- Fechas futuras inválidas en `reg_date`, reemplazadas con `pd.NaT`.
- Tras combinar `users` con la actividad agregada (`usage_agg`), 1 de 4000 usuarios no tenía registros de uso; sus columnas quedaron en `NaN` y se reemplazaron por `0`, ya que representan uso real (cero actividad), no un dato faltante.

## 📊 Análisis exploratorio

- Estadísticas descriptivas y distribución porcentual de planes.
- Histogramas de `age`, `cant_mensajes`, `cant_llamadas` y `cant_minutos_llamada`, comparando por tipo de plan.
- Identificación de outliers mediante boxplots y el método IQR.
- Decisión de tratamiento de outliers (mantener, dado que representan usuarios de alto consumo real, no errores de captura).

## 🧩 Segmentación de clientes

- **Por edad:** Joven (<30), Adulto (30-59), Adulto Mayor (60+).
- **Por nivel de uso:** Bajo uso, Uso medio, Alto uso, según cantidad de llamadas y mensajes.

## 💡 Principales hallazgos

- No se encontró una relación fuerte entre edad y nivel de uso.
- El plan Básico concentra más usuarios (64.9%) que Premium (35.1%), pero el comportamiento de uso no difiere sustancialmente entre planes.
- Existe un grupo de "power users" (outliers en mensajes, llamadas y minutos) con consumo notablemente superior a la media.

## 🚀 Recomendaciones de negocio

- Dirigir estrategias de upsell a usuarios de Alto uso que aún están en plan Básico.
- Crear un plan intermedio o promoción específica para los "power users" identificados.
- No priorizar la edad como criterio de segmentación comercial, ya que no mostró relación con el nivel de uso.

## 🛠️ Herramientas utilizadas

- Python (Jupyter Notebook)
- `pandas`, `numpy`
- `seaborn`, `matplotlib`

## 📁 Estructura del repositorio

```
├── everpeak_analysis.ipynb   # Notebook principal con el análisis completo
└── README.md                  # Este archivo
```

## ▶️ Cómo ejecutar

1. Clona este repositorio.
2. Abre `everpeak_analysis.ipynb` en Jupyter Notebook o JupyterLab.
3. Ejecuta las celdas en orden (de arriba hacia abajo).

---
*Proyecto desarrollado como parte del programa de Análisis de Datos de TripleTen.*
