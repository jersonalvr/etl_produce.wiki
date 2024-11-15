## Descripción General

La página de evaluación se centra en la validación y análisis del modelo predictivo. Se utilizan métricas de desempeño y se presentan gráficos para visualizar el rendimiento del modelo, permitiendo una interpretación clara de los resultados y su aplicabilidad.

## Proceso de Evaluación

### 1. Carga de Datos

Se cargan los datos necesarios para evaluar el modelo, generalmente desde el mismo archivo Excel utilizado para el entrenamiento.

```python
df = pd.read_excel('data/data.xlsx')
```

### 2. División de Datos

Al igual que en la página de modelo, los datos se dividen en conjuntos de entrenamiento y validación.

```python
X_train, X_val, y_train, y_val = train_test_split(X, y, test_size=0.2, random_state=42)
```

### 3. Entrenamiento del Modelo

Se entrena el modelo de **Random Forest** utilizando el conjunto de entrenamiento.

```python
modelo_rf.fit(X_train, y_train)
```

### 4. Evaluación de Métricas

Se calculan las métricas de desempeño del modelo y se muestran en la interfaz.

```python
y_pred = modelo_rf.predict(X_val)

mse = mean_squared_error(y_val, y_pred)
mae = mean_absolute_error(y_val, y_pred)
r2 = r2_score(y_val, y_pred)

# Mostrar métricas
st.write(f"MSE: {mse:.2f}")
st.write(f"MAE: {mae:.2f}")
st.write(f"R²: {r2:.2f}")
```

### 5. Visualización de Resultados

Se generan gráficos para visualizar los resultados de las predicciones en comparación con los valores reales.

```python
# Gráfico de Valores Reales vs Predichos
fig_real_vs_pred = px.scatter(x=y_val, y=y_pred, labels={'x': 'Valores Reales', 'y': 'Valores Predichos'},
                              title='Valores Reales vs Predichos')
fig_real_vs_pred.add_shape(type="line",
                           x0=y_val.min(), y0=y_val.min(),
                           x1=y_val.max(), y1=y_val.max(),
                           line=dict(color="Red", dash="dash"))
st.plotly_chart(fig_real_vs_pred, use_container_width=True)
```

**Interpretación de Gráficos:**  
Un gráfico de dispersión que muestra la relación entre los valores reales y los predichos. Si los puntos están cerca de la línea diagonal, significa que el modelo está haciendo un buen trabajo en las predicciones.

---

## Integración de la API de OpenAI en la Página de Evaluación

### 1. Configuración de la API

Primero, se necesita importar las bibliotecas necesarias y configurar la clave de API que se almacenará en los secretos de Streamlit.

```python
import requests
import streamlit as st

# Cargar la clave de RapidAPI desde los secretos de Streamlit
rapidapi_key = st.secrets["RAPIDAPI"]["key"]
```

### 2. Función para Generar Respuestas

Se define una función que se encarga de construir el **prompt** y hacer la solicitud a la API de OpenAI. Esta función toma como entrada las predicciones del modelo, los datos de entrada del usuario, el tipo de problema (regresión o clasificación), el nombre del modelo y las métricas del modelo.

```python
def generar_respuesta_rapidapi(prediccion, user_inputs, problem_type, model_name, metrics):
    url = "https://cheapest-gpt-4-turbo-gpt-4-vision-chatgpt-openai-ai-api.p.rapidapi.com/v1/chat/completions"
    
    # Construir el prompt basado en el tipo de problema
    if problem_type == 'regression':
        prompt = f"""Como un experto en ciencia de datos especializado en el análisis de la pesca artesanal en Áncash, explica los resultados del modelo de regresión {model_name}. 
        Las predicciones de ganancias son: {prediccion[:5]} (mostrando 5 de {len(prediccion)}). 
        Métricas del modelo: MSE = {metrics['MSE']:.4f}, R² = {metrics['R2']:.4f}.
        Considera factores como el volumen de pesca, condiciones ambientales (temperatura del agua, salinidad, velocidad del viento), costos operativos (combustible) y precios de mercado.
        Explica cómo estos factores podrían influir en las ganancias predichas y qué implicaciones tienen estos resultados para los pescadores artesanales y las políticas pesqueras en Áncash.
        Utiliza un lenguaje claro y conciso para que un funcionario del gobierno local pueda entender los resultados y sus implicaciones."""
    else:
        prompt = f"""Como un experto en ciencia de datos especializado en el análisis de la pesca artesanal en Áncash, explica los resultados del modelo de clasificación {model_name}. 
        Las predicciones son: {prediccion[:5]} (mostrando 5 de {len(prediccion)}). 
        Métricas del modelo: Accuracy = {metrics['Accuracy']:.4f}, F1 Score = {metrics['F1 Score']:.4f}.
        Considera factores como el tipo de especie pescada, el aparejo utilizado, la zona de pesca y las condiciones ambientales.
        Explica cómo estos factores podrían influir en las clasificaciones predichas y qué implicaciones tienen estos resultados para la gestión sostenible de los recursos pesqueros en Áncash.
        Utiliza un lenguaje claro y conciso para que un funcionario del gobierno local pueda entender los resultados y sus implicaciones."""

    payload = {
        "messages": [
            {
                "role": "user",
                "content": prompt
            }
        ],
        "model": "gpt-4",
        "max_tokens": 1500,
        "temperature": 0.7
    }

    headers = {
        "x-rapidapi-key": rapidapi_key,
        "x-rapidapi-host": "cheapest-gpt-4-turbo-gpt-4-vision-chatgpt-openai-ai-api.p.rapidapi.com",
        "Content-Type": "application/json"
    }

    try:
        response = requests.post(url, json=payload, headers=headers)
        response.raise_for_status()  # Raise an exception for bad status codes
        result = response.json()
        return result['choices'][0]['message']['content'].strip()
    except requests.RequestException as e:
        st.error(f"Error al comunicarse con la API: {e}")
        return "No se pudo generar la explicación."
    except Exception as e:
        st.error(f"Error inesperado: {e}")
        return "No se pudo generar la explicación."
```

