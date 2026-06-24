# 📘 Guía de Estudio — Parte 3: Semanas 6–7

## Diseño de Base de Datos · UNMSM 2026-I
### Prof. Robert Elías Espinoza Domínguez

---

## 📑 Índice

1. [Semana 6: DDL — Lenguaje de Definición de Datos](#semana-6-ddl--lenguaje-de-definición-de-datos)
2. [Semana 7: DML — Lenguaje de Manipulación de Datos](#semana-7-dml--lenguaje-de-manipulación-de-datos)
3. [Laboratorio Integrador (Lab5)](#laboratorio-integrador-lab5)
4. [Tablas Comparativas](#tablas-comparativas)
5. [Errores Comunes](#errores-comunes-y-conceptos-que-se-confunden)
6. [Posibles Preguntas de Examen](#posibles-preguntas-de-examen)

---

## Semana 6: DDL — Lenguaje de Definición de Datos

### 6.1 SQL: Visión General

> [!IMPORTANT]
> SQL (Structured Query Language) se divide en sub-lenguajes. El examen parcial cubre principalmente **DDL** y **DML**.

```mermaid
graph TD
    SQL["SQL"] --> DDL["DDL: Data Definition Language"]
    SQL --> DML["DML: Data Manipulation Language"]
    SQL --> DCL["DCL: Data Control Language"]
    SQL --> TCL["TCL: Transaction Control Language"]
    DDL --> C1["CREATE"]
    DDL --> C2["ALTER"]
    DDL --> C3["DROP"]
    DML --> D1["SELECT"]
    DML --> D2["INSERT"]
    DML --> D3["UPDATE"]
    DML --> D4["DELETE"]
    DCL --> DC1["GRANT / REVOKE"]
    TCL --> TC1["COMMIT / ROLLBACK"]
    style DDL fill:#4ecdc4,color:#fff
    style DML fill:#ff6b6b,color:#fff
```

### 6.2 CREATE DATABASE y USE

```sql
CREATE DATABASE nombre_base_datos;
USE nombre_base_datos;
```

### 6.3 CREATE TABLE

```sql
CREATE TABLE [schema.]nombre_tabla (
    nombre_campo1 tipo_dato [restricciones],
    nombre_campo2 tipo_dato [restricciones],
    ...
    [restricciones_de_tabla]
);
```

### 6.4 Tipos de Datos Principales en MySQL

| Categoría | Tipo | Descripción |
|-----------|------|-------------|
| **Numéricos** | `INT` | Entero |
| | `DECIMAL(p,s)` | Decimal exacto. p=precisión total, s=decimales |
| | `FLOAT`, `DOUBLE` | Punto flotante |
| **Cadenas** | `CHAR(n)` | Cadena de longitud fija |
| | `VARCHAR(n)` | Cadena de longitud variable (máx n) |
| | `TEXT` | Texto largo |
| **Fecha/Hora** | `DATE` | Fecha (YYYY-MM-DD) |
| | `DATETIME` | Fecha y hora |
| | `TIMESTAMP` | Marca temporal (actualizable automáticamente) |
| **Otros** | `BOOLEAN` | Verdadero/Falso |
| | `BLOB` | Datos binarios |

### 6.5 ALTER TABLE — Modificación de Tablas

> [!TIP]
> Memoriza las 5 operaciones principales de ALTER TABLE.

| Operación | Sintaxis | Ejemplo |
|-----------|----------|---------|
| **Agregar columna** | `ALTER TABLE t ADD COLUMN col tipo;` | `ALTER TABLE empleado ADD COLUMN email VARCHAR(100);` |
| **Modificar tipo** | `ALTER TABLE t MODIFY COLUMN col nuevo_tipo;` | `ALTER TABLE horario MODIFY COLUMN hora TIME;` |
| **Renombrar columna** | `ALTER TABLE t CHANGE COLUMN old new tipo;` | `ALTER TABLE horario CHANGE COLUMN hora_ini hora_inicio VARCHAR(100);` |
| **Eliminar columna** | `ALTER TABLE t DROP COLUMN col;` | `ALTER TABLE empleado_horario DROP COLUMN dia_fin;` |
| **Renombrar tabla** | `ALTER TABLE t RENAME TO nuevo_nombre;` | `ALTER TABLE horario RENAME TO horario_turno;` |

### 6.6 DROP TABLE

```sql
DROP TABLE [schema.]nombre_tabla;
-- Ejemplo:
DROP TABLE entrenamiento;
```

### 6.7 Implementación de Restricciones ⭐⭐

> [!IMPORTANT]
> Esta sección es CRÍTICA para el examen. Debes saber implementar CADA restricción en SQL.

#### PRIMARY KEY

**Forma 1: Con ALTER TABLE**
```sql
CREATE TABLE entrenamiento (
    entrenamiento_id INT NOT NULL,
    entrenamiento_nombre VARCHAR(30) NULL,
    descripcion VARCHAR(100)
);

ALTER TABLE entrenamiento
    ADD CONSTRAINT pk_entrenamiento
    PRIMARY KEY (entrenamiento_id);
```

**Forma 2: En línea (al crear tabla)**
```sql
CREATE TABLE entrenamiento (
    entrenamiento_id INT PRIMARY KEY,
    entrenamiento_nombre VARCHAR(30) NULL,
    descripcion VARCHAR(100)
);
```

**Forma 3: Clave primaria compuesta**
```sql
CREATE TABLE empleado_entrenamiento (
    empleado_id INT NOT NULL,
    entrenamiento_id INT NOT NULL,
    CONSTRAINT pk_empleado_entrenamiento
        PRIMARY KEY (empleado_id, entrenamiento_id)
);
```

#### FOREIGN KEY

**Forma 1: Con ALTER TABLE**
```sql
ALTER TABLE empleado_entrenamiento
    ADD CONSTRAINT fk_entrenamiento_empleado
    FOREIGN KEY (entrenamiento_id)
    REFERENCES entrenamiento (entrenamiento_id);
```

**Forma 2: En línea**
```sql
CREATE TABLE falta (
    falta_id INT PRIMARY KEY,
    empleado_id INT NOT NULL
        REFERENCES empleado_horario (empleado_id),
    dia DATETIME NOT NULL
);
```

**Forma 3: Como restricción de tabla**
```sql
CREATE TABLE falta (
    falta_id INT PRIMARY KEY,
    empleado_id INT NOT NULL,
    dia DATETIME NOT NULL,
    CONSTRAINT fk_falta FOREIGN KEY (empleado_id)
        REFERENCES empleado_horario (empleado_id)
);
```

**FK recursiva (referencia a la misma tabla):**
```sql
CREATE TABLE empleado (
    dni CHAR(8) PRIMARY KEY,
    nombre VARCHAR(30) NOT NULL,
    jefe CHAR(8) REFERENCES empleado (dni),  -- FK sobre sí misma
    salario DECIMAL(10,2) NOT NULL,
    dpto INT NOT NULL REFERENCES departamento(codigo)
);
```

#### UNIQUE

```sql
ALTER TABLE empleado_horario
    ADD CONSTRAINT uq_empleado_dni
    UNIQUE(dni);
```

#### CHECK

```sql
CREATE TABLE bonos (
    empleado_id INT PRIMARY KEY,
    bono INT DEFAULT 0,
    descripcion VARCHAR(100),
    CONSTRAINT limite_bonos
        CHECK (bono BETWEEN 0 AND 10000)
);
```

**CHECK con IN (valores enumerados):**
```sql
CREATE TABLE departamento (
    codigo INT PRIMARY KEY,
    nombre VARCHAR(20) NOT NULL UNIQUE,
    ciudad VARCHAR(20) CHECK (ciudad IN ('Lima', 'Arequipa', 'Trujillo'))
);
```

**CHECK con condición compleja (XOR entre nullable FKs):**
```sql
CREATE TABLE factura (
    numero CHAR(6) PRIMARY KEY,
    fecha DATETIME NOT NULL,
    dni CHAR(8) REFERENCES cliente(dni),
    placa VARCHAR(10) REFERENCES auto(placa),
    CHECK ((placa IS NULL AND dni IS NOT NULL)
        OR (placa IS NOT NULL AND dni IS NULL))
);
```

#### Implementación de Supertipos/Subtipos en SQL ⭐

```sql
-- Supertipo
CREATE TABLE Persona (
    dni CHAR(8) PRIMARY KEY,
    nombre VARCHAR(20) NOT NULL
);

-- Subtipo 1: La PK es TAMBIÉN una FK al supertipo
CREATE TABLE Estudiante (
    dniest CHAR(8) PRIMARY KEY REFERENCES persona,
    promedio DECIMAL(4,2)
);

-- Subtipo 2
CREATE TABLE Profesor (
    dniprof CHAR(8) PRIMARY KEY REFERENCES persona,
    registro VARCHAR(5)
);
```

> [!IMPORTANT]
> **Patrón clave:** En los subtipos, la **clave primaria es también clave foránea** que referencia al supertipo. Esto garantiza que cada subtipo está vinculado a una entidad del supertipo.

### 6.8 Comportamiento ante Borrado/Actualización (ON DELETE / ON UPDATE)

| Opción | Comportamiento |
|--------|---------------|
| `CASCADE` | Si se borra/actualiza la fila padre, se borran/actualizan las filas hijas |
| `SET NULL` | Si se borra/actualiza la fila padre, la FK en las filas hijas se pone NULL |
| `RESTRICT` / `NO ACTION` | Impide borrar/actualizar si hay filas hijas referenciando |
| `SET DEFAULT` | Se establece al valor por defecto |

**Ejemplo del laboratorio:**
```sql
-- ON DELETE SET NULL: Si se borra un profesor, el curso queda sin docente
CONSTRAINT fk_curso_profesor
    FOREIGN KEY (docente)
    REFERENCES Profesor(id_profesor)
    ON DELETE SET NULL
    ON UPDATE CASCADE

-- ON DELETE CASCADE: Si se borra un curso, se borran todas las matrículas
CONSTRAINT fk_matricula_curso
    FOREIGN KEY (curso)
    REFERENCES Curso(id_curso)
    ON DELETE CASCADE
```

---

## Semana 7: DML — Lenguaje de Manipulación de Datos

### 7.1 INSERT

```sql
INSERT INTO tabla (col1, col2, ...)
VALUES (val1, val2, ...);
```

### 7.2 UPDATE

```sql
UPDATE tabla
SET columna1 = valor1, columna2 = valor2
WHERE condición;
```

**Ejemplo:** Incrementar precios en 15%:
```sql
UPDATE Producto
SET precio = precio * 1.15
WHERE id_producto > 0;
```

### 7.3 DELETE

```sql
DELETE FROM tabla
WHERE condición;
```

### 7.4 SELECT — Fundamentos

```sql
SELECT [DISTINCT] columnas
FROM tabla(s)
[WHERE condición]
[GROUP BY columna(s)]
[HAVING condición_grupo]
[ORDER BY columna(s) [ASC|DESC]];
```

### 7.5 Operadores y Funciones

#### Operadores de Comparación

| Operador | Significado |
|----------|-------------|
| `=` | Igual |
| `<>` o `!=` | Diferente |
| `<`, `>`, `<=`, `>=` | Menor, mayor, etc. |
| `BETWEEN ... AND ...` | Rango inclusivo |
| `IN (...)` | Pertenencia a una lista |
| `LIKE` | Coincidencia de patrones (`%` = cualquier cadena, `_` = un carácter) |
| `IS NULL` / `IS NOT NULL` | Comprobación de nulos |

### 7.6 Funciones de Grupo (Agregación) ⭐

| Función | Descripción | Ejemplo |
|---------|-------------|---------|
| `COUNT(*)` | Cuenta todas las filas | `SELECT COUNT(*) FROM employees;` |
| `COUNT(col)` | Cuenta valores no nulos de la columna | `SELECT COUNT(commission_pct) FROM employees;` |
| `COUNT(DISTINCT col)` | Cuenta valores distintos no nulos | `SELECT COUNT(DISTINCT department_id) FROM employees;` |
| `SUM(col)` | Suma | `SELECT SUM(salary) FROM employees;` |
| `AVG(col)` | Promedio | `SELECT AVG(salary) FROM employees;` |
| `MIN(col)` | Mínimo | `SELECT MIN(salary) FROM employees;` |
| `MAX(col)` | Máximo | `SELECT MAX(salary) FROM employees;` |

> [!WARNING]
> Las funciones de grupo **ignoran los valores nulos** en la columna.

### 7.7 GROUP BY

Divide las filas en grupos para aplicar funciones de agregación.

```sql
SELECT department_id, job_id, SUM(salary)
FROM employees
GROUP BY department_id, job_id;
```

**Regla:** Toda columna en el `SELECT` que NO sea función de agregación, **DEBE** estar en el `GROUP BY`.

### 7.8 HAVING — Filtrar Grupos

> [!IMPORTANT]
> `WHERE` filtra **filas** ANTES de agrupar. `HAVING` filtra **grupos** DESPUÉS de agrupar.

```sql
SELECT department_id, MAX(salary)
FROM employees
GROUP BY department_id
HAVING MAX(salary) > 10000;
```

**Orden de ejecución:**
1. `FROM` → tablas
2. `WHERE` → filtrar filas
3. `GROUP BY` → agrupar
4. Funciones de agregación → calcular
5. `HAVING` → filtrar grupos
6. `SELECT` → proyectar
7. `ORDER BY` → ordenar

### 7.9 Funciones de Grupo Anidadas

```sql
-- Máximo salario promedio por departamento
SELECT MAX(AVG(salary))
FROM employees
GROUP BY department_id;
```

### 7.10 JOINs (Combinaciones) ⭐⭐

> [!IMPORTANT]
> Los JOINs son ESENCIALES. Memoriza los 4 tipos principales.

```mermaid
graph LR
    subgraph INNER JOIN
        A1["Solo filas con coincidencia en AMBAS tablas"]
    end
    subgraph LEFT JOIN
        A2["Todas las filas de la tabla IZQUIERDA + coincidencias de la derecha"]
    end
    subgraph RIGHT JOIN
        A3["Todas las filas de la tabla DERECHA + coincidencias de la izquierda"]
    end
    subgraph FULL JOIN
        A4["Todas las filas de AMBAS tablas"]
    end
```

| Tipo | Resultado | Filas sin coincidencia |
|------|-----------|----------------------|
| **INNER JOIN** | Solo filas con match en ambas tablas | Se excluyen |
| **LEFT JOIN** | Todas las filas de la tabla izquierda | La derecha muestra NULL |
| **RIGHT JOIN** | Todas las filas de la tabla derecha | La izquierda muestra NULL |
| **FULL JOIN** | Todas las filas de ambas tablas | Ambas muestran NULL donde no hay match |

**Sintaxis:**
```sql
-- INNER JOIN
SELECT s.nombre, s.apellidos, l.titulo
FROM socios s
JOIN prestamos p ON s.nif = p.nif
JOIN libros l ON p.codigo = l.codigo
ORDER BY s.apellidos;

-- JOIN con WHERE
SELECT l.titulo, l.disponible
FROM libros l JOIN prestamos p
ON l.codigo = p.codigo
WHERE l.disponible = 'N';
```

**Ejemplo del Lab5 — Reporte con múltiples JOINs:**
```sql
-- Reporte: Alumno, Curso y Profesor
SELECT
    a.nombre AS Alumno,
    c.nombre_curso AS Curso,
    CONCAT(p.nombre, ' ', p.apellido) AS Profesor
FROM Alumno a
JOIN Matricula m ON a.id_alumno = m.estudiante
JOIN Curso c ON m.curso = c.id_curso
LEFT JOIN Profesor p ON c.docente = p.id_profesor;
```

### 7.11 Subconsultas ⭐

**Definición:** Instrucción SELECT anidada dentro de otra instrucción.

**Reglas:**
1. Encerrar entre paréntesis
2. Colocar al lado derecho de la condición de comparación

#### Tipos de Subconsultas

| Tipo | Ubicación | Descripción |
|------|-----------|-------------|
| **Tabla derivada** | `FROM` | Funciona como una tabla virtual |
| **Expresión** | `SELECT` | Se evalúa como un valor |
| **Condición** | `WHERE` | Filtra basándose en resultado de otra consulta |

```sql
-- Subconsulta como condición: empleados que ganan más que Abel
SELECT last_name
FROM employees
WHERE salary > (SELECT salary FROM employees WHERE last_name = 'Abel');

-- Subconsulta como tabla derivada
SELECT T.order_id, T.customer_id
FROM (SELECT order_id, customer_id FROM orders) T;

-- Subconsulta como expresión
SELECT DISTINCT oi.product_id, oi.quantity,
    (SELECT product_name
     FROM product_information
     WHERE product_information.product_id = oi.product_id) AS prod
FROM order_items oi
WHERE oi.quantity > 150;
```

#### Operadores ANY y ALL

| Operador | Significado |
|----------|-------------|
| `< ANY(subconsulta)` | Menor que **alguno** de los valores retornados (equivale a < MAX) |
| `> ANY(subconsulta)` | Mayor que **alguno** de los valores (equivale a > MIN) |
| `< ALL(subconsulta)` | Menor que **todos** los valores (equivale a < MIN) |
| `> ALL(subconsulta)` | Mayor que **todos** los valores (equivale a > MAX) |

```sql
-- Empleados con salario menor que ALGÚN programador IT
SELECT employee_id, last_name, salary
FROM employees
WHERE salary < ANY (SELECT salary FROM employees WHERE job_id = 'IT_PROG')
AND job_id <> 'IT_PROG';

-- Empleados con salario menor que TODOS los programadores IT
SELECT employee_id, last_name, salary
FROM employees
WHERE salary < ALL (SELECT salary FROM employees WHERE job_id = 'IT_PROG')
AND job_id <> 'IT_PROG';
```

---

## Laboratorio Integrador (Lab5)

### Ejemplo 1: Sistema Universidad

```mermaid
erDiagram
    PROFESOR ||--o{ CURSO : "docente"
    CURSO ||--o{ MATRICULA : "curso"
    ALUMNO ||--o{ MATRICULA : "estudiante"
    
    PROFESOR {
        int id_profesor PK
        varchar nombre
        varchar apellido
        varchar especialidad
    }
    ALUMNO {
        int id_alumno PK
        varchar nombre
        varchar apellido
        varchar correo_electronico UK
        int creditos_disponibles "CHECK >= 0"
    }
    CURSO {
        int id_curso PK
        varchar nombre_curso
        int creditos "CHECK > 0"
        int docente FK
    }
    MATRICULA {
        int id_matricula PK
        int estudiante FK
        int curso FK
        timestamp fecha_matricula
    }
```

**Restricciones implementadas:**
- `CHECK (creditos_disponibles >= 0)` → Integridad de dominio/usuario
- `UNIQUE (correo_electronico)` → No duplicados en email
- `ON DELETE SET NULL` en curso→profesor → Si se borra profesor, el curso queda sin docente
- `ON DELETE CASCADE` en matrícula→curso → Si se borra curso, se borran las matrículas

### Ejemplo 2: Sistema Ventas

```mermaid
erDiagram
    TIENDA ||--o{ VENDEDOR : "trabaja en"
    VENDEDOR ||--o{ VENTA : "realiza"
    CLIENTE ||--o{ VENTA : "compra"
    VENTA ||--o{ LINEA_VENTA : "contiene"
    PRODUCTO ||--o{ LINEA_VENTA : "aparece en"
```

**Consultas avanzadas del lab:**
```sql
-- Conteo con LEFT JOIN + GROUP BY + HAVING
SELECT c.nombre_curso, COUNT(m.estudiante) AS total_inscritos
FROM Curso c
LEFT JOIN Matricula m ON c.id_curso = m.curso
GROUP BY c.id_curso, c.nombre_curso
HAVING total_inscritos > 0;

-- Carga académica con JOIN + GROUP BY + SUM
SELECT p.nombre, p.apellido,
    COUNT(c.id_curso) AS cantidad_cursos,
    SUM(c.creditos) AS total_creditos
FROM Profesor p
JOIN Curso c ON p.id_profesor = c.docente
GROUP BY p.id_profesor, p.nombre, p.apellido;
```

---

## Tablas Comparativas

### DDL vs. DML

| Aspecto | DDL | DML |
|---------|-----|-----|
| **Propósito** | Definir/modificar estructura de la BD | Manipular datos dentro de la BD |
| **Comandos** | CREATE, ALTER, DROP | SELECT, INSERT, UPDATE, DELETE |
| **¿Qué afecta?** | Esquema (tablas, columnas, restricciones) | Datos (filas, valores) |
| **Reversibilidad** | Difícil (puede requerir recrear) | Fácil (con ROLLBACK en transacciones) |

### WHERE vs. HAVING

| Aspecto | WHERE | HAVING |
|---------|-------|--------|
| **Se aplica a** | Filas individuales | Grupos (después de GROUP BY) |
| **Momento** | ANTES de agrupar | DESPUÉS de agrupar |
| **¿Puede usar funciones de grupo?** | ❌ NO | ✅ SÍ |
| **Ejemplo** | `WHERE salary > 5000` | `HAVING AVG(salary) > 5000` |

### Tipos de JOIN

| JOIN | Tabla Izquierda | Tabla Derecha | Sin coincidencia |
|------|----------------|---------------|-----------------|
| **INNER** | Solo coincidentes | Solo coincidentes | Se pierden |
| **LEFT** | TODAS | Solo coincidentes | Derecha = NULL |
| **RIGHT** | Solo coincidentes | TODAS | Izquierda = NULL |
| **FULL** | TODAS | TODAS | Ambas = NULL |

### Opciones ON DELETE / ON UPDATE

| Opción | ¿Qué pasa con las filas hijas? | Caso de uso |
|--------|-------------------------------|-------------|
| **CASCADE** | Se borran/actualizan junto con el padre | Relaciones de composición (ej: matrícula depende de curso) |
| **SET NULL** | La FK se pone NULL | Relaciones opcionales (ej: curso puede quedar sin profesor) |
| **RESTRICT** | Se impide la operación | Proteger datos críticos |
| **SET DEFAULT** | La FK toma valor por defecto | Valores de respaldo |

---

## Errores Comunes y Conceptos que se Confunden

### ❌ Error 1: Usar WHERE con funciones de grupo
```sql
-- ❌ INCORRECTO
SELECT department_id, AVG(salary)
FROM employees
WHERE AVG(salary) > 5000
GROUP BY department_id;

-- ✅ CORRECTO
SELECT department_id, AVG(salary)
FROM employees
GROUP BY department_id
HAVING AVG(salary) > 5000;
```

### ❌ Error 2: Olvidar columnas en GROUP BY
```sql
-- ❌ INCORRECTO: 'nombre' no está en GROUP BY ni es función de grupo
SELECT department_id, nombre, SUM(salary)
FROM employees
GROUP BY department_id;

-- ✅ CORRECTO
SELECT department_id, SUM(salary)
FROM employees
GROUP BY department_id;
```

### ❌ Error 3: Confundir INNER JOIN con LEFT JOIN
- **INNER JOIN** solo muestra filas que tienen match en ambas tablas
- **LEFT JOIN** muestra TODAS las filas de la tabla izquierda (aunque no tengan match)

### ❌ Error 4: No especificar ON DELETE/ON UPDATE
- Si no se especifica, por defecto es **RESTRICT** (impide borrar si hay referencias)

### ❌ Error 5: Orden incorrecto de cláusulas SQL
El orden correcto es: `SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY`

### ❌ Error 6: Olvidar que COUNT(*) vs COUNT(col) son diferentes
- `COUNT(*)` cuenta TODAS las filas (incluyendo NULLs)
- `COUNT(columna)` cuenta solo valores NO NULL

### ❌ Error 7: Crear FK antes que la tabla referenciada
- La tabla referenciada (padre) debe existir ANTES de crear la FK en la tabla hija

---

## Preguntas de recuperación

1. **¿Qué problema resuelve** nombrar explícitamente las restricciones con `CONSTRAINT nombre_descriptivo` en lugar de dejarlas anónimas? ¿Qué ocurre en la práctica cuando no lo haces?

2. **¿Cuál es la diferencia entre** WHERE y HAVING en términos del orden de ejecución de una consulta SQL? ¿Por qué no es posible escribir `WHERE COUNT(*) > 5`?

3. **¿Qué ocurriría si** definieras `ON DELETE CASCADE` en todas las claves foráneas de tu base de datos sin pensar en las consecuencias? Describe un escenario concreto donde eso causaría pérdida de información crítica.

4. **¿Cuándo se utiliza** LEFT JOIN en lugar de INNER JOIN? Inventa un escenario del Lab5 donde usar INNER JOIN te haría perder información relevante del reporte.

5. **¿Cómo explicarías a un compañero** el orden correcto de creación de tablas cuando hay dependencias de claves foráneas? ¿Y el orden inverso para eliminarlas? ¿Qué principio subyace?

6. **¿Qué relación tiene** la implementación de supertipos/subtipos en SQL (donde la PK es también FK) con las restricciones de integridad referencial y de entidad del modelo relacional?

7. **¿Qué diferencia existe entre** una subconsulta usada en el WHERE, en el FROM y en el SELECT? ¿En qué situaciones elegirías cada ubicación?

8. **¿Qué ocurriría si** ejecutaras un `UPDATE Producto SET precio = precio * 1.15` sin la cláusula WHERE? ¿Y un `DELETE FROM Matricula` sin WHERE? ¿Por qué SQL permite estas operaciones sin advertencia?

---

## Posibles Preguntas de Examen

### Preguntas Teóricas

1. **Explique la diferencia entre DDL y DML. Dé 3 ejemplos de comandos de cada uno.**

2. **¿Cuál es la diferencia entre WHERE y HAVING? ¿Cuándo se usa cada uno?**

3. **Explique los 4 tipos de JOIN (INNER, LEFT, RIGHT, FULL). Dé un ejemplo de cuándo usaría cada uno.**

4. **¿Qué opciones existen para ON DELETE en una FOREIGN KEY? Explique cada una.**

5. **¿Cómo se implementa una jerarquía de generalización/especialización en SQL? Dé un ejemplo.**

### Preguntas Prácticas

6. **Escriba las sentencias SQL para crear las siguientes tablas con todas sus restricciones:**
   - DEPARTAMENTO (código PK, nombre UNIQUE NOT NULL, ciudad CHECK solo 'Lima'/'Arequipa'/'Trujillo')
   - EMPLEADO (dni PK, nombre NOT NULL, jefe FK auto-referencial, salario CHECK > 0, dpto FK)

7. **Dada una tabla EMPLEADO(codEm, nombre, salario, nDep) y DEPARTAMENTO(numDep, nombre), escriba:**
   - a) Consulta que muestre el salario promedio por departamento
   - b) Consulta que muestre solo departamentos con salario promedio > 3000
   - c) Consulta que muestre el nombre del departamento con cada empleado (use JOIN)

8. **Escriba una subconsulta que muestre los empleados que ganan más que el promedio de su departamento.**

9. **Dado el diagrama E-R siguiente, escriba todas las sentencias CREATE TABLE con restricciones:**

   ```
   CLIENTE(#dni, *nombre, *salario) ──── FACTURA(#número, *fecha)
   AUTO(#placa, *marca) ──── FACTURA
   ```
   (Una factura puede ser de un cliente XOR un auto, nunca ambos)

10. **Explique qué hace cada una de estas consultas y qué resultado producirían:**
    ```sql
    -- a)
    SELECT c.nombre_curso, COUNT(m.estudiante) AS total
    FROM Curso c LEFT JOIN Matricula m ON c.id_curso = m.curso
    GROUP BY c.id_curso HAVING total > 0;
    
    -- b)
    SELECT MAX(AVG(salary)) FROM employees GROUP BY department_id;
    ```

---

> [!NOTE]
> **Siguiente →** [Resumen Ejecutivo y Material de Repaso Rápido](resumen_ejecutivo.md)
