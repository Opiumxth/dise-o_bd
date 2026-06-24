# Semana 06 — SQL: DDL (Lenguaje de Definición de Datos)

## Diseño de Bases de Datos · UNMSM 2026-I

---

# Objetivos

- Dominar los comandos DDL: CREATE, ALTER, DROP.
- Implementar todas las restricciones en SQL: PRIMARY KEY, FOREIGN KEY, UNIQUE, CHECK, NOT NULL, DEFAULT.
- Conocer los tipos de datos principales de MySQL.
- Implementar jerarquías supertipo/subtipo en SQL.
- Comprender las opciones ON DELETE / ON UPDATE.

---

# Conceptos clave

| Concepto | Descripción |
|----------|-------------|
| **DDL** | Data Definition Language — define y modifica la estructura de la BD |
| **CREATE** | Crea bases de datos, tablas, índices, vistas |
| **ALTER** | Modifica la estructura de tablas existentes |
| **DROP** | Elimina objetos de la BD |
| **Restricción** | Regla que limita los valores permitidos en una tabla |

---

# Explicación detallada

## 1. SQL: Visión general

SQL se divide en sub-lenguajes. Esta semana nos enfocamos en **DDL**:

```mermaid
graph TD
    SQL["SQL"] --> DDL["🟢 DDL<br/>CREATE, ALTER, DROP"]
    SQL --> DML["DML<br/>SELECT, INSERT, UPDATE, DELETE"]
    SQL --> DCL["DCL<br/>GRANT, REVOKE"]
    SQL --> TCL["TCL<br/>COMMIT, ROLLBACK"]
    style DDL fill:#4ecdc4,color:#fff
```

## 2. CREATE DATABASE y USE

```sql
CREATE DATABASE nombre_base_datos;
USE nombre_base_datos;
```

## 3. CREATE TABLE

La sintaxis general es:

```sql
CREATE TABLE [schema.]nombre_tabla (
    nombre_campo1 tipo_dato [restricciones_de_columna],
    nombre_campo2 tipo_dato [restricciones_de_columna],
    ...
    [restricciones_de_tabla]
);
```

## 4. Tipos de datos principales en MySQL

| Categoría | Tipo | Descripción | Ejemplo de uso |
|-----------|------|-------------|----------------|
| **Numéricos** | `INT` | Entero | IDs, cantidades |
| | `DECIMAL(p,s)` | Decimal exacto (p=total, s=decimales) | Precios, salarios |
| | `FLOAT`, `DOUBLE` | Punto flotante (aproximado) | Cálculos científicos |
| **Cadenas** | `CHAR(n)` | Longitud fija (siempre ocupa n bytes) | DNI, códigos |
| | `VARCHAR(n)` | Longitud variable (máx n) | Nombres, correos |
| | `TEXT` | Texto largo | Descripciones |
| **Fecha/Hora** | `DATE` | Fecha (YYYY-MM-DD) | Fechas de nacimiento |
| | `DATETIME` | Fecha y hora | Registros de eventos |
| | `TIMESTAMP` | Marca temporal auto-actualizable | Fecha de modificación |
| **Otros** | `BOOLEAN` | Verdadero/Falso | Flags, estados |
| | `BLOB` | Datos binarios | Imágenes, archivos |

> **Consejo:** Usa `CHAR` para datos de longitud fija (DNI, códigos postales) y `VARCHAR` para datos variables (nombres, correos). Usa `DECIMAL` para dinero (nunca `FLOAT`).

## 5. ALTER TABLE — Modificación de tablas

