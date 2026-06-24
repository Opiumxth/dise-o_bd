# Práctica — Semana 12: Integración y Repaso General

---

## Ejercicio 1 · De requisitos a E-R

**Enunciado:** Dado el siguiente caso de negocio, dibuja (o describe) el diagrama E-R completo.

> **Sistema de Biblioteca Universitaria**
>
> La biblioteca tiene socios (estudiantes y docentes). Cada socio tiene un código único, nombre y correo. Los estudiantes tienen carrera; los docentes tienen departamento.
>
> Los libros tienen ISBN (único), título y editorial. Un libro puede tener varios autores, y un autor puede escribir varios libros. De cada autor se registra código y nombre.
>
> Los socios pueden tomar libros prestados. Se registra la fecha de préstamo y la fecha de devolución. Un socio puede tener varios préstamos activos.

Identifica:
a) Entidades (fuertes y débiles si las hay)
b) Atributos y claves
c) Relaciones con cardinalidad y participación
d) Generalización/Especialización

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**Entidades:**
- SOCIO (#cod_socio, *nombre, *correo) — supertipo
- ESTUDIANTE (carrera) — subtipo de SOCIO
- DOCENTE (departamento) — subtipo de SOCIO
- LIBRO (#isbn, *titulo, *editorial)
- AUTOR (#cod_autor, *nombre)

**Generalización:** SOCIO → ESTUDIANTE, DOCENTE
- Restricciones: **Disjunta** (un socio no es estudiante y docente al mismo tiempo) + **Total** (todo socio debe ser uno u otro)

**Relaciones:**
- AUTOR ─── escribe ─── LIBRO: **M:N** (un autor escribe varios libros, un libro puede tener varios autores)
- SOCIO ─── toma_prestado ─── LIBRO: **M:N**, atributos: fecha_prestamo, fecha_devolucion

**No hay entidades débiles** en este caso (todos los identificadores son independientes).

</details>

---

## Ejercicio 2 · De E-R a esquema relacional

**Enunciado:** Transforma el diagrama del Ejercicio 1 a esquema relacional. Aplica las 7 reglas y escribe la notación formal.

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

Aplicando las reglas:

```
-- Regla 1: Entidades fuertes
SOCIO (cod_socio PK, nombre NOT NULL, correo UNIQUE)
LIBRO (isbn PK, titulo NOT NULL, editorial)
AUTOR (cod_autor PK, nombre NOT NULL)

-- Regla 7: Generalización (subtipos con PK=FK)
ESTUDIANTE (cod_socio PK FK→SOCIO, carrera)
DOCENTE (cod_socio PK FK→SOCIO, departamento)

-- Regla 5: Relación M:N AUTOR-LIBRO
ESCRIBE (cod_autor FK→AUTOR, isbn FK→LIBRO, PK(cod_autor, isbn))

-- Regla 5: Relación M:N SOCIO-LIBRO (préstamos)
PRESTAMO (cod_socio FK→SOCIO, isbn FK→LIBRO, fecha_prestamo,
          fecha_devolucion, PK(cod_socio, isbn, fecha_prestamo))
```

**Total: 7 tablas.**

**Nota:** En PRESTAMO, incluimos fecha_prestamo en la PK para permitir que el mismo socio tome prestado el mismo libro en diferentes fechas.

</details>

---

## Ejercicio 3 · De esquema relacional a SQL

**Enunciado:** Escribe TODOS los CREATE TABLE del Ejercicio 2 con restricciones completas.

```sql
-- Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

```sql
CREATE DATABASE Biblioteca;
USE Biblioteca;

-- 1. Entidades sin dependencias
CREATE TABLE Socio (
    cod_socio INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(100) NOT NULL,
    correo VARCHAR(100) UNIQUE NOT NULL
);

CREATE TABLE Libro (
    isbn VARCHAR(13) PRIMARY KEY,
    titulo VARCHAR(200) NOT NULL,
    editorial VARCHAR(100)
);

CREATE TABLE Autor (
    cod_autor INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(100) NOT NULL
);

-- 2. Subtipos (PK = FK al supertipo)
CREATE TABLE Estudiante (
    cod_socio INT PRIMARY KEY,
    carrera VARCHAR(100),
    CONSTRAINT fk_est_socio FOREIGN KEY (cod_socio)
        REFERENCES Socio(cod_socio) ON DELETE CASCADE
);

CREATE TABLE Docente (
    cod_socio INT PRIMARY KEY,
    departamento VARCHAR(100),
    CONSTRAINT fk_doc_socio FOREIGN KEY (cod_socio)
        REFERENCES Socio(cod_socio) ON DELETE CASCADE
);

-- 3. Tabla intermedia M:N (Autor-Libro)
CREATE TABLE Escribe (
    cod_autor INT,
    isbn VARCHAR(13),
    PRIMARY KEY (cod_autor, isbn),
    CONSTRAINT fk_escribe_autor FOREIGN KEY (cod_autor)
        REFERENCES Autor(cod_autor) ON DELETE CASCADE,
    CONSTRAINT fk_escribe_libro FOREIGN KEY (isbn)
        REFERENCES Libro(isbn) ON DELETE CASCADE
);

-- 4. Tabla intermedia M:N (Socio-Libro = Préstamo)
CREATE TABLE Prestamo (
    cod_socio INT,
    isbn VARCHAR(13),
    fecha_prestamo DATE NOT NULL,
    fecha_devolucion DATE,
    PRIMARY KEY (cod_socio, isbn, fecha_prestamo),
    CONSTRAINT fk_prestamo_socio FOREIGN KEY (cod_socio)
        REFERENCES Socio(cod_socio) ON DELETE RESTRICT,
    CONSTRAINT fk_prestamo_libro FOREIGN KEY (isbn)
        REFERENCES Libro(isbn) ON DELETE RESTRICT,
    CONSTRAINT chk_fechas CHECK (
        fecha_devolucion IS NULL OR fecha_devolucion >= fecha_prestamo
    )
);
```

</details>

---

## Ejercicio 4 · Consultas integradoras

**Enunciado:** Escribe las siguientes consultas sobre el esquema del Ejercicio 3:

a) Cantidad de préstamos activos (sin devolver) por socio. Solo mostrar socios con más de 2 préstamos activos.
b) Libros que nunca han sido prestados.
c) Autor que más libros ha escrito (nombre y cantidad).
d) Nombre y tipo (estudiante o docente) de todos los socios que tienen préstamos vencidos (fecha_devolucion NULL y fecha_prestamo anterior a hace 30 días).

```sql
-- Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

```sql
-- a) Préstamos activos por socio (más de 2)
SELECT s.nombre, COUNT(*) AS prestamos_activos
FROM Socio s
JOIN Prestamo p ON s.cod_socio = p.cod_socio
WHERE p.fecha_devolucion IS NULL
GROUP BY s.cod_socio, s.nombre
HAVING COUNT(*) > 2;

-- b) Libros nunca prestados
SELECT l.isbn, l.titulo
FROM Libro l
LEFT JOIN Prestamo p ON l.isbn = p.isbn
WHERE p.isbn IS NULL;

-- c) Autor que más libros ha escrito
SELECT a.nombre, COUNT(e.isbn) AS cantidad_libros
FROM Autor a
JOIN Escribe e ON a.cod_autor = e.cod_autor
GROUP BY a.cod_autor, a.nombre
ORDER BY cantidad_libros DESC
LIMIT 1;

-- d) Socios con préstamos vencidos + tipo
SELECT s.nombre,
    CASE
        WHEN e.cod_socio IS NOT NULL THEN 'Estudiante'
        WHEN d.cod_socio IS NOT NULL THEN 'Docente'
        ELSE 'Sin clasificar'
    END AS tipo_socio
FROM Socio s
JOIN Prestamo p ON s.cod_socio = p.cod_socio
LEFT JOIN Estudiante e ON s.cod_socio = e.cod_socio
LEFT JOIN Docente d ON s.cod_socio = d.cod_socio
WHERE p.fecha_devolucion IS NULL
AND p.fecha_prestamo < DATE_SUB(CURDATE(), INTERVAL 30 DAY);
```

</details>

---

## Ejercicio 5 · Normalización y validación final

**Enunciado:** Un compañero te muestra su diseño para el mismo sistema de biblioteca, pero en una sola tabla:

```
MEGA_TABLA (
    cod_socio, nombre_socio, correo, tipo_socio, carrera_o_depto,
    isbn, titulo, editorial,
    cod_autor, nombre_autor,
    fecha_prestamo, fecha_devolucion
)
```

a) Identifica TODAS las dependencias funcionales.
b) Identifica las anomalías que presenta este diseño (da ejemplos concretos).
c) Indica en qué FN se encuentra.
d) Normaliza hasta 3FN y compara con tu solución del Ejercicio 2.

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**a) Dependencias funcionales:**
```
cod_socio → nombre_socio, correo, tipo_socio, carrera_o_depto
isbn → titulo, editorial
cod_autor → nombre_autor
{cod_socio, isbn, fecha_prestamo} → fecha_devolucion
{cod_autor, isbn} → (relación de autoría)
```

