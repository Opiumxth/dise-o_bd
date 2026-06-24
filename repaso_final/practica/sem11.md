# Práctica — Semana 11: Normalización

---

## Ejercicio 1 · Concepto básico

**Enunciado:** Identifica TODAS las dependencias funcionales en la siguiente tabla e indica si es 1FN, 2FN, 3FN o ninguna.

```
FACTURA (num_factura, fecha, cod_cliente, nombre_cliente, telefono_cliente,
         cod_producto, nombre_producto, cantidad, precio_unitario)
PK = (num_factura, cod_producto)
```

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**Dependencias funcionales:**

| DF | Tipo |
|----|------|
| num_factura → fecha, cod_cliente, nombre_cliente, telefono_cliente | **Parcial** (depende de parte de la PK) |
| cod_cliente → nombre_cliente, telefono_cliente | **Transitiva** (a través de cod_cliente, que no es clave) |
| cod_producto → nombre_producto, precio_unitario | **Parcial** (depende de parte de la PK) |
| {num_factura, cod_producto} → cantidad | **Completa** (depende de toda la PK) |

**¿En qué FN está?**
- ✅ **1FN**: Sí — todos los valores son atómicos.
- ❌ **2FN**: No — hay dependencias parciales (nombre_cliente depende solo de num_factura, no de toda la PK).
- ❌ **3FN**: No — hay dependencias transitivas (nombre_cliente depende de cod_cliente, que no es clave).

**Conclusión:** La tabla está en 1FN pero **NO en 2FN** (por las dependencias parciales).

</details>

---

## Ejercicio 2 · Aplicación directa

**Enunciado:** Normaliza la tabla del Ejercicio 1 hasta 3FN. Muestra cada paso:

**Paso 1 (2FN):** Eliminar dependencias parciales.
**Paso 2 (3FN):** Eliminar dependencias transitivas.

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

### Paso 1: De 1FN a 2FN (eliminar dependencias parciales)

Separamos los atributos que dependen de solo una parte de la PK:

```
FACTURA_CAB (num_factura PK, fecha, cod_cliente, nombre_cliente, telefono_cliente)
PRODUCTO (cod_producto PK, nombre_producto, precio_unitario)
FACTURA_DET (num_factura FK, cod_producto FK, cantidad, PK(num_factura, cod_producto))
```

✅ Ahora está en 2FN: todos los atributos no-clave dependen de TODA la PK de su tabla.

### Paso 2: De 2FN a 3FN (eliminar dependencias transitivas)

En FACTURA_CAB: `num_factura → cod_cliente → nombre_cliente, telefono_cliente`

nombre_cliente y telefono_cliente dependen de cod_cliente (no clave) → dependencia transitiva.

```
FACTURA (num_factura PK, fecha, cod_cliente FK)
CLIENTE (cod_cliente PK, nombre_cliente, telefono_cliente)
PRODUCTO (cod_producto PK, nombre_producto, precio_unitario)
FACTURA_DET (num_factura FK, cod_producto FK, cantidad, PK(num_factura, cod_producto))
```

✅ Ahora está en **3FN**: sin dependencias parciales ni transitivas.

**Resultado final: 4 tablas en 3FN.**

</details>

---

## Ejercicio 3 · Caso típico de examen

**Enunciado:** Determina en qué forma normal se encuentra cada tabla. Si no está en 3FN, indica qué dependencia la viola.

**Tabla A:**
```
EMPLEADO (cod_emp PK, nombre, cod_dep, nombre_dep, salario)
DF: cod_emp → nombre, cod_dep, salario
    cod_dep → nombre_dep
```

**Tabla B:**
```
INSCRIPCION (id_alumno PK, id_curso PK, nota, nombre_alumno)
DF: {id_alumno, id_curso} → nota
    id_alumno → nombre_alumno
```