| Operación | Sintaxis | Ejemplo |
|-----------|----------|---------|
| **Agregar columna** | `ALTER TABLE t ADD COLUMN col tipo;` | `ALTER TABLE empleado ADD COLUMN email VARCHAR(100);` |
| **Modificar tipo** | `ALTER TABLE t MODIFY COLUMN col nuevo_tipo;` | `ALTER TABLE horario MODIFY COLUMN hora TIME;` |
| **Renombrar columna** | `ALTER TABLE t CHANGE COLUMN old new tipo;` | `ALTER TABLE horario CHANGE COLUMN hora_ini hora_inicio TIME;` |
| **Eliminar columna** | `ALTER TABLE t DROP COLUMN col;` | `ALTER TABLE empleado DROP COLUMN telefono;` |
| **Renombrar tabla** | `ALTER TABLE t RENAME TO nuevo;` | `ALTER TABLE horario RENAME TO horario_turno;` |

## 6. DROP TABLE

```sql
DROP TABLE [schema.]nombre_tabla;
```

> **¡Cuidado!** DROP TABLE elimina la tabla **y todos sus datos** permanentemente. Si otras tablas tienen FK referenciando a esta tabla, la operación fallará (a menos que uses CASCADE).

## 7. Implementación de restricciones ⭐⭐

Esta es la sección más crítica de la semana. Debes saber implementar **cada** restricción en SQL.

### 7.1. PRIMARY KEY

**Forma 1: En línea (columna simple)**
```sql
CREATE TABLE entrenamiento (
    entrenamiento_id INT PRIMARY KEY,
    nombre VARCHAR(30)
);
```

**Forma 2: Como restricción de tabla (con nombre)**
```sql
CREATE TABLE entrenamiento (
    entrenamiento_id INT NOT NULL,
    nombre VARCHAR(30),
    CONSTRAINT pk_entrenamiento PRIMARY KEY (entrenamiento_id)
);
```

**Forma 3: Clave primaria compuesta**
```sql
CREATE TABLE empleado_entrenamiento (
    empleado_id INT NOT NULL,
    entrenamiento_id INT NOT NULL,
    CONSTRAINT pk_emp_ent PRIMARY KEY (empleado_id, entrenamiento_id)
);
```

**Forma 4: Con ALTER TABLE**
```sql
ALTER TABLE entrenamiento
    ADD CONSTRAINT pk_entrenamiento PRIMARY KEY (entrenamiento_id);
```

### 7.2. FOREIGN KEY

**Forma 1: En línea**
```sql
CREATE TABLE falta (
    falta_id INT PRIMARY KEY,
    empleado_id INT NOT NULL REFERENCES empleado(empleado_id),
    dia DATETIME NOT NULL
);
```

**Forma 2: Como restricción de tabla (con nombre)**
```sql
CREATE TABLE falta (
    falta_id INT PRIMARY KEY,
    empleado_id INT NOT NULL,
    dia DATETIME NOT NULL,
    CONSTRAINT fk_falta_emp FOREIGN KEY (empleado_id)
        REFERENCES empleado(empleado_id)
);
```

**Forma 3: Con ALTER TABLE**
```sql
ALTER TABLE falta
    ADD CONSTRAINT fk_falta_emp FOREIGN KEY (empleado_id)
    REFERENCES empleado(empleado_id);
```

**FK recursiva (auto-referencial):**
```sql
CREATE TABLE empleado (
    dni CHAR(8) PRIMARY KEY,
    nombre VARCHAR(30) NOT NULL,
    jefe CHAR(8) REFERENCES empleado(dni),  -- FK sobre sí misma
    salario DECIMAL(10,2) NOT NULL
);
```

### 7.3. UNIQUE

```sql
-- En línea
correo_electronico VARCHAR(100) NOT NULL UNIQUE

-- Como restricción de tabla
CONSTRAINT uq_alumno_correo UNIQUE(correo_electronico)

-- Con ALTER TABLE
ALTER TABLE alumno ADD CONSTRAINT uq_correo UNIQUE(correo_electronico);
```

### 7.4. CHECK

