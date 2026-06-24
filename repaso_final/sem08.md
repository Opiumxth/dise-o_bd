# Semana 08 — Álgebra Relacional

## Diseño de Bases de Datos · UNMSM 2026-I

---

# Objetivos

- Comprender el álgebra relacional como fundamento teórico de SQL.
- Dominar las operaciones fundamentales: selección, proyección, unión, diferencia, producto cartesiano, renombramiento.
- Aplicar operaciones derivadas: intersección, join natural, theta-join, división.
- Traducir expresiones de álgebra relacional a SQL y viceversa.

---

# Conceptos clave

| Concepto | Definición |
|----------|------------|
| **Álgebra relacional** | Lenguaje formal de consulta que define operaciones sobre relaciones |
| **Operación unaria** | Opera sobre una sola relación (selección, proyección, renombramiento) |
| **Operación binaria** | Opera sobre dos relaciones (unión, diferencia, producto cartesiano) |
| **Operación derivada** | Se puede expresar con las fundamentales (intersección, join, división) |

---

# Explicación detallada

## 1. ¿Qué es el álgebra relacional?

El álgebra relacional es un **lenguaje formal y procedimental** para manipular relaciones. Es el fundamento teórico de SQL — cada operación SQL tiene una equivalencia en álgebra relacional.

A diferencia de SQL (que es **declarativo** — dices QUÉ quieres), el álgebra relacional es **procedimental** — describes CÓMO obtenerlo, paso a paso.

```mermaid
graph LR
    AR["Álgebra Relacional<br/>(Procedimental)"] -->|"implementa"| SQL["SQL<br/>(Declarativo)"]
    AR -->|"fundamento de"| O["Optimizador<br/>de consultas"]
```

## 2. Operaciones fundamentales (6 operaciones)

### 2.1. Selección (σ) — Filtrar filas

Selecciona las tuplas que cumplen una condición. Equivale a `WHERE` en SQL.

```
σ condición (R)
```

**Equivalencia SQL:**
```
σ salario>3000 (EMPLEADO)  →  SELECT * FROM EMPLEADO WHERE salario > 3000
```

**Propiedades:**
- El resultado tiene el **mismo esquema** que la relación original
- Se pueden combinar condiciones con ∧ (AND), ∨ (OR), ¬ (NOT)
- Es conmutativa: σ_c1(σ_c2(R)) = σ_c2(σ_c1(R))

### 2.2. Proyección (π) — Seleccionar columnas

Selecciona ciertos atributos y **elimina duplicados**. Equivale a `SELECT DISTINCT` en SQL.

```
π atributos (R)
```

**Equivalencia SQL:**
```
π nombre, salario (EMPLEADO)  →  SELECT DISTINCT nombre, salario FROM EMPLEADO
```

**Propiedades:**
- Elimina automáticamente las tuplas duplicadas
- El grado del resultado puede ser menor que el original
- No es conmutativa en general

### 2.3. Unión (∪)

Combina las tuplas de dos relaciones **compatibles en unión** (mismo grado y dominios).

```
R ∪ S
```

**Equivalencia SQL:**
```
R ∪ S  →  SELECT * FROM R UNION SELECT * FROM S
```

**Propiedades:**
- Elimina duplicados
- R y S deben ser compatibles en unión
- Es conmutativa: R ∪ S = S ∪ R

### 2.4. Diferencia (−)

Tuplas que están en R pero NO en S.

```
R − S
```

**Equivalencia SQL:**
```
R − S  →  SELECT * FROM R EXCEPT SELECT * FROM S
-- En MySQL: SELECT * FROM R WHERE ... NOT IN (SELECT * FROM S)
```

**Propiedades:**
- R y S deben ser compatibles en unión
- **No es conmutativa:** R − S ≠ S − R

### 2.5. Producto cartesiano (×)

Combina CADA tupla de R con CADA tupla de S.

```
R × S
```

Si R tiene n tuplas y S tiene m tuplas, el resultado tiene **n × m** tuplas.

**Equivalencia SQL:**
```
R × S  →  SELECT * FROM R, S
-- o: SELECT * FROM R CROSS JOIN S
```

### 2.6. Renombramiento (ρ)

Renombra una relación o sus atributos.

```
ρ nuevo_nombre (R)
ρ (B1, B2, ..., Bn) (R)    -- renombra los atributos
```