**b) Anomalías:**

- **Inserción:** No puedo registrar un libro nuevo sin que tenga un préstamo (no puedo insertar un libro sin socio y fecha).
- **Actualización:** Si el socio "Ana" tiene 5 préstamos, su nombre aparece 5 veces. Si cambia de correo, debo actualizar 5 filas.
- **Borrado:** Si devuelvo el último libro de un autor, pierdo la información del autor (su código y nombre).
- **Redundancia:** El nombre del socio, título del libro, nombre del autor se repiten en cada fila.

**c) Forma normal:**
- 1FN: ✅ (valores atómicos — asumiendo que carrera_o_depto no mezcla tipos)
- 2FN: ❌ — Hay dependencias parciales si consideramos una PK compuesta
- **Está en 1FN** como máximo (probablemente ni siquiera, por mezclar carrera y departamento en un solo campo).

**d) Normalización → llega al mismo resultado del Ejercicio 2:**
```
SOCIO (cod_socio PK, nombre_socio, correo)
ESTUDIANTE (cod_socio PK FK, carrera)
DOCENTE (cod_socio PK FK, departamento)
LIBRO (isbn PK, titulo, editorial)
AUTOR (cod_autor PK, nombre_autor)
ESCRIBE (cod_autor FK, isbn FK, PK(cod_autor, isbn))
PRESTAMO (cod_socio FK, isbn FK, fecha_prestamo, fecha_devolucion, PK(cod_socio, isbn, fecha_prestamo))
```

**Comparación:** Coincide exactamente con la solución del Ejercicio 2. Esto demuestra que ya sea partiendo de un diagrama E-R o normalizando una tabla plana, se llega al mismo diseño óptimo.

</details>