```sql
-- CHECK simple
salario DECIMAL(10,2) CHECK (salario > 0)

-- CHECK con BETWEEN
bono INT DEFAULT 0,
CONSTRAINT limite_bonos CHECK (bono BETWEEN 0 AND 10000)

-- CHECK con IN (valores enumerados)
ciudad VARCHAR(20) CHECK (ciudad IN ('Lima', 'Arequipa', 'Trujillo'))

-- CHECK con condición compleja (XOR)
CHECK ((placa IS NULL AND dni IS NOT NULL)
    OR (placa IS NOT NULL AND dni IS NULL))
```

### 7.5. NOT NULL y DEFAULT

```sql
nombre VARCHAR(30) NOT NULL,              -- Obligatorio
creditos INT DEFAULT 0,                    -- Valor por defecto
fecha TIMESTAMP DEFAULT CURRENT_TIMESTAMP  -- Fecha automática
```

## 8. Implementación de Supertipos/Subtipos en SQL ⭐

El patrón clave: **la PK del subtipo ES TAMBIÉN FK al supertipo**.

```sql
-- Supertipo
CREATE TABLE Persona (
    dni CHAR(8) PRIMARY KEY,
    nombre VARCHAR(20) NOT NULL
);

-- Subtipo 1
CREATE TABLE Estudiante (
    dni_est CHAR(8) PRIMARY KEY REFERENCES Persona(dni),
    promedio DECIMAL(4,2)
);

-- Subtipo 2
CREATE TABLE Profesor (
    dni_prof CHAR(8) PRIMARY KEY REFERENCES Persona(dni),
    registro VARCHAR(5)
);
```

Este patrón garantiza que:
1. Cada subtipo está vinculado a una entidad del supertipo
2. La PK del subtipo tiene los mismos valores que la PK del supertipo
3. No puede existir un estudiante sin ser primero persona

## 9. ON DELETE / ON UPDATE ⭐

Estas opciones definen qué pasa con las filas hijas cuando se modifica/elimina la fila padre:

| Opción | Comportamiento | Caso de uso |
|--------|---------------|-------------|
| `CASCADE` | Borra/actualiza las filas hijas junto con el padre | Relaciones de composición |
| `SET NULL` | Pone NULL en la FK de las filas hijas | Relaciones opcionales |
| `RESTRICT` / `NO ACTION` | **Impide** la operación si hay filas hijas | Proteger datos críticos |
| `SET DEFAULT` | Pone el valor por defecto en la FK | Valores de respaldo |

**Ejemplos del Lab5:**

```sql
-- Si se borra un profesor, el curso queda sin docente (SET NULL)
CONSTRAINT fk_curso_profesor
    FOREIGN KEY (docente) REFERENCES Profesor(id_profesor)
    ON DELETE SET NULL
    ON UPDATE CASCADE;

-- Si se borra un curso, se borran todas las matrículas (CASCADE)
CONSTRAINT fk_matricula_curso
    FOREIGN KEY (curso) REFERENCES Curso(id_curso)
    ON DELETE CASCADE;
```

---

# Ejemplos

### Ejemplo 1: CREATE TABLE completo del Lab5 SistemaUniversidad

