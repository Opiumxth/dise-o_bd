# Práctica — Semana 10: Modelado de Datos Físico

---

## Ejercicio 1 · Concepto básico

**Enunciado:** Para cada tipo de organización de archivos, indica si es eficiente (✅) o ineficiente (❌) para cada operación:

| Organización | Inserción | Búsqueda exacta | Búsqueda por rango | Eliminación |
|-------------|-----------|-----------------|--------------------|--------------------|
| Heap | | | | |
| Secuencial | | | | |
| Hash | | | | |
| B-tree | | | | |

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

| Organización | Inserción | Búsqueda exacta | Búsqueda por rango | Eliminación |
|-------------|-----------|-----------------|--------------------|--------------------|
| Heap | ✅ Rápida (al final) | ❌ Lenta (recorre todo) | ❌ Lenta | ❌ Lenta (buscar + borrar) |
| Secuencial | ❌ Lenta (reordenar) | ✅ Eficiente (binaria) | ✅ Eficiente (rangos contiguos) | ❌ Lenta (reordenar) |
| Hash | ✅ Rápida | ✅ Muy rápida O(1) | ❌ Ineficiente (no ordenado) | ✅ Rápida (buscar + borrar) |
| B-tree | ✅ Eficiente O(log n) | ✅ Eficiente O(log n) | ✅ Eficiente (hojas enlazadas) | ✅ Eficiente O(log n) |

**Conclusión:** B-tree es la estructura más versátil, por eso es la predeterminada en MySQL InnoDB.

</details>

---

## Ejercicio 2 · Aplicación directa

**Enunciado:** Dado el esquema del Lab5 SistemaVentas y las siguientes consultas frecuentes, ¿qué índices crearías? Justifica cada decisión.

```sql
-- Consulta 1: Buscar ventas por rango de fechas
SELECT * FROM Venta WHERE fecha BETWEEN '2026-06-01' AND '2026-06-30';

-- Consulta 2: Buscar clientes por email exacto
SELECT * FROM Cliente WHERE email = 'juan@correo.com';

-- Consulta 3: Reporte de ventas por vendedor
SELECT v.nombre, SUM(ve.monto_total)
FROM Vendedor v JOIN Venta ve ON v.id_vendedor = ve.id_vendedor
GROUP BY v.id_vendedor;

-- Consulta 4: Buscar productos por descripción (búsqueda parcial)
SELECT * FROM Producto WHERE descripcion LIKE '%Pizza%';
```

**Espacio para resolver:**

```sql
-- Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

```sql
-- Consulta 1: Búsqueda por rango de fechas → B-tree (soporta rangos)
CREATE INDEX idx_venta_fecha ON Venta(fecha);
-- Justificación: B-tree es eficiente para BETWEEN, >, <
-- Hash NO serviría aquí (solo búsqueda exacta)

-- Consulta 2: Búsqueda exacta por email
-- YA tiene índice: email es UNIQUE → MySQL crea un índice automáticamente
-- No necesita índice adicional

-- Consulta 3: JOIN por id_vendedor → índice en la FK
CREATE INDEX idx_venta_vendedor ON Venta(id_vendedor);
-- Justificación: Acelera el JOIN entre Vendedor y Venta
-- El id_vendedor de Vendedor ya tiene índice (es PK)

