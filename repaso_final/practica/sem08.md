# Práctica — Semana 08: Álgebra Relacional

---

## Ejercicio 1 · Concepto básico

**Enunciado:** Para cada operación del álgebra relacional, escribe su equivalente SQL:

| Álgebra relacional | SQL equivalente |
|--------------------|-----------------|
| σ salario>3000 (EMPLEADO) | |
| π nombre, salario (EMPLEADO) | |
| EMPLEADO × DEPARTAMENTO | |
| ρ E (EMPLEADO) | |
| EMPLEADO ∪ CONSULTOR | |
| EMPLEADO − CONSULTOR | |

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

| Álgebra relacional | SQL equivalente |
|--------------------|-----------------|
| σ salario>3000 (EMPLEADO) | `SELECT * FROM EMPLEADO WHERE salario > 3000` |
| π nombre, salario (EMPLEADO) | `SELECT DISTINCT nombre, salario FROM EMPLEADO` |
| EMPLEADO × DEPARTAMENTO | `SELECT * FROM EMPLEADO CROSS JOIN DEPARTAMENTO` |
| ρ E (EMPLEADO) | `SELECT * FROM EMPLEADO AS E` |
| EMPLEADO ∪ CONSULTOR | `SELECT * FROM EMPLEADO UNION SELECT * FROM CONSULTOR` |
| EMPLEADO − CONSULTOR | `SELECT * FROM EMPLEADO EXCEPT SELECT * FROM CONSULTOR` (o con NOT IN en MySQL) |

**Clave:** σ = WHERE, π = SELECT DISTINCT, × = CROSS JOIN, ρ = AS, ∪ = UNION, − = EXCEPT.

</details>

---

## Ejercicio 2 · Aplicación directa

**Enunciado:** Traduce las siguientes consultas SQL a álgebra relacional:

a) `SELECT nombre FROM Empleado WHERE departamento = 'Ventas'`

b) `SELECT DISTINCT e.nombre, d.nombre FROM Empleado e JOIN Departamento d ON e.cod_dep = d.num_dep WHERE e.salario > 5000`

c) `SELECT nombre FROM Alumno WHERE id_alumno NOT IN (SELECT estudiante FROM Matricula)`

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**a)**
```
π nombre (σ departamento='Ventas' (EMPLEADO))
```

**b)**
```
π e.nombre, d.nombre (σ e.salario>5000 (EMPLEADO ⋈ (cod_dep=num_dep) DEPARTAMENTO))
```

O equivalentemente:
```
π nombre_emp, nombre_dep (σ salario>5000 (EMPLEADO ⋈ (cod_dep=num_dep) DEPARTAMENTO))
```

**c)** (alumnos sin matrículas = alumnos que no están en la proyección de Matricula)
```
π nombre (ALUMNO − (ALUMNO ⋈ MATRICULA))
```

O usando diferencia directa con proyección:
```
π nombre (ALUMNO) − π nombre (ALUMNO ⋈ (id_alumno=estudiante) MATRICULA)
```

Más precisamente (conservando id para la diferencia):
```
π nombre (ALUMNO ⋈ (id_alumno) (π id_alumno (ALUMNO) − π estudiante (MATRICULA)))
```

</details>

---

## Ejercicio 3 · Caso típico de examen

**Enunciado:** Dado el esquema:
```
PROFESOR (id_prof, nombre, especialidad)
CURSO (id_curso, nombre_curso, creditos, id_prof FK)
ALUMNO (id_alumno, nombre, correo)
MATRICULA (id_alumno FK, id_curso FK)
```

Escribe en álgebra relacional:

a) Nombres de profesores que dictan cursos de más de 4 créditos.
b) Nombres de alumnos matriculados en el curso "Base de Datos".
c) Nombre de alumnos que NO están matriculados en ningún curso.

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**a) Profesores con cursos de más de 4 créditos:**
```
π nombre (PROFESOR ⋈ (id_prof=id_prof) σ creditos>4 (CURSO))
```

**b) Alumnos matriculados en "Base de Datos":**
```
π nombre (ALUMNO ⋈ (id_alumno=id_alumno) MATRICULA ⋈ (id_curso=id_curso) σ nombre_curso='Base de Datos' (CURSO))
```

**c) Alumnos sin matrículas:**
```
π nombre (ALUMNO) − π nombre (ALUMNO ⋈ (id_alumno=id_alumno) MATRICULA)
```

O con proyección sobre ids primero:
```
ALUMNOS_MATRICULADOS = π id_alumno (MATRICULA)
ALUMNOS_SIN_MATRICULA = π id_alumno (ALUMNO) − ALUMNOS_MATRICULADOS
RESULTADO = π nombre (ALUMNO ⋈ ALUMNOS_SIN_MATRICULA)
```

</details>

---

## Ejercicio 4 · Caso intermedio

**Enunciado:** Resuelve usando álgebra relacional. Muestra los pasos intermedios.

> "Obtener los nombres de los alumnos que están matriculados en TODOS los cursos que dicta el profesor 'Alan Turing'."

Pista: Esta consulta requiere la operación de **división (÷)**.

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**Paso 1:** Obtener los cursos del profesor 'Alan Turing'
```
CURSOS_TURING = π id_curso (CURSO ⋈ (id_prof=id_prof) σ nombre='Alan Turing' (PROFESOR))
```

**Paso 2:** Obtener las matrículas (alumno, curso)
```
MATR = π id_alumno, id_curso (MATRICULA)
```

**Paso 3:** Dividir — alumnos matriculados en TODOS los cursos de Turing
```
ALUMNOS_TODOS = MATR ÷ CURSOS_TURING
```

**Paso 4:** Obtener nombres
```
RESULTADO = π nombre (ALUMNO ⋈ ALUMNOS_TODOS)
```

**Equivalente SQL:**
```sql
SELECT a.nombre
FROM Alumno a
JOIN Matricula m ON a.id_alumno = m.id_alumno
JOIN Curso c ON m.id_curso = c.id_curso
JOIN Profesor p ON c.id_prof = p.id_prof
WHERE p.nombre = 'Alan Turing'
GROUP BY a.id_alumno, a.nombre
HAVING COUNT(DISTINCT c.id_curso) = (
    SELECT COUNT(*)
    FROM Curso c2
    JOIN Profesor p2 ON c2.id_prof = p2.id_prof
    WHERE p2.nombre = 'Alan Turing'
);
```

</details>

---

## Ejercicio 5 · Caso integrador

**Enunciado:** Traduce la siguiente expresión de álgebra relacional a SQL. Luego explica qué información devuelve.

```
π nombre_curso, creditos (
    σ creditos > 3 (CURSO)
    −
    (CURSO ⋈ (id_curso=id_curso) MATRICULA)
)
```

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**Traducción a SQL:**
```sql
SELECT nombre_curso, creditos
FROM Curso
WHERE creditos > 3
AND id_curso NOT IN (
    SELECT DISTINCT curso
    FROM Matricula
);
```

**¿Qué información devuelve?**
Muestra los cursos con más de 3 créditos que **no tienen ningún alumno matriculado**. Es decir:
1. Primero selecciona cursos con creditos > 3
2. Luego resta los cursos que aparecen en Matricula (los que tienen alumnos)
3. El resultado son cursos de +3 créditos sin alumnos

**Desglose de la expresión:**
- `σ creditos > 3 (CURSO)` = cursos con más de 3 créditos
- `CURSO ⋈ MATRICULA` = cursos que tienen al menos una matrícula
- La diferencia (−) produce cursos con +3 créditos que NO tienen matrículas
- π proyecta solo nombre y créditos

</details>
