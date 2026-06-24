# Práctica — Semana 05: Modelo Relacional

---

## Ejercicio 1 · Concepto básico

**Enunciado:** Dada la relación PELICULA con los siguientes atributos, identifica:

```
PELICULA (codigo, titulo, director, anio, genero, pais, duracion_min)
```

a) El grado de la relación.
b) Al menos 3 superclaves.
c) Todas las claves candidatas (asume que el título puede repetirse si son de diferente año, y que un director puede tener varias películas).
d) Elige una clave primaria y justifica tu elección.

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

a) **Grado = 7** (tiene 7 atributos).

b) **Superclaves** (cualquier conjunto que identifica unívocamente):
- {codigo}
- {codigo, titulo}
- {codigo, director, anio}
- {titulo, anio} (asumiendo que no hay dos películas con mismo título y año)
- {codigo, titulo, director, anio, genero, pais, duracion_min} (todos los atributos)

c) **Claves candidatas** (superclaves mínimas):
- {codigo} — un solo atributo, es mínima
- {titulo, anio} — si asumimos que no hay dos películas con mismo título y año, esta es mínima

d) **Clave primaria elegida: {codigo}**

Justificación: Es un identificador artificial, estable (no cambia), y simple (un solo atributo). {titulo, anio} sería más "natural" pero tiene problemas: los títulos pueden cambiar, ser muy largos, y la combinación es más compleja.

</details>

---

## Ejercicio 2 · Aplicación directa

**Enunciado:** Dado el siguiente esquema relacional, identifica TODAS las violaciones de restricciones en cada operación:

```
DEPARTAMENTO (num_dep PK, nombre, presupuesto)
EMPLEADO (cod_emp PK, nombre NOT NULL, salario DECIMAL CHECK(salario>0), num_dep FK→DEPARTAMENTO)
```

Datos existentes:
- DEPARTAMENTO: (1, 'Ventas', 50000), (2, 'TI', 80000)
- EMPLEADO: (100, 'Ana', 3000, 1), (101, 'Bob', 4000, 2)

| Operación | ¿Viola alguna restricción? | ¿Cuál? |
|-----------|---------------------------|--------|
| a) INSERT INTO EMPLEADO VALUES (102, 'Carlos', 2500, 1) | | |
| b) INSERT INTO EMPLEADO VALUES (100, 'Diana', 3500, 2) | | |
| c) INSERT INTO EMPLEADO VALUES (103, NULL, 3000, 1) | | |
| d) INSERT INTO EMPLEADO VALUES (104, 'Elena', -500, 1) | | |
| e) INSERT INTO EMPLEADO VALUES (105, 'Frank', 3000, 5) | | |
| f) INSERT INTO EMPLEADO VALUES (106, 'Gina', 2800, NULL) | | |
| g) DELETE FROM DEPARTAMENTO WHERE num_dep = 1 | | |

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

| Operación | ¿Viola? | Restricción violada | Explicación |
|-----------|---------|---------------------|-------------|
| a) (102, 'Carlos', 2500, 1) | **No** | — | Todos los valores son válidos |
| b) (100, 'Diana', 3500, 2) | **Sí** | **Clave** | cod_emp=100 ya existe (Ana) |
| c) (103, NULL, 3000, 1) | **Sí** | **NOT NULL** | nombre tiene restricción NOT NULL |
| d) (104, 'Elena', -500, 1) | **Sí** | **Dominio/CHECK** | salario debe ser > 0 |
| e) (105, 'Frank', 3000, 5) | **Sí** | **Integridad referencial** | num_dep=5 no existe en DEPARTAMENTO |
| f) (106, 'Gina', 2800, NULL) | **No** | — | FK puede ser NULL (participación parcial) |
| g) DELETE DEPARTAMENTO 1 | **Sí** | **Integridad referencial** | Ana (cod_emp=100) referencia num_dep=1 → RESTRICT por defecto |

**Nota sobre f):** La FK num_dep no tiene restricción NOT NULL, por lo que puede ser NULL. Gina sería una empleada sin departamento asignado (participación parcial).

</details>

---

## Ejercicio 3 · Caso típico de examen

**Enunciado:** Explica con un ejemplo concreto la diferencia entre **integridad de entidad** e **integridad referencial**. Usa el esquema del Lab5 (SistemaUniversidad) para tus ejemplos.

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**Integridad de entidad:**
> "La clave primaria NUNCA puede ser NULL"

Ejemplo con Lab5:
```sql
-- ❌ Viola integridad de entidad:
INSERT INTO Profesor (id_profesor, nombre, apellido) VALUES (NULL, 'Test', 'Prof');
-- id_profesor es PK, no puede ser NULL
```

Justificación: Si la PK fuera NULL, no podríamos identificar unívocamente esa tupla. ¿Cómo referenciamos a un profesor con id NULL?

**Integridad referencial:**
> "Toda FK debe referirse a una tupla EXISTENTE en la tabla referenciada, o ser NULL"

Ejemplo con Lab5:
```sql
-- ❌ Viola integridad referencial:
INSERT INTO Matricula (estudiante, curso) VALUES (1, 999);
-- curso=999 no existe en la tabla Curso

-- ✅ FK puede ser NULL si la columna lo permite:
INSERT INTO Curso (nombre_curso, creditos, docente) VALUES ('Nuevo', 3, NULL);
-- docente=NULL es válido (el curso no tiene profesor asignado aún)
```

