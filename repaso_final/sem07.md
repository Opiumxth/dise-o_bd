# Semana 07 — SQL: DML (Lenguaje de Manipulación de Datos)

## Diseño de Bases de Datos · UNMSM 2026-I

---

# Objetivos

- Dominar los 4 comandos DML: INSERT, UPDATE, DELETE, SELECT.
- Utilizar correctamente operadores de comparación, LIKE, BETWEEN, IN, IS NULL.
- Aplicar funciones de agregación: COUNT, SUM, AVG, MIN, MAX.
- Dominar GROUP BY y HAVING (y su diferencia con WHERE).
- Escribir consultas con todos los tipos de JOIN.
- Utilizar subconsultas en WHERE, FROM y SELECT.
- Aplicar operadores ANY y ALL.

---

# Conceptos clave

| Concepto | Descripción |
|----------|-------------|
| **DML** | Data Manipulation Language — manipula los datos dentro de la BD |
| **INSERT** | Inserta nuevas filas |
| **UPDATE** | Modifica datos existentes |
| **DELETE** | Elimina filas |
| **SELECT** | Consulta datos |
| **JOIN** | Combina datos de dos o más tablas |
| **Subconsulta** | SELECT anidado dentro de otra instrucción |

---

# Explicación detallada

## 1. INSERT

```sql
INSERT INTO tabla (col1, col2, ...)
VALUES (val1, val2, ...);
```

**Del Lab5:**
```sql
INSERT INTO Profesor (nombre, apellido, especialidad)
VALUES ('Alan', 'Turing', 'Computación');

INSERT INTO Alumno (nombre, apellido, correo_electronico, creditos_disponibles)
VALUES ('Ada', 'Lovelace', 'ada.l@unmsm.edu.pe', 8);
```

## 2. UPDATE

```sql
UPDATE tabla
SET columna1 = valor1, columna2 = valor2
WHERE condición;
```

**Del Lab5 SistemaVentas:**
```sql
-- Incrementar todos los precios en 15%
UPDATE Producto
SET precio = precio * 1.15
WHERE id_producto > 0;

-- Cambiar descripción de un producto específico
UPDATE Producto
SET descripcion = 'Pizza Familiar Americana Especial'
WHERE id_producto = 1;

-- Reasignar vendedor a otra tienda
UPDATE Vendedor
SET id_tienda = 5
WHERE id_vendedor = 1;
```

> **¡CUIDADO!** Sin WHERE, el UPDATE modifica **TODAS** las filas de la tabla.

## 3. DELETE

```sql
DELETE FROM tabla
WHERE condición;
```

> **¡CUIDADO!** Sin WHERE, el DELETE elimina **TODAS** las filas.

**Del Lab5:**
```sql
-- Borrar un profesor (ON DELETE SET NULL → los cursos quedan sin docente)
DELETE FROM Profesor WHERE id_profesor = 1;

-- Borrar un curso (ON DELETE CASCADE → las matrículas se borran también)
DELETE FROM Curso WHERE id_curso = 1;
```

## 4. SELECT — Fundamentos

```sql
SELECT [DISTINCT] columnas
FROM tabla(s)
[WHERE condición]
[GROUP BY columna(s)]
[HAVING condición_grupo]
[ORDER BY columna(s) [ASC|DESC]];
```

### Orden de ejecución (muy importante) ⭐

```
1. FROM      → Identifica las tablas
2. WHERE     → Filtra FILAS individuales
3. GROUP BY  → Agrupa filas
4. Funciones → Calcula agregaciones (COUNT, SUM, AVG, etc.)
5. HAVING    → Filtra GRUPOS
6. SELECT    → Proyecta columnas
7. ORDER BY  → Ordena el resultado
```

## 5. Operadores de comparación

| Operador | Significado | Ejemplo |
|----------|-------------|---------|
| `=` | Igual | `WHERE id = 1` |
| `<>` o `!=` | Diferente | `WHERE nombre <> 'Admin'` |
| `<`, `>`, `<=`, `>=` | Comparación | `WHERE salario > 3000` |
| `BETWEEN ... AND ...` | Rango inclusivo | `WHERE precio BETWEEN 5 AND 20` |
| `IN (...)` | Pertenencia a lista | `WHERE ciudad IN ('Lima', 'Arequipa')` |
| `LIKE` | Patrón de texto | `WHERE nombre LIKE 'A%'` |
| `IS NULL` / `IS NOT NULL` | Comprobación de nulos | `WHERE telefono IS NULL` |

