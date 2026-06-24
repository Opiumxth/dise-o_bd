# Semana 05 — Modelo Relacional

## Diseño de Bases de Datos · UNMSM 2026-I

---

# Objetivos

- Dominar la terminología formal del modelo relacional (relación, tupla, atributo, dominio, grado, cardinalidad).
- Comprender la jerarquía completa de claves: superclave → clave candidata → clave primaria → clave foránea.
- Escribir esquemas relacionales con notación formal.
- Explicar las 4 restricciones del modelo relacional.
- Identificar violaciones de restricciones en operaciones de datos.

---

# Conceptos clave

| Término formal | Equivalente informal | Definición |
|----------------|---------------------|------------|
| **Relación** | Tabla | Conjunto de tuplas con el mismo esquema |
| **Tupla** | Fila / Registro | Una instancia específica de datos |
| **Atributo** | Columna / Campo | Propiedad que describe cada tupla |
| **Dominio** | Tipo de dato | Conjunto de valores válidos para un atributo |
| **Grado** | Número de columnas | Cantidad de atributos de una relación |
| **Cardinalidad** | Número de filas | Cantidad de tuplas en una relación |

---

# Explicación detallada

## 1. Fundamentos del modelo relacional

El modelo relacional fue propuesto por **Edgar Codd en 1970** y es la base de todos los DBMS relacionales actuales (MySQL, PostgreSQL, Oracle, SQL Server).

A diferencia del modelo E-R (que es un modelo **conceptual** para diseñar), el modelo relacional es un modelo **lógico** que define cómo se estructuran los datos en tablas con reglas matemáticas precisas.

### Notación formal de una relación

```
R (A1, A2, A3, …, An)
```

Donde:
- `R` = nombre de la relación
- `A1, A2, …, An` = lista de atributos
- `dom(Ai)` = dominio del atributo Ai
- **Grado** = número de atributos (`n`)
- **Cardinalidad** = número de tuplas

**Ejemplo:**
```
CLIENTE (id, nombre, ruc, teléfono, dirección)

dom(id) = Conjunto de números enteros de 5 dígitos
dom(nombre) = Conjunto de cadenas de hasta 50 caracteres
dom(ruc) = Conjunto de números de 11 dígitos
```

- Grado = 5 (tiene 5 atributos)
- Cardinalidad = depende de cuántos clientes haya en un momento dado

## 2. Jerarquía de claves ⭐⭐

Esta es una de las secciones más importantes de todo el curso. Memoriza este diagrama:

```mermaid
graph TD
    SK["🔑 SUPERCLAVE<br/>Conjunto de atributos que identifica<br/>unívocamente cada tupla"]
    CK["🔑 CLAVE CANDIDATA<br/>Superclave MÍNIMA<br/>(sin atributos redundantes)"]
    PK["🔑 CLAVE PRIMARIA<br/>Clave candidata ELEGIDA<br/>como medio principal de identificación"]
    FK["🔗 CLAVE FORÁNEA<br/>Atributo que referencia la PK<br/>de otra tabla"]
    SK --> CK
    CK --> PK
    FK -.-> PK
    style PK fill:#4ecdc4,color:#fff
    style FK fill:#ff6b6b,color:#fff
```

### Ejemplo detallado con ESTUDIANTE (código, dni, nombre, ciclo)

| Tipo de clave | Definición | Ejemplos |
|---------------|------------|----------|
| **Superclave** | Cualquier conjunto que identifica unívocamente | {código}, {dni}, {código, nombre}, {código, dni, nombre, ciclo} |
| **Clave candidata** | Superclave **mínima** (no se puede quitar nada) | {código}, {dni} |
| **Clave primaria** | Candidata **elegida** por el diseñador | {código} |
| **Clave foránea** | Referencia a la PK de otra tabla | cod_escuela (→ ESCUELA.codigo) |

> **¡Cuidado!** `{código, nombre}` es superclave pero **NO** es clave candidata, porque `{código}` por sí solo ya identifica unívocamente → no es mínima.

### Propiedades de la clave primaria