**Tabla C:**
```
ALUMNO (id_alumno PK, nombre, correo)
DF: id_alumno → nombre, correo
```

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**Tabla A: EMPLEADO**
- 1FN: ✅ Valores atómicos
- 2FN: ✅ PK simple → no puede haber dependencias parciales
- 3FN: ❌ **Dependencia transitiva**: `cod_emp → cod_dep → nombre_dep`
- **Está en 2FN**, no en 3FN.
- Violación: `nombre_dep` depende de `cod_dep` (no clave).

**Tabla B: INSCRIPCION**
- 1FN: ✅ Valores atómicos
- 2FN: ❌ **Dependencia parcial**: `id_alumno → nombre_alumno` (depende de solo parte de la PK)
- **Está en 1FN**, no en 2FN.

**Tabla C: ALUMNO**
- 1FN: ✅ Valores atómicos
- 2FN: ✅ PK simple, no hay dependencias parciales
- 3FN: ✅ No hay dependencias transitivas (todos dependen directamente de id_alumno)
- **Está en 3FN** ✅

</details>

---

## Ejercicio 4 · Caso intermedio

**Enunciado:** Normaliza la siguiente tabla hasta 3FN. Muestra las dependencias funcionales y cada paso.

```
RESERVA_HOTEL (
    num_reserva, fecha_reserva,
    cod_cliente, nombre_cliente, ciudad_cliente,
    cod_hotel, nombre_hotel, estrellas_hotel,
    cod_habitacion, tipo_habitacion, precio_noche,
    fecha_checkin, fecha_checkout
)
PK = (num_reserva)
```

Asume las siguientes DF:
```
num_reserva → fecha_reserva, cod_cliente, cod_hotel, cod_habitacion, fecha_checkin, fecha_checkout
cod_cliente → nombre_cliente, ciudad_cliente
cod_hotel → nombre_hotel, estrellas_hotel
{cod_hotel, cod_habitacion} → tipo_habitacion, precio_noche
```

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**Análisis:**
- PK simple (num_reserva) → automáticamente en 2FN (no hay dependencias parciales)
- Pero hay dependencias **transitivas**:
  - num_reserva → cod_cliente → nombre_cliente, ciudad_cliente
  - num_reserva → cod_hotel → nombre_hotel, estrellas_hotel
  - num_reserva → {cod_hotel, cod_habitacion} → tipo_habitacion, precio_noche

**Normalización a 3FN:**

```
RESERVA (num_reserva PK, fecha_reserva, cod_cliente FK, cod_hotel FK, cod_habitacion, fecha_checkin, fecha_checkout)

CLIENTE (cod_cliente PK, nombre_cliente, ciudad_cliente)

HOTEL (cod_hotel PK, nombre_hotel, estrellas_hotel)

HABITACION (cod_hotel FK PK, cod_habitacion PK, tipo_habitacion, precio_noche)
```

**Verificación:**
- Cada tabla tiene valores atómicos (1FN ✅)
- No hay dependencias parciales (2FN ✅ — solo HABITACION tiene PK compuesta, y tipo/precio dependen de toda la PK)
- No hay dependencias transitivas (3FN ✅ — cada atributo no-clave depende solo de la PK)

**SQL:**
```sql
CREATE TABLE Cliente (
    cod_cliente INT PRIMARY KEY,
    nombre_cliente VARCHAR(100) NOT NULL,
    ciudad_cliente VARCHAR(50)
);

CREATE TABLE Hotel (
    cod_hotel INT PRIMARY KEY,
    nombre_hotel VARCHAR(100) NOT NULL,
    estrellas_hotel INT CHECK (estrellas_hotel BETWEEN 1 AND 5)
);

CREATE TABLE Habitacion (
    cod_hotel INT,
    cod_habitacion INT,
    tipo_habitacion VARCHAR(30),
    precio_noche DECIMAL(8,2) CHECK (precio_noche > 0),
    PRIMARY KEY (cod_hotel, cod_habitacion),
    FOREIGN KEY (cod_hotel) REFERENCES Hotel(cod_hotel)
);

CREATE TABLE Reserva (
    num_reserva INT PRIMARY KEY,
    fecha_reserva DATE NOT NULL,
    cod_cliente INT NOT NULL,
    cod_hotel INT NOT NULL,
    cod_habitacion INT NOT NULL,
    fecha_checkin DATE,
    fecha_checkout DATE,
    FOREIGN KEY (cod_cliente) REFERENCES Cliente(cod_cliente),
    FOREIGN KEY (cod_hotel, cod_habitacion)
        REFERENCES Habitacion(cod_hotel, cod_habitacion)
);
```