```sql
CREATE DATABASE Universidad;
USE Universidad;

-- 1. Tabla Profesor (sin dependencias)
CREATE TABLE Profesor (
    id_profesor INT AUTO_INCREMENT,
    nombre VARCHAR(50) NOT NULL,
    apellido VARCHAR(50) NOT NULL,
    especialidad VARCHAR(100),
    PRIMARY KEY (id_profesor)
);

-- 2. Tabla Alumno (sin dependencias)
CREATE TABLE Alumno (
    id_alumno INT AUTO_INCREMENT,
    nombre VARCHAR(50) NOT NULL,
    apellido VARCHAR(50) NOT NULL,
    correo_electronico VARCHAR(100) NOT NULL UNIQUE,
    creditos_disponibles INT DEFAULT 0 CHECK (creditos_disponibles >= 0),
    PRIMARY KEY (id_alumno)
);

-- 3. Tabla Curso (depende de Profesor)
CREATE TABLE Curso (
    id_curso INT AUTO_INCREMENT,
    nombre_curso VARCHAR(100) NOT NULL,
    creditos INT CHECK (creditos > 0),
    docente INT,
    PRIMARY KEY (id_curso),
    CONSTRAINT fk_curso_profesor
        FOREIGN KEY (docente) REFERENCES Profesor(id_profesor)
        ON DELETE SET NULL ON UPDATE CASCADE
);

-- 4. Tabla Matricula (depende de Alumno y Curso)
CREATE TABLE Matricula (
    id_matricula INT AUTO_INCREMENT,
    estudiante INT NOT NULL,
    curso INT NOT NULL,
    fecha_matricula TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    PRIMARY KEY (id_matricula),
    CONSTRAINT fk_matricula_alumno
        FOREIGN KEY (estudiante) REFERENCES Alumno(id_alumno) ON DELETE CASCADE,
    CONSTRAINT fk_matricula_curso
        FOREIGN KEY (curso) REFERENCES Curso(id_curso) ON DELETE CASCADE
);
```

**Observa:**
- Las tablas sin dependencias se crean **primero** (Profesor, Alumno)
- Las tablas que referencian a otras se crean **después** (Curso, Matricula)
- Cada restricción tiene nombre descriptivo (`fk_curso_profesor`, `fk_matricula_alumno`)

### Ejemplo 2: Sistema con CHECK complejo (exclusión mutua)

```sql
-- Una factura es de un cliente XOR de un auto, nunca ambos
CREATE TABLE factura (
    numero CHAR(6) PRIMARY KEY,
    fecha DATETIME NOT NULL,
    dni CHAR(8) REFERENCES cliente(dni),
    placa VARCHAR(10) REFERENCES auto(placa),
    CHECK ((placa IS NULL AND dni IS NOT NULL)
        OR (placa IS NOT NULL AND dni IS NULL))
);
```

### Ejemplo 3: Orden de creación y borrado

```sql
-- CREAR: de padre a hijo
-- 1. Tienda (no depende de nadie)
-- 2. Vendedor (depende de Tienda)
-- 3. Cliente (no depende de nadie)
-- 4. Venta (depende de Vendedor y Cliente)
-- 5. Producto (no depende de nadie)
-- 6. Linea_Venta (depende de Venta y Producto)

-- BORRAR: de hijo a padre (orden inverso)
DROP TABLE Linea_Venta;
DROP TABLE Venta;
DROP TABLE Vendedor;
DROP TABLE Producto;
DROP TABLE Cliente;
DROP TABLE Tienda;
```

---

# Aplicación en el proyecto

En el segundo entregable del proyecto, debes escribir los scripts SQL para crear todas las tablas. Sigue estas prácticas:

1. **Crea las tablas en orden de dependencia** (primero las que no tienen FK)
2. **Nombra TODAS las restricciones** (`CONSTRAINT nombre_descriptivo`)
3. **Define ON DELETE / ON UPDATE** en cada FK según la lógica del negocio
4. **Usa CHECK** para reglas de negocio (valores mínimos, listas de valores válidos)
5. **Usa UNIQUE** para claves candidatas que no son PK (correos, RUC)

---

# Casos típicos de examen

1. **Escriba las sentencias CREATE TABLE para un esquema dado, con TODAS las restricciones (PK, FK, CHECK, UNIQUE, NOT NULL).**

2. **¿Cómo se implementa una jerarquía supertipo/subtipo en SQL?**

3. **¿Qué diferencia hay entre CASCADE, SET NULL y RESTRICT en ON DELETE?**

4. **Dado un diagrama E-R, escriba todas las sentencias CREATE TABLE.**

5. **¿Cuál es la diferencia entre una restricción de columna y una restricción de tabla?**

---

# Errores frecuentes

