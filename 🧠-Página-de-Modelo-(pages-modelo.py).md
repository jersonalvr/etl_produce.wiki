## Descripción General

La página de modelo se encarga de construir un modelo predictivo utilizando técnicas de machine learning, específicamente un modelo de Random Forest. Este modelo se utiliza para predecir el volumen de captura basado en diversas características.

## Proceso de Modelado

### 1. Carga y Preprocesamiento de Datos

Los datos se cargan desde un archivo Excel y se preprocesan para preparar las características y la variable objetivo.

```python
# Cargar los datos
df = pd.read_excel('data/data.xlsx')

# Normalización de datos
scaler = MinMaxScaler()
df_normalized = df.copy()
df_normalized[selected_columns] = scaler.fit_transform(df[selected_columns])
```

- **Normalización**: Se utiliza `MinMaxScaler` para escalar las características entre 0 y 1. Esto es esencial para algoritmos como Random Forest, que son sensibles a la escala de los datos.

### 2. División de Datos

Los datos se dividen en conjuntos de entrenamiento y validación para evaluar el rendimiento del modelo.

```python
X = df_normalized[selected_columns]
y = df_normalized['Volumen_Kg']

X_train, X_val, y_train, y_val = train_test_split(X, y, test_size=0.2, random_state=42)
```

### 3. Entrenamiento del Modelo

Se entrena un modelo de Random Forest utilizando el conjunto de entrenamiento.

```python
modelo_rf = RandomForestRegressor(n_estimators=100, random_state=42)
modelo_rf.fit(X_train, y_train)
```

- **n_estimators**: Este parámetro determina cuántos árboles se utilizarán en el bosque. Un mayor número de árboles puede mejorar la precisión pero también aumentará el tiempo de entrenamiento.

### 4. Evaluación del Modelo

Se evalúa el modelo utilizando métricas como el Error Cuadrático Medio (MSE), el Error Absoluto Medio (MAE) y el Coeficiente de Determinación (R²).

```python
y_pred = modelo_rf.predict(X_val)

mse = mean_squared_error(y_val, y_pred)
mae = mean_absolute_error(y_val, y_pred)
r2 = r2_score(y_val, y_pred)
```

#### Interpretación de Métricas:
- **MSE**: Mide la media de los errores al cuadrado. Un valor menor indica un mejor desempeño.
- **MAE**: Representa el error absoluto promedio en las predicciones.
- **R²**: Indica la proporción de variabilidad de la variable dependiente que es explicada por el modelo.

### 5. Predicción

Se proporciona una interfaz para que los usuarios ingresen características y generen predicciones sobre el volumen de captura.

```python
def generar_prediccion(caballos_motor, millas_recorridas, precio_kg, talla_cm, ...):
    nuevos_datos = np.array([[caballos_motor, millas_recorridas, precio_kg, talla_cm, ...]])
    nuevos_datos_normalizados = scaler.transform(nuevos_datos)
    prediccion = modelo_rf.predict(nuevos_datos_normalizados)
    return prediccion[0]
```

## Ejemplo de Uso

### Función `show_modelo`

La función `show_modelo()` se invoca al seleccionar la opción "Modelo" en la barra de navegación de la aplicación. Esta función presenta una interfaz donde los usuarios pueden ingresar los parámetros necesarios para realizar una predicción.

```python
def show_modelo():
    st.title('Modelo de Random Forest para Pesca Artesanal en Coishco')
    st.write("Esta aplicación permite visualizar la importancia de las características en un modelo de Random Forest para la predicción del volumen de captura.")

    # Campos de entrada para el usuario
    caballos_motor = st.slider("Caballos de Motor", 10, 50, 20)
    millas_recorridas = st.slider("Millas Recorridas", 1, 100, 10)
    precio_kg = st.slider("Precio por Kg", 1.0, 55.0, 15.0)
    talla_cm = st.slider("Talla del Pescado (cm)", 10, 150, 30)

    # Botón para generar predicción
    if st.button("Generar Predicción"):
        prediccion = generar_prediccion(caballos_motor, millas_recorridas, precio_kg, talla_cm)
        st.success(f"Predicción del Volumen Capturado: {prediccion:.2f} Kg")
```

### Interfaz de Usuario

Se utilizan **sliders** para que los usuarios ajusten los parámetros de entrada. Una vez que el usuario hace clic en el botón **"Generar Predicción"**, se llama a la función `generar_prediccion()` y se muestra el resultado de la predicción del volumen de captura en **kilogramos**.