**Equivalencia SQL:**
```
ρ E (EMPLEADO)  →  SELECT * FROM EMPLEADO AS E
```

## 3. Operaciones derivadas

### 3.1. Intersección (∩)

Tuplas que están en R **Y también** en S.

```
R ∩ S = R − (R − S)
```

**Equivalencia SQL:**
```
R ∩ S  →  SELECT * FROM R INTERSECT SELECT * FROM S
```

### 3.2. Join Natural (⋈)

Combina dos relaciones por los atributos con el **mismo nombre**, eliminando la columna duplicada.

```
R ⋈ S
```

**Equivalencia SQL:**
```
R ⋈ S  →  SELECT * FROM R NATURAL JOIN S
-- o más explícito: SELECT * FROM R JOIN S ON R.attr = S.attr
```

### 3.3. Theta Join (⋈θ)

Join con una condición arbitraria (no solo igualdad).

```
R ⋈ condición S = σ condición (R × S)
```

**Equivalencia SQL:**
```
R ⋈ (R.a > S.b) S  →  SELECT * FROM R JOIN S ON R.a > S.b
```

### 3.4. Equi-Join

Caso especial del theta-join donde la condición es de **igualdad**.

```
R ⋈ (R.a = S.b) S
```

### 3.5. Outer Join (Join externo)

Preserva las tuplas sin correspondencia rellenando con NULL:

| Tipo | Símbolo | Equivale a |
|------|---------|------------|
| Left Outer Join | ⟕ | `LEFT JOIN` |
| Right Outer Join | ⟖ | `RIGHT JOIN` |
| Full Outer Join | ⟗ | `FULL JOIN` |

### 3.6. División (÷)

Encuentra las tuplas de R asociadas con **TODAS** las tuplas de S.

```
R ÷ S
```

**Ejemplo:** "¿Qué alumnos están matriculados en TODOS los cursos?"

```
MATRICULA(alumno, curso) ÷ CURSO(curso)
```

**Equivalencia SQL (usando doble negación):**
```sql
SELECT DISTINCT alumno FROM Matricula M1
WHERE NOT EXISTS (
    SELECT curso FROM Curso
    WHERE curso NOT IN (
        SELECT curso FROM Matricula M2 WHERE M2.alumno = M1.alumno
    )
);
```

## 4. Tabla resumen de operaciones

| Operación | Símbolo | Tipo | Equivalente SQL |
|-----------|---------|------|-----------------|
| Selección | σ | Unaria | WHERE |
| Proyección | π | Unaria | SELECT DISTINCT |
| Unión | ∪ | Binaria | UNION |
| Diferencia | − | Binaria | EXCEPT / NOT IN |
| Producto cartesiano | × | Binaria | CROSS JOIN |
| Renombramiento | ρ | Unaria | AS (alias) |
| Intersección | ∩ | Derivada | INTERSECT |
| Join natural | ⋈ | Derivada | NATURAL JOIN / JOIN ON |
| División | ÷ | Derivada | NOT EXISTS + NOT IN |

---

# Ejemplos

### Ejemplo 1: Traducir SQL a álgebra relacional

**SQL:**
```sql
SELECT nombre, salario
FROM Empleado
WHERE departamento = 'Ventas' AND salario > 3000;
```

**Álgebra relacional:**
```
π nombre, salario (σ departamento='Ventas' ∧ salario>3000 (EMPLEADO))
```

### Ejemplo 2: Join en álgebra relacional (Lab5)

**SQL del Lab5:**
```sql
SELECT a.nombre AS Alumno, c.nombre_curso AS Curso
FROM Alumno a
JOIN Matricula m ON a.id_alumno = m.estudiante
JOIN Curso c ON m.curso = c.id_curso;
```

**Álgebra relacional:**
```
π nombre, nombre_curso (ALUMNO ⋈ (id_alumno=estudiante) MATRICULA ⋈ (curso=id_curso) CURSO)
```

### Ejemplo 3: División

**Pregunta:** "¿Qué alumnos están matriculados en todos los cursos del profesor con id=3?"

```
Paso 1: Obtener los cursos del profesor 3
         CURSOS_P3 = π id_curso (σ docente=3 (CURSO))

Paso 2: Obtener las matrículas (alumno, curso)
         MATR = π estudiante, curso (MATRICULA)

Paso 3: Dividir
         RESULTADO = MATR ÷ CURSOS_P3
```

