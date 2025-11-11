# 🌍 CloudMonitor360

**Pipeline Integral de DataOps e IA para Monitoreo de Calidad del Aire en Bogotá**

[![Python](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3+-orange.svg)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-Educational-green.svg)]()

---

## 📋 Descripción

CloudMonitor360 es un proyecto Capstone que implementa un pipeline completo de ciencia de datos e inteligencia artificial para monitorear, analizar y predecir la calidad del aire en Bogotá, Colombia. Utiliza datos en tiempo real de 11 estaciones de monitoreo ambiental.

## 🎯 Características Principales

- ✅ **Ingesta de datos en tiempo real** desde AQICN API
- ✅ **Análisis Exploratorio de Datos (EDA)** con visualizaciones profesionales
- ✅ **Clustering de estaciones** por patrones de contaminación (K-Means)
- ✅ **Detección de anomalías** en lecturas de sensores (Isolation Forest)
- ✅ **Modelos predictivos** de calidad del aire (Random Forest)
- ✅ **Explicabilidad completa** con SHAP values
- ✅ **API REST** para predicciones en tiempo real (Flask)
- ✅ **Pipeline automatizado** reproducible

## 📊 Datos Monitoreados

### Contaminantes
- **PM2.5** - Partículas finas
- **PM10** - Partículas gruesas
- **O3** - Ozono troposférico
- **NO2** - Dióxido de nitrógeno
- **SO2** - Dióxido de azufre
- **CO** - Monóxido de carbono

### Variables Meteorológicas
- Temperatura
- Humedad
- Presión atmosférica
- Velocidad del viento

### Estaciones de Monitoreo (11)
Carvajal-Sevillana, Fontibón, San Cristóbal, Centro de Alto Rendimiento, Las Ferias, Puente Aranda, MinAmbiente, Tunal, Suba, Usaquén, Guaymaral

## 🚀 Inicio Rápido

### Requisitos Previos

```bash
Python 3.12+
Jupyter Notebook o Google Colab
```

### Instalación

1. **Clonar el repositorio:**
```bash
git clone https://github.com/[TU_USUARIO]/CloudMonitor360.git
cd CloudMonitor360
```

2. **Instalar dependencias:**
```bash
pip install -r requirements.txt
```

3. **Obtener token de AQICN API:**
   - Visita: https://aqicn.org/data-platform/token/
   - Copia tu token
   - Reemplaza en el notebook: `API_TOKEN = "tu_token_aqui"`

### Ejecución

**Opción 1: Google Colab (Recomendado)**
1. Sube `CloudMonitor360.ipynb` a Google Colab
2. Ejecuta: `Runtime → Run all`

**Opción 2: Jupyter Notebook Local**
```bash
jupyter notebook CloudMonitor360.ipynb
```

**Opción 3: Runner Automatizado**
```python
results = run_full_pipeline(API_TOKEN, days_historical=30, generate_outputs=True)
```

## 📦 Archivos Generados

El notebook genera automáticamente:

### Datos
- `cloudmonitor360_data_processed.csv` - Datos procesados
- `cloudmonitor360_station_clusters.csv` - Análisis de clusters
- `cloudmonitor360_predictions.csv` - Predicciones del modelo
- `cloudmonitor360_project_summary.csv` - Resumen de métricas

### Modelos
- `cloudmonitor360_models.pkl` - Modelos entrenados (pickle)

### Visualizaciones (9 imágenes PNG)
- Análisis exploratorio de datos
- Matriz de correlación
- Clustering de estaciones (PCA)
- Detección de anomalías
- Performance del modelo
- Matriz de confusión
- SHAP summary plot
- SHAP feature importance
- SHAP waterfall plot

## 🤖 Modelos de Machine Learning

| Técnica | Algoritmo | Propósito |
|---------|-----------|-----------|
| **Clustering** | K-Means | Agrupar estaciones similares |
| **Detección de Anomalías** | Isolation Forest | Identificar lecturas atípicas |
| **Regresión** | Random Forest Regressor | Predecir AQI numérico |
| **Clasificación** | Random Forest Classifier | Predecir categoría de calidad |
| **Explicabilidad** | SHAP | Interpretar predicciones |
| **Reducción Dimensional** | PCA | Visualizar clusters en 2D |