1. **Unicidad** — Identifica cada fila de manera única
2. **Minimalidad** — Si es compuesta, ningún subconjunto debe ser clave
3. **No nulidad** — NUNCA puede ser NULL (restricción de integridad de entidad)
4. **Estabilidad** — Sus valores no deberían modificarse nunca

> **Consejo de diseño:** El número de celular puede ser único, pero **no debe ser PK** porque puede cambiar. Usa identificadores artificiales (AUTO_INCREMENT) cuando no exista un identificador natural estable.

### Claves foráneas

Una **clave foránea (FK)** es un atributo (o conjunto de atributos) en una tabla que **referencia la clave primaria** de otra tabla:

```
EMPLEADO (codEm, nombre, salario, nDep)
                                    ↓ FK
DEPARTAMENTO (numDep, nombre, codDir)
               ↑ PK referenciada
```

La FK establece un **vínculo** entre dos tablas. Puede ser NULL si la participación es parcial.

## 3. Esquema de una BD relacional

Un esquema de BD relacional es un conjunto de esquemas de relación más un conjunto de restricciones:

```
PROFESOR (id, nombre, fechaIngreso)
CURSO (id, nombre, creditos)
FACULTAD (id, nombre, decano)
```

## 4. Restricciones del modelo relacional ⭐⭐

Hay 4 restricciones fundamentales (más las dependencias funcionales que se ven en normalización):

```mermaid
graph TD
    R["Restricciones del<br/>Modelo Relacional"] --> RD["1️⃣ Restricciones<br/>de DOMINIO"]
    R --> RC["2️⃣ Restricciones<br/>de CLAVE"]
    R --> RIE["3️⃣ Integridad<br/>de ENTIDAD"]
    R --> RIR["4️⃣ Integridad<br/>REFERENCIAL"]
    style RIE fill:#ff6b6b,color:#fff
    style RIR fill:#ff6b6b,color:#fff
```

### 1. Restricciones de dominio
- Los valores deben ser **atómicos** (indivisibles)
- Se especifican mediante: tipos de datos (INT, CHAR, DATE), rangos, datos enumerados
- Ejemplo: `salario DECIMAL(10,2)` → solo acepta números decimales

### 2. Restricciones de clave
- Todas las tuplas deben ser **distintas**
- Se definen mediante superclaves, claves candidatas y claves primarias
- Ejemplo: No pueden existir dos empleados con el mismo `codEm`

### 3. Integridad de entidad ⭐
> **Una clave primaria NUNCA puede tener valor NULL**

Esto garantiza que cada tupla sea identificable. Si la PK es compuesta, **ninguno** de sus atributos puede ser NULL.

### 4. Integridad referencial ⭐
> **Toda clave foránea debe referirse a una tupla EXISTENTE en la tabla referenciada, o ser NULL**

Esto garantiza que las referencias entre tablas sean válidas. No puedes tener un empleado asignado a un departamento que no existe.

## 5. Violaciones de restricciones

| Operación | Restricción violada | Razón |
|-----------|---------------------|-------|
| `INSERT (100, 'Soler', ...)` cuando codEm=100 ya existe | **Clave** | Duplicado de PK |
| `INSERT (NULL, 'Soler', ...)` con NULL en la PK | **Integridad de entidad** | PK no puede ser NULL |
| `INSERT (..., nDep=9)` cuando departamento 9 no existe | **Integridad referencial** | FK sin correspondencia |
| `INSERT (..., salario='abc')` en un campo DECIMAL | **Dominio** | Valor fuera del dominio |

## 6. Diagrama de esquema relacional

Es la representación gráfica de las tablas con sus claves y las flechas de FK:

