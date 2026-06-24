# Práctica — Semana 07: SQL — DML

---

## Ejercicio 1 · Concepto básico

**Enunciado:** Usando el esquema del Lab5 SistemaUniversidad, escribe las consultas DML para:

a) Insertar un nuevo profesor: Carlos Mendoza, especialidad "IA".
b) Insertar un nuevo curso "Redes" con 3 créditos, sin profesor asignado.
c) Actualizar el salario de la especialidad de Carlos Mendoza a "Inteligencia Artificial".
d) Eliminar todos los cursos que no tengan profesor asignado.

```sql
-- Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

```sql
-- a) Insertar profesor
INSERT INTO Profesor (nombre, apellido, especialidad)
VALUES ('Carlos', 'Mendoza', 'IA');

-- b) Insertar curso sin profesor
INSERT INTO Curso (nombre_curso, creditos, docente)
VALUES ('Redes', 3, NULL);

-- c) Actualizar especialidad
UPDATE Profesor
SET especialidad = 'Inteligencia Artificial'
WHERE nombre = 'Carlos' AND apellido = 'Mendoza';

-- d) Eliminar cursos sin profesor
DELETE FROM Curso
WHERE docente IS NULL;
```

**Nota:** El DELETE del punto d) podría fallar si algún curso sin profesor tiene matrículas. Depende de la configuración ON DELETE de la FK en Matricula.

</details>

---

## Ejercicio 2 · Aplicación directa

**Enunciado:** Escribe las consultas SQL para obtener la siguiente información del Lab5 SistemaVentas:

a) Todos los productos con precio entre 5.00 y 15.00, ordenados por precio descendente.
b) Clientes cuyo nombre empiece con 'M' o 'L'.
c) Vendedores que trabajan en tiendas cuyo nombre contiene 'Huaylas'.
d) Productos cuyo precio sea mayor que el precio promedio de todos los productos.

```sql
-- Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

```sql
-- a) Productos entre 5 y 15, orden descendente
SELECT descripcion, precio
FROM Producto
WHERE precio BETWEEN 5.00 AND 15.00
ORDER BY precio DESC;

-- b) Clientes con nombre que empieza con M o L
SELECT nombre, email
FROM Cliente
WHERE nombre LIKE 'M%' OR nombre LIKE 'L%';

-- c) Vendedores en tiendas con 'Huaylas'
SELECT v.nombre AS Vendedor, t.nombre AS Tienda
FROM Vendedor v
JOIN Tienda t ON v.id_tienda = t.id_tienda
WHERE t.nombre LIKE '%Huaylas%';

-- d) Productos con precio mayor al promedio (subconsulta)
SELECT descripcion, precio
FROM Producto
WHERE precio > (SELECT AVG(precio) FROM Producto);
```

</details>

---

## Ejercicio 3 · Caso típico de examen

**Enunciado:** Usando el esquema del Lab5 SistemaUniversidad, escribe consultas con GROUP BY y HAVING:

a) Cantidad de alumnos matriculados por curso. Mostrar nombre del curso y total.
b) Solo los cursos con más de 1 alumno matriculado.
c) Profesor que más cursos dicta (nombre, apellido, cantidad de cursos).

```sql
-- Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

```sql
-- a) Cantidad de alumnos por curso
SELECT c.nombre_curso, COUNT(m.estudiante) AS total_alumnos
FROM Curso c
LEFT JOIN Matricula m ON c.id_curso = m.curso
GROUP BY c.id_curso, c.nombre_curso;

-- b) Cursos con más de 1 alumno
SELECT c.nombre_curso, COUNT(m.estudiante) AS total_alumnos
FROM Curso c
JOIN Matricula m ON c.id_curso = m.curso
GROUP BY c.id_curso, c.nombre_curso
HAVING COUNT(m.estudiante) > 1;