---

# Aplicación en el proyecto

El álgebra relacional te ayuda a **pensar formalmente** sobre tus consultas. Si puedes expresar una consulta en álgebra relacional, puedes traducirla a SQL de forma sistemática.

En el proyecto, cuando necesites consultas complejas:
1. Exprésalas primero en álgebra relacional
2. Tradúcelas a SQL paso a paso
3. Verifica que el resultado sea el esperado

---

# Casos típicos de examen

1. **Traduzca la siguiente consulta SQL a álgebra relacional.**

2. **Dada la expresión de álgebra relacional, escriba la consulta SQL equivalente.**

3. **¿Cuáles son las 6 operaciones fundamentales del álgebra relacional?**

4. **Explique la diferencia entre join natural y equi-join.**

5. **Resuelva usando álgebra relacional:** "Obtener los nombres de los empleados que trabajan en el departamento de Ventas y ganan más de 3000."

---

# Errores frecuentes

| Error | Por qué es incorrecto | Corrección |
|-------|----------------------|------------|
| Confundir selección (σ) con proyección (π) | σ filtra **filas**; π selecciona **columnas** | σ = WHERE; π = SELECT DISTINCT |
| Olvidar que la unión requiere compatibilidad | R ∪ S solo funciona si tienen el mismo esquema | Verifica grado y dominios antes de unir |
| Creer que la diferencia es conmutativa | R − S ≠ S − R | La diferencia conserva lo que está en la primera pero no en la segunda |
| No entender la división | Es la operación más compleja | Piensa en "todos" → división |
| Confundir producto cartesiano con join | El producto cartesiano combina TODO con TODO; el join filtra | × = todas las combinaciones; ⋈ = solo las que coinciden |

---

# Preguntas de recuperación activa

1. **Explica con tus palabras** por qué el álgebra relacional es importante si ya tenemos SQL.

2. **¿Qué diferencia existe entre** selección (σ) y proyección (π)? Escribe una expresión de ejemplo para cada una.

3. **¿Cómo resolverías** en álgebra relacional la consulta "alumnos que están matriculados en TODOS los cursos"?

4. **¿Por qué ocurre** que el producto cartesiano de dos tablas con 100 filas cada una produce 10,000 filas?

5. **Traduce** la siguiente expresión a SQL: `π nombre (σ salario>5000 (EMPLEADO ⋈ (dpto=numDep) DEPARTAMENTO))`

---

# Autoevaluación

- [ ] ¿Puedo nombrar las 6 operaciones fundamentales?
- [ ] ¿Puedo traducir de álgebra relacional a SQL y viceversa?
- [ ] ¿Entiendo la operación de división?
- [ ] ¿Sé cuándo usar cada tipo de join en álgebra relacional?
- [ ] ¿Qué conceptos sigo confundiendo?
- [ ] ¿Qué debo volver a revisar?

---

# Resumen de una página

El **álgebra relacional** es el fundamento teórico de SQL. Es procedimental (describes CÓMO obtener el resultado) a diferencia de SQL que es declarativo (describes QUÉ quieres).

Las **6 operaciones fundamentales** son: **selección** (σ — filtrar filas = WHERE), **proyección** (π — seleccionar columnas = SELECT DISTINCT), **unión** (∪ — combinar tuplas = UNION), **diferencia** (− — lo que está en R pero no en S = EXCEPT), **producto cartesiano** (× — todas las combinaciones = CROSS JOIN), y **renombramiento** (ρ — alias = AS).

Las **operaciones derivadas** se construyen con las fundamentales: **intersección** (∩ = R − (R − S)), **join natural** (⋈ = selección sobre producto cartesiano), **theta-join** (⋈θ — join con condición arbitraria), **equi-join** (theta-join con igualdad), **outer join** (preserva tuplas sin match — LEFT/RIGHT/FULL JOIN), y **división** (÷ — tuplas asociadas con TODAS las de otra relación).

La operación más difícil es la **división**: encuentra las tuplas de R que están asociadas con TODAS las tuplas de S. En SQL se implementa con doble negación (NOT EXISTS + NOT IN).

Para traducir entre álgebra relacional y SQL: σ → WHERE, π → SELECT, ∪ → UNION, ⋈ → JOIN, × → CROSS JOIN, ρ → AS.