### 3. Uso de la Función en la Evaluación del Modelo

Una vez que se generan las predicciones y se calculan las métricas, se llama a esta función para obtener la explicación correspondiente.

```python
# Entrenamiento y Evaluación de Modelos
for name, model in models.items():
    # Entrenar el modelo
    model.fit(X_train, y_train)

    # Realizar predicciones
    y_pred = model.predict(X_val)
    
    # Calcular métricas
    metrics = {
        'MSE': mean_squared_error(y_val, y_pred),
        'R2': r2_score(y_val, y_pred),
        'MAE': mean_absolute_error(y_val, y_pred)
    }
    
    # Generar explicación usando la API
    explicacion = generar_respuesta_rapidapi(
        prediccion=y_pred, 
        user_inputs={ 
            'Modelo': name,
            'Variables de Entrada': X_val.columns.tolist()
        },
        problem_type='regression',
        model_name=name,
        metrics=metrics
    )
    
    # Mostrar resultados en Streamlit
    with st.expander(f"Resultados del Modelo: {name}"):
        st.write("### Métricas del Modelo")
        st.metric("Error Cuadrático Medio (MSE)", metrics['MSE'])
        st.metric("Coeficiente de Determinación (R²)", metrics['R2'])
        st.metric("Error Absoluto Medio (MAE)", metrics['MAE'])
        
        st.write("### Explicación del Modelo")
        st.write(explicacion)
        
        # Visualización de predicciones vs valores reales
        fig = px.scatter(
            x=y_val, 
            y=y_pred, 
            labels={'x': 'Valores Reales', 'y': 'Valores Predichos'},
            title=f'Predicciones vs Valores Reales - {name}'
        )
        fig.add_trace(
            go.Scatter(
                x=[y_val.min(), y_val.max()], 
                y=[y_val.min(), y_val.max()], 
                mode='lines', 
                name='Línea Ideal',
                line=dict(color='red', dash='dash')
            )
        )
        st.plotly_chart(fig)
```

### 4. Manejo de Errores y Fallback

Es importante implementar mecanismos de manejo de errores para cuando la API no esté disponible.

```python
def generar_explicacion_fallback(metrics, model_name):
    """
    Genera una explicación predeterminada si la llamada a la API falla
    """
    explicacion = f"""
    ### Análisis de Modelo: {model_name}
    
    **Resumen de Desempeño:**
    - Error Cuadrático Medio (MSE): {metrics['MSE']:.4f}
    - Coeficiente de Determinación (R²): {metrics['R2

']:.4f}
    
    **Interpretación General:**
    El modelo muestra un rendimiento {
        'excelente' if metrics['R2'] > 0.8 else 
        'bueno' if metrics['R2'] > 0.6 else 
        'moderado' if metrics['R2'] > 0.4 else 
        'bajo'
    } en la predicción de los datos de pesca.
    
    Un R² de {metrics['R2']:.4f} indica que el modelo explica aproximadamente 
    {int(metrics['R2'] * 100)}% de la variabilidad en los datos de captura.
    """
    return explicacion
```

### 5. Interfaz de Usuario Mejorada

Crear una interfaz que permita a los usuarios explorar los resultados de manera interactiva.

```python
def show_evaluacion():
    st.title("Evaluación de Modelos Predictivos en Pesca Artesanal")
    
    # Selector de modelo
    modelos_disponibles = ['Random Forest', 'Gradient Boosting', 'Linear Regression']
    modelo_seleccionado = st.selectbox(
        "Selecciona un modelo para evaluar", 
        modelos_disponibles
    )
    
    # Botón para ejecutar evaluación
    if st.button("Evaluar Modelo"):
        with st.spinner(f"Evaluando modelo {modelo_seleccionado}..."):
            try:
                # Lógica de evaluación del modelo
                resultados = evaluar_modelo(modelo_seleccionado)
                
                # Mostrar resultados
                st.success("Evaluación completada")
                
                # Visualizaciones interactivas
                st.plotly_chart(resultados['grafico_predicciones'])
                st.write(resultados['explicacion'])
                
            except Exception as e:
                st.error(f"Error durante la evaluación: {e}")
                st.error("No se pudo completar la evaluación del modelo")
```

### 6. Consideraciones Adicionales

#### Seguridad de API
- Almacenar claves de API en secretos de Streamlit
- Implementar límites de tokens
- Manejar errores de conexión

#### Optimización de Prompts
- Ajustar los prompts para obtener explicaciones más precisas
- Incluir contexto específico del dominio de pesca artesanal

#### Logging
- Implementar logging para rastrear llamadas de API
- Monitorear el uso y rendimiento

```python
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

def log_api_call(model_name, metrics):
    logger.info(f"API Call - Model: {model_name}, MSE: {metrics['MSE']}, R2: {metrics['R2']}")
```