```mermaid
erDiagram
    SUCURSAL ||--o{ CUENTA : "tiene"
    SUCURSAL ||--o{ PRESTAMO : "otorga"
    CLIENTE ||--o{ PRESTATARIO : ""
    PRESTAMO ||--o{ PRESTATARIO : ""
    CLIENTE ||--o{ IMPOSITOR : ""
    CUENTA ||--o{ IMPOSITOR : ""
    
    SUCURSAL {
        string nombre_sucursal PK
        string ciudad_sucursal
        float activos
    }
    CUENTA {
        string numero_cuenta PK
        string nombre_sucursal FK
        float saldo
    }
    CLIENTE {
        string nombre_cliente PK
        string calle_cliente
        string ciudad_cliente
    }
    PRESTAMO {
        string numero_prestamo PK
        string nombre_sucursal FK
        float importe
    }
```

---

# Ejemplos

### Ejemplo 1: Identificar claves en una tabla real (Lab5)

```sql
-- Del Lab5 SistemaUniversidad:
CREATE TABLE Alumno (
    id_alumno INT AUTO_INCREMENT,       -- PK (elegida)
    nombre VARCHAR(50) NOT NULL,
    apellido VARCHAR(50) NOT NULL,
    correo_electronico VARCHAR(100) NOT NULL UNIQUE, -- Clave candidata
    creditos_disponibles INT DEFAULT 0,
    PRIMARY KEY (id_alumno)
);
```

**Análisis de claves:**
- **Superclaves:** {id_alumno}, {correo_electronico}, {id_alumno, nombre}, {id_alumno, correo_electronico, nombre, ...}
- **Claves candidatas:** {id_alumno}, {correo_electronico} (ambas son mínimas)
- **Clave primaria:** {id_alumno} (la que se eligió)
- **UNIQUE:** correo_electronico → impone la restricción de clave sobre la otra candidata

### Ejemplo 2: Violaciones de restricciones con datos reales

```sql
-- Dado que ya existen estos datos (Lab5):
-- Profesor: (1, 'Alan', 'Turing', 'Computación')
-- Alumno: (1, 'Ada', 'Lovelace', 'ada.l@unmsm.edu.pe', 8)

-- ❌ Violación de CLAVE: PK duplicada
INSERT INTO Profesor (id_profesor, nombre, apellido) VALUES (1, 'Otro', 'Profesor');

-- ❌ Violación de INTEGRIDAD DE ENTIDAD: PK nula
INSERT INTO Profesor (id_profesor, nombre, apellido) VALUES (NULL, 'Sin', 'ID');

-- ❌ Violación de INTEGRIDAD REFERENCIAL: FK inválida
INSERT INTO Matricula (estudiante, curso) VALUES (1, 999);  -- curso 999 no existe

-- ❌ Violación de DOMINIO: CHECK constraint
INSERT INTO Alumno (nombre, apellido, correo_electronico, creditos_disponibles)
VALUES ('Test', 'Test', 'test@unmsm.edu.pe', -5);  -- creditos negativos

-- ✅ Operación válida
INSERT INTO Matricula (estudiante, curso) VALUES (1, 2);  -- ambos existen
```

### Ejemplo 3: Esquema relacional del Lab5 SistemaVentas

```
TIENDA (id_tienda PK, nombre, ubicacion)
CLIENTE (id_cliente PK, nombre, email UK, telefono)
PRODUCTO (id_producto PK, descripcion, precio)
VENDEDOR (id_vendedor PK, nombre, puesto, id_tienda FK→TIENDA)
VENTA (id_venta PK, fecha, monto_total, id_vendedor FK→VENDEDOR, id_cliente FK→CLIENTE)
LINEA_VENTA (id_linea PK, cantidad, precio_unitario, id_venta FK→VENTA, id_producto FK→PRODUCTO)
```

---

# Aplicación en el proyecto

Al pasar del diagrama E-R al esquema relacional del proyecto:

1. Cada **entidad** se convierte en una **relación (tabla)**
2. Cada **atributo** de la entidad se convierte en un **atributo** de la relación
3. El **atributo clave** se convierte en la **clave primaria**
4. Las **relaciones** del E-R se implementan mediante **claves foráneas**

Verifica que tu esquema cumple las 4 restricciones del modelo relacional antes de implementar en SQL.

---

# Casos típicos de examen

1. **Defina los siguientes términos: relación, tupla, atributo, dominio, grado y cardinalidad.**