**Diferencia clave:** La integridad de entidad se refiere a la PK (nunca NULL); la integridad referencial se refiere a las FK (deben apuntar a PK existente o ser NULL).

</details>

---

## Ejercicio 4 · Caso intermedio

**Enunciado:** Escribe el esquema relacional completo (con notación formal) para el siguiente sistema. Indica PK, FK y qué restricciones de integridad se cumplen.

> "Una editorial publica libros. Cada libro tiene un ISBN único, título y precio. Cada editorial tiene un código único y un nombre. Un libro es publicado por exactamente una editorial. Una editorial puede publicar muchos libros. Cada libro puede tener uno o más autores, y cada autor puede escribir varios libros. De cada autor se registra un código único y nombre."

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

```
EDITORIAL (cod_editorial PK, nombre NOT NULL)
AUTOR (cod_autor PK, nombre NOT NULL)
LIBRO (isbn PK, titulo NOT NULL, precio DECIMAL CHECK(precio>0), cod_editorial FK→EDITORIAL NOT NULL)
ESCRIBE (cod_autor FK→AUTOR, isbn FK→LIBRO, PK(cod_autor, isbn))
```

**Restricciones de integridad:**

| Restricción | Dónde se aplica |
|-------------|----------------|
| Dominio | precio es DECIMAL y debe ser > 0 |
| Clave | isbn es PK en LIBRO; cod_editorial PK en EDITORIAL; cod_autor PK en AUTOR; (cod_autor, isbn) PK en ESCRIBE |
| Integridad de entidad | Ninguna PK puede ser NULL |
| Integridad referencial | LIBRO.cod_editorial → EDITORIAL.cod_editorial; ESCRIBE.cod_autor → AUTOR.cod_autor; ESCRIBE.isbn → LIBRO.isbn |

**Decisiones de diseño:**
- Relación EDITORIAL-LIBRO es 1:N → FK `cod_editorial` va en LIBRO (lado N)
- Relación AUTOR-LIBRO es M:N → tabla intermedia ESCRIBE con PK compuesta
- `cod_editorial` en LIBRO es NOT NULL porque "un libro es publicado por exactamente una editorial" (participación total)

</details>

---

## Ejercicio 5 · Caso integrador

**Enunciado:** Dado el esquema del Lab5 SistemaVentas:

```
TIENDA (id_tienda PK, nombre, ubicacion)
CLIENTE (id_cliente PK, nombre, email UK, telefono)
PRODUCTO (id_producto PK, descripcion, precio)
VENDEDOR (id_vendedor PK, nombre, puesto, id_tienda FK→TIENDA NOT NULL)
VENTA (id_venta PK, fecha, monto_total, id_vendedor FK→VENDEDOR, id_cliente FK→CLIENTE)
LINEA_VENTA (id_linea PK, cantidad, precio_unitario, id_venta FK→VENTA, id_producto FK→PRODUCTO)
```

a) ¿Cuántas claves candidatas tiene CLIENTE? Nómbralas.
b) Si elimino la tienda con id_tienda=3 y hay vendedores asignados a esa tienda, ¿qué sucede? (Asume RESTRICT por defecto)
c) ¿Por qué LINEA_VENTA tiene su propia PK (id_linea) en vez de usar (id_venta, id_producto) como PK compuesta?
d) Identifica todas las relaciones 1:N y M:N del esquema.

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**a) Claves candidatas de CLIENTE:**
- {id_cliente} — PK elegida
- {email} — marcado como UNIQUE, por lo tanto es otra clave candidata

Total: **2 claves candidatas**.

**b) Eliminar tienda con id_tienda=3:**
La operación **fallará** (será rechazada) porque hay vendedores con FK id_tienda=3. La restricción por defecto es RESTRICT, que impide borrar si hay filas hijas referenciando.

**c) ¿Por qué id_linea como PK en vez de (id_venta, id_producto)?**
Porque un mismo producto puede aparecer **más de una vez** en la misma venta (por ejemplo, si se agrega en dos momentos diferentes o con diferentes descuentos). Si la PK fuera (id_venta, id_producto), solo se podría tener una línea de cada producto por venta. Con id_linea como PK independiente, se permite flexibilidad.

**d) Relaciones del esquema:**

| Relación | Tipo | Justificación |
|----------|------|---------------|
| TIENDA → VENDEDOR | **1:N** | Una tienda tiene muchos vendedores, un vendedor pertenece a una tienda |
| VENDEDOR → VENTA | **1:N** | Un vendedor realiza muchas ventas |
| CLIENTE → VENTA | **1:N** | Un cliente tiene muchas ventas |
| VENTA → LINEA_VENTA | **1:N** | Una venta tiene muchas líneas |
| PRODUCTO → LINEA_VENTA | **1:N** | Un producto aparece en muchas líneas |
| VENTA-PRODUCTO (a través de LINEA_VENTA) | **M:N** | Muchos productos en muchas ventas (LINEA_VENTA es la tabla intermedia) |

</details>
