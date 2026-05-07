# 📊 Proyecto Analítica: Predicción de Homicidios en Colombia

## ✅ Configuración Completada

Tu proyecto ha sido actualizado para asegurar total compatibilidad. Los cambios realizados incluyen:

### 📦 Dependencias Actualizadas
El archivo `requirements.txt` ahora contiene todas las dependencias necesarias:
- **streamlit** - Para la interfaz web
- **pandas** - Para manipulación de datos
- **matplotlib** - Para gráficos
- **joblib** - Para cargar modelos
- **scikit-learn** - Para predicciones
- **openpyxl** - Para leer archivos Excel
- **fastapi & uvicorn** - Para API REST

### 🔧 Mejoras en app2.py
✓ Validación robusta de archivos de modelo y datos  
✓ Manejo de errores mejorado con mensajes claros  
✓ Caché inteligente para mejor rendimiento  
✓ Validación de características del modelo  
✓ Compatibilidad total con el modelo guardado  

## 🚀 Cómo Ejecutar

### 1. Instalar Dependencias
```bash
pip install -r requirements.txt
```

### 2. Ejecutar la Aplicación Streamlit
```bash
streamlit run app2.py
```

La aplicación se abrirá en `http://localhost:8501`

### 3. Ejecutar la API (opcional)
```bash
python -m uvicorn app:app --reload
```

La API estará disponible en `http://localhost:8000`

## 📁 Estructura del Proyecto

```
Proyecto Annalitica/
├── app.py                                    (API FastAPI)
├── app2.py                                   (Interfaz Streamlit) ✅ ACTUALIZADO
├── requirements.txt                          (Dependencias) ✅ ACTUALIZADO
├── mejor_modelo_homicidios.joblib           (Modelo entrenado)
├── HOMICIDIO_Poblacion_InnerJoin.xlsx       (Datos principales)
├── HOMICIDIO_Poblacion_Educacion_InnerJoin.xlsx
├── Entrenamiento y Prediccion.ipynb
└── exportar_mejor_modelo.py
```

## 📋 Requisitos del Entorno
- Python 3.11.0 (configurado)
- Virtual Environment (.venv)
- 2GB RAM mínimo
- Archivos de datos y modelo en el directorio actual

## ✨ Características de la Aplicación

### Secciones Disponibles
1. **🏠 Inicio** - Resumen del modelo y visualización de datos
2. **🔮 Predicción** - Simulador de predicciones por departamento y año
3. **📌 Comparación 2021** - Análisis real vs estimado
4. **📊 Análisis** - Hallazgos y metodología
5. **📋 Datos** - Visualización de la base de datos
6. **💡 Insights** - Conclusiones finales
7. **📄 Acerca del proyecto** - Información del equipo

## 🔍 Validaciones Implementadas

✓ Verificación de existencia de archivos  
✓ Validación de estructura del modelo  
✓ Manejo de valores faltantes (NaN)  
✓ Validación de características del modelo  
✓ Validación de datos vacíos  

## 📊 Métricas del Modelo

El modelo se evalúa con:
- **MAPE** - Error porcentual absoluto medio
- **MAE** - Error absoluto medio
- **RMSE** - Raíz del error cuadrático medio
- **R²** - Coeficiente de determinación

## 🆘 Solución de Problemas

### Error: "Archivo no encontrado"
→ Asegúrate de que los archivos Excel y .joblib estén en el mismo directorio que los scripts

### Error: "Clave requerida no encontrada"
→ Verifica que el modelo fue guardado correctamente con todas las métricas

### Aplicación lenta
→ Los datos se cachean automáticamente. Solo se cargan una vez.

## 📝 Notas Importantes

- El archivo `mejor_modelo_homicidios.joblib` contiene el modelo entrenado y debe estar presente
- Los datos se cargan desde `HOMICIDIO_Poblacion_InnerJoin.xlsx`
- Las predicciones usan extrapolación lineal combinada con el modelo ML
- Todos los inputs se validan automáticamente

---

**Estado:** ✅ Proyecto completamente compatible y listo para usar

**Última actualización:** 2026-05-06