**Comodines de LIKE:**
- `%` = cualquier cadena (0 o más caracteres)
- `_` = exactamente un carácter

```sql
-- Del Lab5: Clientes sin teléfono
SELECT nombre, email
FROM Cliente
WHERE telefono IS NULL;
```

## 6. Funciones de agregación ⭐

| Función | Descripción | Nota sobre NULL |
|---------|-------------|-----------------|
| `COUNT(*)` | Cuenta TODAS las filas | Incluye NULLs |
| `COUNT(col)` | Cuenta valores NO nulos | **Ignora NULLs** |
| `COUNT(DISTINCT col)` | Cuenta valores distintos no nulos | **Ignora NULLs** |
| `SUM(col)` | Suma | Ignora NULLs |
| `AVG(col)` | Promedio | Ignora NULLs |
| `MIN(col)` | Valor mínimo | Ignora NULLs |
| `MAX(col)` | Valor máximo | Ignora NULLs |

> **Clave:** `COUNT(*)` vs `COUNT(col)` — el primero cuenta TODAS las filas (incluidas las que tienen NULL); el segundo solo cuenta valores no nulos de esa columna.

## 7. GROUP BY ⭐

Agrupa filas para aplicar funciones de agregación sobre cada grupo:

```sql
SELECT department_id, job_id, SUM(salary)
FROM employees
GROUP BY department_id, job_id;
```

**Regla fundamental:** Toda columna en el SELECT que **NO** sea función de agregación **DEBE** estar en el GROUP BY.

## 8. HAVING — Filtrar grupos ⭐

| Cláusula | Filtra | Momento | ¿Funciones de grupo? |
|----------|--------|---------|---------------------|
| **WHERE** | Filas individuales | ANTES de agrupar | ❌ NO |
| **HAVING** | Grupos | DESPUÉS de agrupar | ✅ SÍ |

```sql
-- Departamentos con salario promedio > 10000
SELECT department_id, MAX(salary)
FROM employees
GROUP BY department_id
HAVING MAX(salary) > 10000;
```

**Del Lab5:**
```sql
-- Cursos con al menos 1 inscrito
SELECT c.nombre_curso, COUNT(m.estudiante) AS total_inscritos
FROM Curso c
LEFT JOIN Matricula m ON c.id_curso = m.curso
GROUP BY c.id_curso, c.nombre_curso
HAVING total_inscritos > 0;
```

## 9. JOINs (Combinaciones) ⭐⭐

Los JOINs combinan datos de dos o más tablas. Son **esenciales** para obtener información relacionada.

| Tipo | Resultado | Sin coincidencia |
|------|-----------|-----------------|
| **INNER JOIN** | Solo filas con match en AMBAS tablas | Se excluyen |
| **LEFT JOIN** | TODAS las de la izquierda + matches de la derecha | Derecha = NULL |
| **RIGHT JOIN** | TODAS las de la derecha + matches de la izquierda | Izquierda = NULL |
| **FULL JOIN** | TODAS las filas de AMBAS tablas | NULL donde no hay match |

```mermaid
graph LR
    subgraph "INNER JOIN"
        A1["Solo coincidencias<br/>de AMBAS tablas"]
    end
    subgraph "LEFT JOIN"
        A2["TODAS las de la izquierda<br/>+ coincidencias de la derecha"]
    end
    subgraph "RIGHT JOIN"
        A3["TODAS las de la derecha<br/>+ coincidencias de la izquierda"]
    end
```

**Del Lab5 SistemaUniversidad:**
```sql
-- INNER JOIN: Solo alumnos matriculados en cursos existentes
SELECT c.nombre_curso AS Curso,
       a.nombre AS Alumno,
       m.fecha_matricula
FROM Matricula m
INNER JOIN Alumno a ON m.estudiante = a.id_alumno
INNER JOIN Curso c ON m.curso = c.id_curso
ORDER BY c.nombre_curso;

-- LEFT JOIN: Todos los cursos, incluso sin profesor asignado
SELECT a.nombre AS Alumno,
       c.nombre_curso AS Curso,
       CONCAT(p.nombre, ' ', p.apellido) AS Profesor
FROM Alumno a
JOIN Matricula m ON a.id_alumno = m.estudiante
JOIN Curso c ON m.curso = c.id_curso
LEFT JOIN Profesor p ON c.docente = p.id_profesor;
```