-- c) Profesor que más cursos dicta
SELECT p.nombre, p.apellido, COUNT(c.id_curso) AS cantidad_cursos
FROM Profesor p
JOIN Curso c ON p.id_profesor = c.docente
GROUP BY p.id_profesor, p.nombre, p.apellido
ORDER BY cantidad_cursos DESC
LIMIT 1;
```

**Notas:**
- En a) usamos LEFT JOIN para incluir cursos sin matrículas (mostrarían 0).
- En b) usamos JOIN (INNER) porque solo nos interesan cursos CON matrículas.
- En c) usamos ORDER BY + LIMIT 1 para obtener solo el primero.

</details>

---

## Ejercicio 4 · Caso intermedio

**Enunciado:** Escribe las consultas con múltiples JOINs:

a) Reporte completo: nombre del alumno, nombre del curso, nombre del profesor — para todas las matrículas. Si un curso no tiene profesor, mostrar NULL.

b) Monto total de ventas por tienda en el SistemaVentas. Mostrar nombre de tienda y total vendido, solo para tiendas con ventas totales superiores a 30.

```sql
-- Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

```sql
-- a) Reporte alumno-curso-profesor
SELECT
    CONCAT(a.nombre, ' ', a.apellido) AS Alumno,
    c.nombre_curso AS Curso,
    CONCAT(p.nombre, ' ', p.apellido) AS Profesor
FROM Alumno a
JOIN Matricula m ON a.id_alumno = m.estudiante
JOIN Curso c ON m.curso = c.id_curso
LEFT JOIN Profesor p ON c.docente = p.id_profesor
ORDER BY a.apellido, c.nombre_curso;

-- b) Monto total de ventas por tienda
SELECT
    t.nombre AS Tienda,
    SUM(v.monto_total) AS total_vendido
FROM Tienda t
JOIN Vendedor ve ON t.id_tienda = ve.id_tienda
JOIN Venta v ON ve.id_vendedor = v.id_vendedor
GROUP BY t.id_tienda, t.nombre
HAVING SUM(v.monto_total) > 30
ORDER BY total_vendido DESC;
```

**Análisis de b):**
- Se necesitan 3 JOINs: Tienda → Vendedor → Venta (la tienda no tiene relación directa con la venta; pasa por el vendedor).
- GROUP BY agrupa por tienda.
- HAVING filtra solo las tiendas con total > 30.
- SUM(monto_total) calcula la suma de todas las ventas de cada tienda.

</details>

---

## Ejercicio 5 · Caso integrador

**Enunciado:** Escribe las siguientes consultas avanzadas:

a) **Subconsulta correlacionada:** Muestra los alumnos que están matriculados en más cursos que el promedio de cursos por alumno.

b) **ANY/ALL:** Muestra los productos del SistemaVentas cuyo precio es mayor que TODOS los productos de la categoría cuya descripción contiene 'Fideos' (usa ALL).

c) **Subconsulta en FROM:** Muestra el profesor con mayor carga total de créditos, usando una subconsulta como tabla derivada.

```sql
-- Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

```sql
-- a) Alumnos con más cursos que el promedio
SELECT a.nombre, a.apellido, COUNT(m.curso) AS num_cursos
FROM Alumno a
JOIN Matricula m ON a.id_alumno = m.estudiante
GROUP BY a.id_alumno, a.nombre, a.apellido
HAVING COUNT(m.curso) > (
    SELECT AVG(cursos_por_alumno)
    FROM (
        SELECT COUNT(curso) AS cursos_por_alumno
        FROM Matricula
        GROUP BY estudiante
    ) AS subconsulta
);

-- b) Productos más caros que TODOS los "Fideos"
SELECT descripcion, precio
FROM Producto
WHERE precio > ALL (
    SELECT precio
    FROM Producto
    WHERE descripcion LIKE '%Fideos%'
);

-- c) Profesor con mayor carga de créditos (tabla derivada)
SELECT carga.nombre, carga.apellido, carga.total_creditos
FROM (
    SELECT p.nombre, p.apellido, SUM(c.creditos) AS total_creditos
    FROM Profesor p
    JOIN Curso c ON p.id_profesor = c.docente
    GROUP BY p.id_profesor, p.nombre, p.apellido
) AS carga
ORDER BY carga.total_creditos DESC
LIMIT 1;
```

**Nota sobre a):** Usamos una subconsulta dentro de otra subconsulta (anidada). La interior calcula cursos por alumno; la exterior calcula el promedio de eso; el HAVING compara.

</details>
