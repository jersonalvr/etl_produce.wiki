## Descripción General

La página de dashboard proporciona una interfaz para realizar análisis exploratorios de datos (EDA). Se presentan gráficos y estadísticas que permiten a los usuarios explorar los datos de pesca de manera interactiva.

## Proceso de Análisis

### 1. Carga de Datos

Los datos se cargan desde el archivo Excel y se preparan para el análisis.

```python
df = cargar_datos('data/data.xlsx')
```

### 2. Preparación de Datos

Se realizan transformaciones iniciales para facilitar el análisis:

```python
# Convertir columnas de fecha
df['Inicio_Faena'] = pd.to_datetime(df['Inicio_Faena'])
df = df.sort_values('Inicio_Faena')
```

### 3. Visualizaciones Interactivas

Se implementan múltiples tipos de visualizaciones:

#### a) Volumen de Captura por Especie

Genera un gráfico de líneas que muestra el volumen de captura por especie a lo largo del tiempo.

```python
def grafico_volumen_por_especie(df):
    """
    Genera un gráfico de líneas que muestra el volumen de captura 
    por especie a lo largo del tiempo.
    """
    fig = px.line(
        df, 
        x='Inicio_Faena', 
        y='Volumen_Kg', 
        color='Especie',
        title='Volumen de Kg capturado por Especie a lo largo del tiempo'
    )
    return fig
```

#### b) Distribución de Capturas por Aparejo

Crea un gráfico de barras que muestra la captura total por especie y aparejo de pesca.

```python
def grafico_capturas_por_aparejo(df):
    """
    Crea un gráfico de barras que muestra la captura total 
    por especie y aparejo de pesca.
    """
    df_agrupado = df.groupby(['Especie', 'Aparejo'])['Volumen_Kg'].sum().unstack()
    
    fig = px.bar(
        df_agrupado, 
        title='Captura total por especie y aparejo',
        labels={'value': 'Kilos', 'index': 'Especie'}
    )
    return fig
```

#### c) Mapa de Ubicaciones de Captura

Genera un mapa interactivo que muestra las ubicaciones de las capturas utilizando **Folium**.

```python
def generar_mapa_capturas(df):
    """
    Genera un mapa interactivo que muestra las ubicaciones 
    de las capturas utilizando Folium.
    """
    mapa = folium.Map(location=[df['Origen_Latitud'].mean(), 
                                df['Origen_Longitud'].mean()], 
                      zoom_start=6)
    
    # Añadir marcadores para cada punto de captura
    for idx, row in df.iterrows():
        folium.Marker(
            location=[row['Origen_Latitud'], row['Origen_Longitud']],
            popup=f"Especie: {row['Especie']}, Volumen: {row['Volumen_Kg']} Kg"
        ).add_to(mapa)
    
    return mapa
```

### 4. Análisis Estadístico

Se incluyen funciones para calcular estadísticas descriptivas:

```python
def calcular_estadisticas_descriptivas(df):
    """
    Calcula estadísticas descriptivas para variables numéricas.
    """
    columnas_numericas = [
        'Volumen_Kg', 
        'Precio_Kg', 
        'Millas_Recorridas', 
        'Temperatura_Agua_°C'
    ]
    
    estadisticas = df[columnas_numericas].describe()
    return estadisticas
```

### 5. Componentes Interactivos

Se utilizan widgets de **Streamlit** para permitir la interacción del usuario:

```python
def show_dashboard():
    # Selector de especies
    especies = df['Especie'].unique()
    especies_seleccionadas = st.multiselect(
        'Selecciona las especies', 
        options=especies, 
        default=especies
    )
    
    # Filtrar datos según especies seleccionadas
    df_filtrado = df[df['Especie'].isin(especies_seleccionadas)]
    
    # Mostrar gráficos
    st.plotly_chart(grafico_volumen_por_especie(df_filtrado))
    st.plotly_chart(grafico_capturas_por_aparejo(df_filtrado))
    
    # Mostrar mapa
    mapa = generar_mapa_capturas(df_filtrado)
    folium_static(mapa)
```

## Resumen

La página de Dashboard permite realizar un análisis interactivo de los datos de pesca. Los usuarios pueden explorar el volumen de captura por especie, la distribución de capturas por aparejo, y visualizar las ubicaciones de las capturas en un mapa interactivo. Además, se ofrece un análisis estadístico detallado de las variables numéricas para obtener una comprensión más profunda de los datos.