**Del Lab5 SistemaVentas:**
```sql
-- JOIN entre Tienda y Vendedor
SELECT t.nombre AS Tienda,
       v.nombre AS Vendedor,
       v.puesto
FROM Tienda t
JOIN Vendedor v ON t.id_tienda = v.id_tienda
ORDER BY t.nombre;
```

## 10. Subconsultas ⭐

Una subconsulta es un SELECT anidado dentro de otra instrucción SQL.

### Reglas:
1. Encerrar entre paréntesis
2. Colocar al lado derecho del operador de comparación

### Tipos de subconsultas

| Tipo | Ubicación | Ejemplo |
|------|-----------|---------|
| **Condición** | `WHERE` | `WHERE salary > (SELECT AVG(salary) FROM employees)` |
| **Tabla derivada** | `FROM` | `FROM (SELECT ...) AS T` |
| **Expresión** | `SELECT` | `(SELECT nombre FROM dept WHERE dept.id = emp.dpto)` |

```sql
-- Subconsulta en WHERE: Empleados que ganan más que Abel
SELECT last_name
FROM employees
WHERE salary > (SELECT salary FROM employees WHERE last_name = 'Abel');

-- Subconsulta como tabla derivada
SELECT T.order_id, T.customer_id
FROM (SELECT order_id, customer_id FROM orders) T;

-- Subconsulta como expresión en SELECT
SELECT DISTINCT oi.product_id, oi.quantity,
    (SELECT product_name FROM product_information
     WHERE product_information.product_id = oi.product_id) AS prod
FROM order_items oi
WHERE oi.quantity > 150;
```

### Operadores ANY y ALL

| Operador | Significado | Equivale a |
|----------|-------------|------------|
| `< ANY(sub)` | Menor que **alguno** | `< MAX(sub)` |
| `> ANY(sub)` | Mayor que **alguno** | `> MIN(sub)` |
| `< ALL(sub)` | Menor que **todos** | `< MIN(sub)` |
| `> ALL(sub)` | Mayor que **todos** | `> MAX(sub)` |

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

## 11. Funciones de grupo anidadas

```sql
-- Máximo salario promedio por departamento
SELECT MAX(AVG(salary))
FROM employees
GROUP BY department_id;
```

---

# Ejemplos

### Ejemplo integrador del Lab5: Carga académica de profesores

```sql
-- Muestra cuántos cursos dicta cada profesor y la suma de créditos
SELECT p.nombre, p.apellido,
    COUNT(c.id_curso) AS cantidad_cursos,
    SUM(c.creditos) AS total_creditos
FROM Profesor p
JOIN Curso c ON p.id_profesor = c.docente
GROUP BY p.id_profesor, p.nombre, p.apellido;
```

**Análisis línea por línea:**
1. `SELECT`: Proyecta nombre, apellido + dos funciones de grupo
2. `FROM Profesor p`: Tabla principal con alias `p`
3. `JOIN Curso c ON ...`: Combina con Curso usando la FK `docente`
4. `GROUP BY`: Agrupa por profesor (todo lo que no es función de grupo)
5. **Resultado:** Cada fila muestra un profesor con su carga académica

---

# Aplicación en el proyecto

En la implementación del proyecto, las consultas DML son fundamentales para:

1. **Insertar datos de prueba** con INSERT
2. **Generar reportes** con SELECT + JOIN + GROUP BY
3. **Actualizar registros** con UPDATE + WHERE
4. **Demostrar la integridad** provocando y atrapando errores

Usa consultas que combinen múltiples JOINs, funciones de agregación y subconsultas para demostrar que tu diseño funciona correctamente.

---

# Casos típicos de examen

1. **Escriba una consulta que muestre el salario promedio por departamento, solo para departamentos con promedio > 3000.**

2. **¿Cuál es la diferencia entre WHERE y HAVING? ¿Cuándo se usa cada uno?**