2. **Explique la jerarquía de claves: superclave → clave candidata → clave primaria.**

3. **Dada una tabla con atributos, identifique TODAS las superclaves, claves candidatas, y elija una PK.**

4. **Mencione y explique las 4 restricciones del modelo relacional. Dé un ejemplo de violación de cada una.**

5. **¿Cuál es la diferencia entre integridad de entidad e integridad referencial?**

6. **¿Cuáles de las siguientes operaciones violan alguna restricción? Explique cuál y por qué.**

---

# Errores frecuentes

| Error | Por qué es incorrecto | Corrección |
|-------|----------------------|------------|
| Confundir superclave con clave candidata | {código, nombre} puede ser superclave pero no candidata si {código} ya es suficiente | La candidata es la superclave **mínima** |
| Pensar que la FK nunca puede ser NULL | La FK **puede ser NULL** si la participación es parcial | Solo la **PK** nunca puede ser NULL |
| Creer que integridad referencial = "la FK debe existir en la tabla" | Es al revés: el **valor** de la FK debe existir como PK en la tabla **referenciada** | FK → PK de otra tabla |
| Confundir grado con cardinalidad | Grado = columnas; Cardinalidad = filas | El grado es fijo (esquema); la cardinalidad varía (instancia) |
| No identificar todas las claves candidatas | Si hay varias, debes listarlas todas | Luego eliges UNA como primaria; las demás pueden ser UNIQUE |

---

# Preguntas de recuperación activa

1. **Explica con tus palabras** por qué la clave primaria no puede ser NULL pero la clave foránea sí puede serlo.

2. **¿Qué diferencia existe entre** el grado y la cardinalidad de una relación? ¿Cuál cambia más frecuentemente?

3. **¿Cómo resolverías** la situación donde un atributo (como el correo electrónico) es clave candidata pero no fue elegido como PK? ¿Qué restricción le pondrías en SQL?

4. **¿Por qué ocurre** que `{código, nombre}` puede ser superclave pero no clave candidata?

5. **Dado** el esquema EMPLEADO(codEm, nombre, salario, nDep) y DEPARTAMENTO(numDep, nombre):
   - Identifica todas las PKs y FKs
   - ¿Qué restricción se viola si insertas un empleado con nDep=99 y ese departamento no existe?
   - ¿Y si insertas con codEm=NULL?

---

# Autoevaluación

- [ ] ¿Puedo explicar la diferencia entre superclave, clave candidata y clave primaria?
- [ ] ¿Puedo enumerar y explicar las 4 restricciones del modelo relacional?
- [ ] ¿Sé identificar violaciones de restricciones en operaciones INSERT/UPDATE/DELETE?
- [ ] ¿Puedo escribir un esquema relacional con notación formal?
- [ ] ¿Qué conceptos sigo confundiendo?
- [ ] ¿Qué debo volver a revisar?

---

# Resumen de una página

El **modelo relacional** (Edgar Codd, 1970) organiza los datos en **relaciones (tablas)** compuestas por **tuplas (filas)** y **atributos (columnas)**. Cada atributo tiene un **dominio** (tipo de dato). El **grado** es el número de columnas; la **cardinalidad** es el número de filas.

La jerarquía de claves es: **superclave** (cualquier conjunto que identifica unívocamente) → **clave candidata** (superclave mínima) → **clave primaria** (candidata elegida). La **clave foránea** referencia la PK de otra tabla.

Las 4 restricciones fundamentales son: (1) **Dominio** — valores atómicos dentro del tipo definido; (2) **Clave** — no pueden existir tuplas idénticas; (3) **Integridad de entidad** — PK nunca NULL; (4) **Integridad referencial** — FK debe referenciar PK existente o ser NULL.

Las violaciones más comunes son: insertar PK duplicada (clave), insertar PK nula (integridad de entidad), e insertar FK que no existe en la tabla referenciada (integridad referencial).

Para elegir una buena PK: debe ser única, mínima, no nula y **estable** (sus valores no deberían cambiar). Preferir identificadores artificiales (AUTO_INCREMENT) cuando no hay un identificador natural estable.