-- Consulta 4: Búsqueda con LIKE '%Pizza%'
-- ❌ Un índice B-tree normal NO ayuda con LIKE '%...%' (comodín al inicio)
-- Solo ayudaría si fuera LIKE 'Pizza%' (comodín solo al final)
-- Solución alternativa: índice FULLTEXT
CREATE FULLTEXT INDEX idx_producto_desc ON Producto(descripcion);
```

**Regla general:** Un índice B-tree ayuda con `LIKE 'abc%'` pero NO con `LIKE '%abc%'`. Para búsquedas con comodín al inicio, se necesita FULLTEXT.

</details>

---

## Ejercicio 3 · Caso típico de examen

**Enunciado:** Explica la diferencia entre índice **clustered** y **non-clustered**. Responde:

a) ¿Cuántos índices clustered puede tener una tabla? ¿Por qué?
b) ¿Y non-clustered?
c) En MySQL InnoDB, ¿la PK es clustered o non-clustered?
d) Si tengo una tabla con 1 millón de filas y quiero buscar por DNI (PK) vs. por nombre (sin índice), ¿cuál es más rápida y por qué?

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**a)** Una tabla puede tener **máximo 1** índice clustered. Porque en un índice clustered, **los datos físicos están ordenados** según el índice. Solo puedes ordenar los datos de una forma.

**b)** Puede tener **múltiples** índices non-clustered. Estos son estructuras separadas que **apuntan** a la ubicación de los datos, sin afectar el orden físico.

**c)** En MySQL InnoDB, la PK es **clustered** por defecto. Los datos de la tabla están físicamente ordenados por la PK.

**d)** Buscar por DNI (PK/clustered) es **mucho más rápida**:
- DNI (PK): El índice clustered apunta directamente al registro → O(log n) ≈ 20 accesos a disco para 1M filas
- Nombre (sin índice): Full Table Scan → hasta 1,000,000 accesos a disco

Con 1M de filas, la diferencia puede ser de milisegundos (PK) vs. segundos (sin índice).

</details>

---

## Ejercicio 4 · Caso intermedio

**Enunciado:** Estima el espacio de almacenamiento para la tabla ALUMNO del Lab5:

```sql
CREATE TABLE Alumno (
    id_alumno INT AUTO_INCREMENT,             -- 4 bytes
    nombre VARCHAR(50) NOT NULL,              -- promedio 20 bytes
    apellido VARCHAR(50) NOT NULL,            -- promedio 25 bytes
    correo_electronico VARCHAR(100) NOT NULL,  -- promedio 30 bytes
    creditos_disponibles INT DEFAULT 0,        -- 4 bytes
    PRIMARY KEY (id_alumno)
);
```

Asumiendo:
- 5,000 alumnos
- Overhead de InnoDB por fila: ~23 bytes
- Overhead del índice PK: ~15% adicional

Calcula:
a) Tamaño promedio de una fila
b) Tamaño total de datos
c) Tamaño total incluyendo índice PK

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**a) Tamaño promedio de una fila:**
```
id_alumno:          4 bytes
nombre:            20 bytes (promedio)
apellido:          25 bytes (promedio)
correo:            30 bytes (promedio)
creditos:           4 bytes
Overhead InnoDB:   23 bytes
─────────────────────────
Total:            106 bytes por fila
```

**b) Tamaño total de datos:**
```
5,000 filas × 106 bytes = 530,000 bytes ≈ 518 KB ≈ 0.51 MB
```

**c) Tamaño total incluyendo índice PK:**
```
Datos: 530,000 bytes
Índice PK (15%): 530,000 × 0.15 = 79,500 bytes
Total: 530,000 + 79,500 = 609,500 bytes ≈ 595 KB ≈ 0.58 MB
```

**Nota:** Esta es una estimación. El tamaño real depende de la fragmentación, el fill factor de InnoDB, y los índices adicionales (como el UNIQUE sobre correo_electronico).

</details>

---

## Ejercicio 5 · Caso integrador

**Enunciado:** Una empresa te consulta porque su consulta principal tarda 45 segundos en una tabla de 10 millones de filas:

```sql
SELECT c.nombre, SUM(v.monto)
FROM Cliente c
JOIN Venta v ON c.id_cliente = v.id_cliente
WHERE v.fecha BETWEEN '2026-01-01' AND '2026-06-30'
AND c.ciudad = 'Lima'
GROUP BY c.id_cliente, c.nombre
HAVING SUM(v.monto) > 1000
ORDER BY SUM(v.monto) DESC;
```

Propón al menos 3 optimizaciones usando los conceptos de esta semana. Justifica cada una.

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**Optimización 1: Índice compuesto en Venta**
```sql
CREATE INDEX idx_venta_fecha_cliente ON Venta(fecha, id_cliente);
```
Justificación: Cubre tanto el filtro WHERE (fecha) como el JOIN (id_cliente). Un índice compuesto es más eficiente que dos índices separados porque MySQL puede resolver ambas condiciones en una sola lectura del índice.

**Optimización 2: Índice en Cliente.ciudad**
```sql
CREATE INDEX idx_cliente_ciudad ON Cliente(ciudad);
```
Justificación: Filtra los clientes de Lima antes del JOIN, reduciendo el número de filas a procesar. Si hay muchas ciudades, la selectividad es alta y el índice es muy útil.

**Optimización 3: Desnormalización controlada (tabla resumen)**
```sql
CREATE TABLE Resumen_Ventas_Mensual (
    id_cliente INT,
    anio INT,
    mes INT,
    total_monto DECIMAL(12,2),
    PRIMARY KEY (id_cliente, anio, mes),
    FOREIGN KEY (id_cliente) REFERENCES Cliente(id_cliente)
);
```
Justificación: Pre-calcular los totales mensuales evita recorrer 10M de filas cada vez. La consulta se ejecuta sobre la tabla resumen (mucho más pequeña) en lugar de la tabla original. Requiere un proceso de actualización periódica (trigger o batch job).

**Optimización 4: Verificar con EXPLAIN**
```sql
EXPLAIN SELECT c.nombre, SUM(v.monto) ...
```
Justificación: Antes de crear índices, verificar qué está haciendo MySQL. EXPLAIN muestra si usa Full Table Scan, qué índices utiliza, y cuántas filas examina.

</details>