</details>

---

## Ejercicio 5 · Caso integrador

**Enunciado:** La siguiente tabla registra las notas de un sistema académico:

```
NOTA (cod_alumno, nombre_alumno, correo_alumno,
      cod_curso, nombre_curso, creditos_curso,
      cod_profesor, nombre_profesor,
      nota_parcial, nota_final, promedio)
PK = (cod_alumno, cod_curso)
```

DF:
```
cod_alumno → nombre_alumno, correo_alumno
cod_curso → nombre_curso, creditos_curso, cod_profesor, nombre_profesor
cod_profesor → nombre_profesor
{cod_alumno, cod_curso} → nota_parcial, nota_final, promedio
```

a) ¿En qué FN está actualmente?
b) Normaliza hasta 3FN paso a paso.
c) ¿El atributo `promedio` presenta algún problema especial? ¿Qué recomendarías?
d) Escribe el esquema final en notación formal.

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**a) ¿En qué FN está?**
- 1FN: ✅ Valores atómicos
- 2FN: ❌ Dependencias parciales:
  - `cod_alumno → nombre_alumno, correo_alumno` (parte de la PK)
  - `cod_curso → nombre_curso, creditos_curso, cod_profesor, nombre_profesor` (parte de la PK)
- **Está en 1FN**, no en 2FN.

**b) Normalización:**

**Paso 1: 1FN → 2FN** (eliminar dependencias parciales)

```
ALUMNO (cod_alumno PK, nombre_alumno, correo_alumno)
CURSO (cod_curso PK, nombre_curso, creditos_curso, cod_profesor, nombre_profesor)
NOTA (cod_alumno FK, cod_curso FK, nota_parcial, nota_final, promedio,
      PK(cod_alumno, cod_curso))
```

**Paso 2: 2FN → 3FN** (eliminar dependencias transitivas)

En CURSO: `cod_curso → cod_profesor → nombre_profesor` (transitiva)

```
ALUMNO (cod_alumno PK, nombre_alumno, correo_alumno)
PROFESOR (cod_profesor PK, nombre_profesor)
CURSO (cod_curso PK, nombre_curso, creditos_curso, cod_profesor FK)
NOTA (cod_alumno FK, cod_curso FK, nota_parcial, nota_final, promedio,
      PK(cod_alumno, cod_curso))
```

**c) Problema con `promedio`:**
El `promedio` es un **atributo derivado** — se calcula a partir de nota_parcial y nota_final (ej. `promedio = 0.3*nota_parcial + 0.7*nota_final`).

Recomendación: **No almacenarlo** como columna. Calcularlo dinámicamente con SQL:
```sql
SELECT cod_alumno, cod_curso,
       nota_parcial, nota_final,
       (0.3 * nota_parcial + 0.7 * nota_final) AS promedio
FROM Nota;
```

Almacenar un valor derivado introduce riesgo de inconsistencia si se actualiza una nota sin recalcular el promedio.

**d) Esquema final:**
```
ALUMNO (cod_alumno PK, nombre_alumno NOT NULL, correo_alumno UNIQUE)
PROFESOR (cod_profesor PK, nombre_profesor NOT NULL)
CURSO (cod_curso PK, nombre_curso NOT NULL, creditos_curso, cod_profesor FK→PROFESOR)
NOTA (cod_alumno FK→ALUMNO, cod_curso FK→CURSO, nota_parcial, nota_final,
      PK(cod_alumno, cod_curso))
```

4 tablas en 3FN, sin atributo derivado almacenado.

</details>