3. **Explique los 4 tipos de JOIN con un ejemplo de cuándo usaría cada uno.**

4. **Escriba una subconsulta que muestre los empleados que ganan más que el promedio de su departamento.**

5. **Dado un esquema con varias tablas, escriba una consulta con múltiples JOINs para generar un reporte.**

---

# Errores frecuentes

| Error | Por qué es incorrecto | Corrección |
|-------|----------------------|------------|
| Usar WHERE con funciones de grupo | WHERE filtra ANTES de agrupar, no puede usar COUNT, AVG, etc. | Usa HAVING para filtrar grupos |
| Olvidar columnas en GROUP BY | Toda columna en SELECT que no sea función de grupo debe estar en GROUP BY | Revisa que todas las columnas estén cubiertas |
| Confundir INNER JOIN con LEFT JOIN | INNER solo muestra coincidencias; LEFT muestra TODO de la izquierda | Si necesitas "todos" de una tabla, usa LEFT/RIGHT JOIN |
| Orden incorrecto de cláusulas | El orden es SELECT→FROM→WHERE→GROUP BY→HAVING→ORDER BY | Memorizalo |
| `COUNT(*)` vs `COUNT(col)` | `COUNT(*)` cuenta todas las filas; `COUNT(col)` ignora NULLs | Elige según necesites incluir o excluir NULLs |
| UPDATE/DELETE sin WHERE | Modifica/elimina TODAS las filas | Siempre incluye WHERE (salvo que sea intencional) |
| No usar alias en JOINs múltiples | Sin alias, las columnas ambiguas causan error | `FROM tabla t` + `t.columna` |

---

# Preguntas de recuperación activa

1. **Explica con tus palabras** el orden de ejecución de una consulta SQL (FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY). ¿Por qué importa este orden?

2. **¿Qué diferencia existe entre** `COUNT(*)` y `COUNT(columna)`? Inventa un ejemplo donde den resultados diferentes.

3. **¿Cómo resolverías** una consulta donde necesitas mostrar TODOS los cursos incluyendo los que no tienen alumnos matriculados? ¿Qué tipo de JOIN usarías?

4. **¿Por qué ocurre** que no puedes usar `WHERE AVG(salary) > 5000`?

5. **Escribe de memoria** una consulta con JOIN + GROUP BY + HAVING que muestre los departamentos con más de 5 empleados.

---

# Autoevaluación

- [ ] ¿Puedo escribir consultas con múltiples JOINs?
- [ ] ¿Domino la diferencia entre WHERE y HAVING?
- [ ] ¿Puedo usar subconsultas en WHERE, FROM y SELECT?
- [ ] ¿Sé usar funciones de agregación correctamente?
- [ ] ¿Conozco el orden de ejecución de una consulta SQL?
- [ ] ¿Qué conceptos sigo confundiendo?
- [ ] ¿Qué debo volver a revisar?

---

# Resumen de una página

**DML** manipula datos con 4 comandos: **INSERT** (agregar filas), **UPDATE** (modificar), **DELETE** (eliminar), **SELECT** (consultar).

Los operadores de comparación incluyen: `=`, `<>`, `<`, `>`, `BETWEEN`, `IN`, `LIKE` (`%` = cualquier cadena, `_` = un carácter), `IS NULL`.

Las **funciones de agregación** son: `COUNT(*)` (todas las filas), `COUNT(col)` (no nulos), `SUM`, `AVG`, `MIN`, `MAX`. Todas ignoran NULLs excepto `COUNT(*)`.

**GROUP BY** agrupa filas. Regla: toda columna en SELECT que no sea función de grupo DEBE estar en GROUP BY. **WHERE** filtra filas ANTES de agrupar; **HAVING** filtra grupos DESPUÉS.

Los **JOINs** combinan tablas: **INNER** (solo coincidencias), **LEFT** (todas las de la izquierda), **RIGHT** (todas las de la derecha), **FULL** (todas de ambas). Las filas sin match muestran NULL.

Las **subconsultas** son SELECT anidados: en WHERE (filtro), FROM (tabla derivada) o SELECT (expresión). Los operadores **ANY** y **ALL** comparan con conjuntos de valores.

Orden de ejecución: FROM → WHERE → GROUP BY → funciones → HAVING → SELECT → ORDER BY.
