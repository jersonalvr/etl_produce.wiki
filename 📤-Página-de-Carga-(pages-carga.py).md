# Descripción General

Esta página se encarga de la carga, transformación y validación de los datos provenientes de archivos Excel. Los datos son procesados y luego enviados a una base de datos Supabase para su almacenamiento y posterior análisis.

## Funciones Principales

### 1. Carga y Procesamiento de Archivos Excel

La función principal de esta página es permitir que los usuarios carguen archivos Excel que contienen datos sobre la pesca artesanal. El proceso incluye:

- **Carga del archivo**: Se utiliza la biblioteca `openpyxl` para abrir y leer el archivo Excel.
- **Extracción de datos**: Se recorren las hojas del libro de Excel para extraer la información relevante.

```python
def procesar_y_enviar_archivo(uploaded_file):
    """
    Flujo completo de procesamiento de archivos Excel.
    
    Pasos:
    1. Cargar libro de Excel con openpyxl.
    2. Extraer datos de cada hoja.
    3. Parsear y transformar datos.
    4. Validar y limpiar.
    5. Insertar en Supabase.
    6. Manejar relaciones entre tablas.
    """
    try:
        # Carga del archivo Excel
        wb = openpyxl.load_workbook(uploaded_file, data_only=True)
        
        for sheet_name in wb.sheetnames:
            # Procesamiento por hoja
            sheet = wb[sheet_name]
```

### 2. Validación de Datos

Antes de insertar los datos en la base de datos, se realizan varias validaciones:

#### Validación de Matrícula

Se verifica que la matrícula de la embarcación siga un patrón específico (ejemplo: `CE-XXXXX-YY`), utilizando expresiones regulares.

```python
def es_matricula_formal(matricula):
    """
    Valida si la matrícula sigue el patrón formal CE-XXXXX-YY.
    
    Patrón: 
    - Prefijo 'CE-'
    - 5 dígitos numéricos
    - 2 letras mayúsculas al final
    """
    patron = r'^CE-\d{5}-[A-Z]{2}$'
    return bool(re.match(patron, matricula))
```

#### Parseo de Fechas

Las fechas son convertidas a un formato estándar (`YYYY-MM-DD`) para asegurar consistencia.

```python
def parsear_fecha(fecha):
    """
    Convierte diferentes formatos de fecha a un formato estandarizado YYYY-MM-DD.
    
    Características:
    - Maneja datetime, strings con múltiples formatos.
    - Utiliza dateutil.parser para flexibilidad.
    """
    try:
        fecha_dt = parser.parse(fecha, dayfirst=True, fuzzy=True)
        return fecha_dt.strftime("%Y-%m-%d")
    except Exception as e:
        return None
```

### 3. Inserción en Supabase

Una vez que los datos han sido validados y transformados, se insertan en la base de datos Supabase. Esto incluye:

- **Creación de nuevas especies**: Si una especie no existe en la base de datos, se crea una nueva entrada.

```python
def get_o_crear_especie(supabase, nombre_comun, nombre_cientifico, tipo):
    """
    Proceso de gestión de especies en base de datos.
    
    Flujo:
    1. Buscar especie por nombre científico.
    2. Si no existe, crear nueva entrada.
    3. Retornar ID de especie.
    """
    try:
        response = supabase.table("especie").select("id").eq("nombre_cientifico", nombre_cientifico).execute()
        
        if response.data:
            return response.data[0]['id']
        else:
            response = supabase.table("especie").insert({
                "nombre_comun": nombre_comun,
                "nombre_cientifico": nombre_cientifico,
                "tipo": tipo,
                "volumen_total": 0
            }).execute()
            
            return response.data[0]['id']
    except Exception as e:
        logger.error(f"Error al procesar especie: {e}")
        return None
```

## Flujo Completo

El flujo de carga de datos es el siguiente:

1. **Carga del archivo Excel**: El usuario selecciona un archivo Excel y lo carga en la aplicación.
2. **Procesamiento por hoja**: Se itera sobre cada hoja del archivo para extraer datos.
3. **Validación y transformación de datos**: Se aplican las funciones de validación y transformación a cada fila de datos.
4. **Inserción en Supabase**: Para cada fila de datos procesada, se obtiene o crea la especie correspondiente, se valida la matrícula de la embarcación, y se insertan los datos de descarga en la tabla correspondiente.
5. **Manejo de relaciones**: Se manejan las relaciones entre las tablas `recopilacion`, `descarga`, `especie`, y `embarcacion` para asegurar que los datos estén correctamente relacionados.

### Manejo de Errores

Si ocurre un error durante el procesamiento de un archivo, se registra el error y se notifica al usuario. Esto permite que el usuario esté informado sobre cualquier problema que pueda surgir durante la carga de datos.

---

## Ejemplo de Uso

La función `show_carga()` se invoca al seleccionar la opción "Carga" en la barra de navegación de la aplicación. Esto muestra la interfaz de carga de archivos y permite al usuario seleccionar uno o varios archivos Excel para procesar.

```python
def show_carga():
    # Interfaz de carga de archivos
    uploaded_files = st.file_uploader("Sube tus reportes Excel", type=["xlsx"], accept_multiple_files=True)

    if uploaded_files:
        if st.button("Enviar a Supabase"):
            # Procesar cada archivo subido
            for uploaded_file in uploaded_files:
                procesar_y_enviar_archivo(uploaded_file)