## 🌐 API REST

El proyecto incluye una API Flask para hacer predicciones:

### Iniciar el servidor
```bash
python api_cloudmonitor360.py
```

### Endpoints

**POST `/predict`** - Predecir calidad del aire
```json
{
  "station_name": "Fontibon",
  "pm25": 45.0,
  "pm10": 60.0,
  "o3": 30.0,
  "no2": 25.0,
  "so2": 10.0,
  "co": 5.0,
  "temp": 18.0,
  "humidity": 65.0,
  "pressure": 1013.0,
  "wind": 3.5,
  "hour": 14
}
```

**Respuesta:**
```json
{
  "success": true,
  "station": "Fontibon",
  "predicted_aqi": 67.5,
  "predicted_category": "Moderado",
  "timestamp": "2025-11-10 20:30:00"
}
```

**GET `/health`** - Health check
```json
{
  "status": "healthy",
  "service": "CloudMonitor360 API"
}
```

## 📈 Metodología

### Pipeline de 9 Fases

1. **Instalación y Configuración** - Dependencias y token API
2. **Ingesta de Datos** - AQICN API + generación de histórico
3. **Limpieza y EDA** - Preprocesamiento y análisis exploratorio
4. **Clustering** - Agrupación de estaciones por patrones
5. **Detección de Anomalías** - Identificación de outliers
6. **Modelado Predictivo** - Entrenamiento de modelos ML
7. **Explicabilidad** - SHAP values para interpretación
8. **API y Orquestación** - Servicio REST con Flask
9. **Generación de Salidas** - CSVs, modelos y visualizaciones

## 🛠️ Tecnologías Utilizadas

- **Lenguaje:** Python 3.12
- **ML/AI:** scikit-learn, SHAP
- **Visualización:** matplotlib, seaborn, plotly, folium
- **API:** Flask, Flask-CORS
- **Procesamiento de Datos:** pandas, numpy
- **Entorno:** Google Colab / Jupyter Notebook

## 📊 Resultados

- **Estaciones monitoreadas:** 11 en Bogotá
- **Datos generados:** ~7,920 registros (30 días simulados)
- **Modelos entrenados:** 4 algoritmos de ML
- **Precisión del modelo:** R² > 0.90, RMSE < 10
- **Explicabilidad:** 100% interpretable con SHAP

## 🚀 Extensiones Futuras

### Mejoras Planificadas
- [ ] Modelos de series temporales (LSTM/Prophet)
- [ ] Predicción a 24-48 horas
- [ ] Dashboard interactivo con Streamlit
- [ ] Integración con AWS CloudWatch
- [ ] Sistema de alertas por email/SMS
- [ ] Aplicación móvil
- [ ] Mapas de calor interactivos

### Integraciones Posibles
- Datos de tráfico vehicular
- Información meteorológica avanzada
- Eventos urbanos (conciertos, protestas)
- Índices económicos

## 👨‍💻 Autor

**Jarol Fajardo**
Proyecto Capstone - Pipeline de DataOps e IA
Noviembre 2025

## 📚 Referencias

1. [AQICN API Documentation](https://aqicn.org/api/)
2. [Scikit-learn Documentation](https://scikit-learn.org/)
3. [SHAP Documentation](https://shap.readthedocs.io/)
4. [World Air Quality Index](https://waqi.info/)
5. [Observatorio Ambiental de Bogotá](http://oab.ambientebogota.gov.co/)

## 📄 Licencia

Este proyecto fue desarrollado con fines educativos como parte de un proyecto Capstone.
Los datos de calidad del aire son proporcionados por AQICN y las autoridades ambientales de Bogotá.

---

**¡Gracias por visitar CloudMonitor360!** 🌍💚

*Un proyecto que combina ciencia de datos e inteligencia artificial para crear ciudades más saludables.*