| Error | Por qué es incorrecto | Corrección |
|-------|----------------------|------------|
| Crear FK antes que la tabla referenciada | La tabla padre debe existir ANTES | Crea las tablas en orden de dependencia |
| No nombrar las restricciones | Sin nombre, es difícil identificar errores | Usa `CONSTRAINT nombre_descriptivo` siempre |
| Usar FLOAT para dinero | FLOAT tiene errores de precisión | Usa `DECIMAL(p,s)` para valores monetarios |
| Olvidar NOT NULL en FKs de participación total | Si la participación es total, la FK no puede ser NULL | Agrega NOT NULL a las FK obligatorias |
| No especificar ON DELETE/ON UPDATE | Por defecto es RESTRICT, que puede causar problemas | Define explícitamente el comportamiento |
| Confundir CHECK con UNIQUE | CHECK valida condiciones; UNIQUE impide duplicados | Son restricciones diferentes |
| Crear PK compuesta con sintaxis de columna | `col1 INT PRIMARY KEY, col2 INT PRIMARY KEY` es incorrecto | Usa `PRIMARY KEY (col1, col2)` como restricción de tabla |

---

# Preguntas de recuperación activa

1. **Explica con tus palabras** la diferencia entre ON DELETE CASCADE y ON DELETE SET NULL. ¿Cuándo usarías cada uno?

2. **¿Qué diferencia existe entre** definir una restricción en línea (en la columna) y como restricción de tabla? ¿Cuándo necesitas obligatoriamente la forma de tabla?

3. **¿Cómo resolverías** la implementación SQL de una entidad débil? ¿Qué tipo de PK y FK necesita?

4. **¿Por qué ocurre** que no puedes crear la tabla Matricula antes de crear las tablas Alumno y Curso?

5. **Escribe de memoria** el CREATE TABLE para una tabla EMPLEADO con: dni PK, nombre NOT NULL, jefe FK recursiva, salario CHECK > 0, departamento FK obligatoria.

---

# Autoevaluación

- [ ] ¿Puedo escribir CREATE TABLE con todas las restricciones sin mirar apuntes?
- [ ] ¿Sé implementar supertipos/subtipos en SQL?
- [ ] ¿Puedo explicar las diferencias entre CASCADE, SET NULL y RESTRICT?
- [ ] ¿Sé el orden correcto para crear y eliminar tablas?
- [ ] ¿Qué conceptos sigo confundiendo?
- [ ] ¿Qué debo volver a revisar?

---

# Resumen de una página

**DDL (Data Definition Language)** define la estructura de la BD con tres comandos: **CREATE** (crear), **ALTER** (modificar), **DROP** (eliminar).

Los **tipos de datos** principales en MySQL son: INT, DECIMAL(p,s), CHAR(n), VARCHAR(n), DATE, DATETIME, TIMESTAMP, BOOLEAN. Usa DECIMAL para dinero, CHAR para longitudes fijas, VARCHAR para variables.

Las **restricciones** se implementan de tres formas: en línea, como restricción de tabla, o con ALTER TABLE. Las principales son: **PRIMARY KEY** (identifica unívocamente, nunca NULL), **FOREIGN KEY** (referencia PK de otra tabla), **UNIQUE** (sin duplicados), **CHECK** (condiciones lógicas), **NOT NULL** (obligatorio), **DEFAULT** (valor por defecto).

Para **supertipos/subtipos**, la PK del subtipo es también FK al supertipo: `dni_est CHAR(8) PRIMARY KEY REFERENCES Persona(dni)`.

Las opciones **ON DELETE/ON UPDATE** definen el comportamiento cuando se modifica la fila padre: **CASCADE** (propagar), **SET NULL** (poner NULL), **RESTRICT** (impedir), **SET DEFAULT** (valor por defecto).

**Orden de creación:** de tablas padre a hijas. **Orden de eliminación:** de hijas a padres. Las FKs siempre referencian tablas que ya deben existir. Nombra todas las restricciones con `CONSTRAINT nombre_descriptivo`.
