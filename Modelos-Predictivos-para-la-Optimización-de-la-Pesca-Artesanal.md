## 📄 Inicio

### Descripción del Proyecto
El proyecto tiene como objetivo el desarrollo de modelos predictivos que optimicen la productividad y rentabilidad de la pesca artesanal en Perú, utilizando datos históricos y variables ambientales para generar predicciones precisas.

### Contexto
- **Población de Pescadores**: Más de 88,000 pescadores artesanales en Perú.
- **Contribución a la Alimentación**: Más del 64% de los productos marinos para consumo humano directo provienen de la pesca artesanal.

### Objetivos del Proyecto

- **Objetivo General**: Determinar las condiciones óptimas para la pesca artesanal en diversas regiones del país.

- **Objetivos Específicos**:
    1. Identificar horarios de mayor productividad.
    2. Analizar la relación entre tamaño de capturas y precio de mercado.
    3. Comparar volúmenes de captura a lo largo del día.
    4. Validar un modelo predictivo para mejorar la rentabilidad y sostenibilidad.

---

### Estructura de la Base de Datos

#### Tablas y Relaciones

##### Tabla **embarcacion**

```sql
CREATE TABLE IF NOT EXISTS embarcacion (
    id SERIAL PRIMARY KEY,
    matricula VARCHAR(255) UNIQUE NOT NULL,
    nombre VARCHAR(255) NOT NULL,
    condicion VARCHAR(255),
    es_formal BOOLEAN DEFAULT TRUE
);
```

##### Tabla **especie**

```sql
CREATE TABLE IF NOT EXISTS especie (
    id SERIAL PRIMARY KEY,
    nombre_comun VARCHAR(255) NOT NULL,
    nombre_cientifico VARCHAR(255) NOT NULL,
    tipo VARCHAR(255),
    volumen_total DECIMAL DEFAULT 0
);
```

##### Tabla **embarcacion_especies**

```sql
CREATE TABLE IF NOT EXISTS embarcacion_especies (
    id SERIAL PRIMARY KEY,
    embarcacion_id INT NOT NULL REFERENCES embarcacion(id) ON DELETE CASCADE,
    especie_id INT NOT NULL REFERENCES especie(id) ON DELETE CASCADE,
    cantidad INT NOT NULL,
    es_formal BOOLEAN
);
```

##### Tabla **recopilacion**

```sql
CREATE TABLE IF NOT EXISTS recopilacion (
    id SERIAL PRIMARY KEY,
    nombre_recopilador VARCHAR(255) NOT NULL,
    zona_operacion TEXT,
    fecha_registro DATE 
);
```

##### Tabla **descarga**

```sql
CREATE TABLE IF NOT EXISTS descarga (
    id SERIAL PRIMARY KEY,
    nombre_comun VARCHAR(255) NOT NULL,
    nombre_cientifico VARCHAR(255),
    tipo VARCHAR(255),
    destino VARCHAR(255),
    cantidad INT,
    unidad_medida VARCHAR(255),
    volumen DECIMAL,
    aparejo VARCHAR(255),
    procedencia TEXT,
    embarcacion_id INT REFERENCES embarcacion(id),
    matricula VARCHAR(255),
    tripulantes INT,
    dias_de_faena INT,
    horas_de_faena INT,
    hora_de_descarga TIME,
    es_formal BOOLEAN,
    registro VARCHAR(255) UNIQUE,
    recopilacion_id INT REFERENCES recopilacion(id),
    es_informal BOOLEAN DEFAULT FALSE
);
```

##### Tabla **descarga_especies**

```sql
CREATE TABLE IF NOT EXISTS descarga_especies (
    id SERIAL PRIMARY KEY,
    descarga_id INT NOT NULL REFERENCES descarga(id) ON DELETE CASCADE,
    especie_id INT NOT NULL REFERENCES especie(id) ON DELETE CASCADE,
    cantidad INT
);
```

### Funciones y Triggers

#### Función para Marcar Descargas Informales

```sql
CREATE OR REPLACE FUNCTION marcar_descarga_informal() 
RETURNS TRIGGER AS $$
BEGIN
    IF NEW.matricula !~ '^CE-\d{5}-[A-Z]{2}$' THEN
        NEW.es_informal := TRUE;
    ELSE
        NEW.es_informal := FALSE;
    END IF;
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trigger_marcado_informal
BEFORE INSERT ON descarga
FOR EACH ROW
EXECUTE FUNCTION marcar_descarga_informal();
```

---

### Variables Recopiladas

- **Embarcaciones**: Matrícula, nombre, condición.
- **Especies**: Nombre común, nombre científico, tipo, volumen total.
- **Descargas**: Detalles de captura, condiciones de faena, tripulantes, etc.

### Fuentes de Datos

- Encuestas en campo.
- Ministerio de la Producción (PRODUCE).


