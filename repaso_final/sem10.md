# Semana 10 — Modelado de Datos Físico

## Diseño de Bases de Datos · UNMSM 2026-I

---

# Objetivos

- Comprender qué es el diseño físico y su lugar en el ciclo de vida de la BD.
- Conocer los factores que influyen en el rendimiento físico.
- Entender los tipos de organización de archivos y acceso a datos.
- Dominar los conceptos de índices (primarios, secundarios, clustered, B-tree, hash).
- Aplicar estrategias de desnormalización cuando se justifica.
- Estimar el espacio de almacenamiento.

---

# Conceptos clave

| Concepto | Definición |
|----------|------------|
| **Diseño físico** | Proceso de definir CÓMO se almacenan los datos (archivos, índices, páginas de disco) |
| **Índice** | Estructura auxiliar que acelera el acceso a datos |
| **Almacenamiento** | Organización de datos en bloques/páginas de disco |
| **Desnormalización** | Romper deliberadamente las reglas de normalización para mejorar el rendimiento |

---

# Explicación detallada

## 1. ¿Qué es el diseño físico?

El diseño físico es la **última fase** del diseño de BD. Define CÓMO se almacenan los datos internamente.

```mermaid
flowchart LR
    A["Diseño conceptual<br/>(Modelo E-R)"] --> B["Diseño lógico<br/>(Modelo Relacional)"]
    B --> C["🎯 Diseño físico<br/>(Almacenamiento, Índices)"]
    style C fill:#ff6b6b,color:#fff
```

Mientras el diseño lógico se preocupa de **QUÉ** datos almacenar, el diseño físico se preocupa de **CÓMO** almacenarlos eficientemente:

| Aspecto | Diseño lógico | Diseño físico |
|---------|--------------|---------------|
| Pregunta | ¿Qué datos necesitamos? | ¿Cómo los almacenamos? |
| Resultado | Tablas, columnas, claves | Archivos, índices, bloques |
| Nivel ANSI/SPARC | Conceptual | Interno |
| Independiente de | Almacenamiento | No (depende del DBMS) |

## 2. Factores que influyen en el rendimiento

| Factor | Descripción | Impacto |
|--------|-------------|---------|
| **Volumen de datos** | Cantidad de registros y tamaño de cada uno | Más datos → más lento si no hay índices |
| **Patrones de acceso** | ¿Se lee más o se escribe más? ¿Qué consultas son frecuentes? | Determina qué índices crear |
| **Distribución de datos** | ¿Los datos están uniformemente distribuidos? | Afecta eficiencia de índices |
| **Concurrencia** | ¿Cuántos usuarios simultáneos? | Locks, bloqueos, colas |
| **Hardware** | Tipo de disco (HDD vs SSD), RAM, CPU | SSD >> HDD para acceso aleatorio |

## 3. Organización de archivos

Los datos se almacenan en **archivos** que contienen **registros**. Los archivos se organizan en **bloques/páginas** de disco.

### Tipos de organización

| Tipo | Descripción | Ventaja | Desventaja |
|------|-------------|---------|------------|
| **Heap (montón)** | Registros sin orden particular | Inserción rápida | Búsqueda lenta (recorre todo) |
| **Secuencial** | Registros ordenados por un campo | Búsqueda por rango eficiente | Inserción lenta (reordenar) |
| **Hash** | Registros ubicados según función hash | Búsqueda exacta muy rápida | No sirve para rangos |
| **Árbol (B-tree)** | Registros en estructura de árbol balanceado | Búsqueda y rangos eficientes | Overhead de mantenimiento |

## 4. Índices ⭐

Un **índice** es una estructura auxiliar que acelera el acceso a datos. Funciona como el índice de un libro — en lugar de leer todo el libro, vas directamente a la página correcta.

### Tipos de índices

| Tipo | Descripción |
|------|-------------|
| **Primario** | Creado sobre la clave primaria. Los datos están ordenados por esta clave |
| **Secundario** | Creado sobre cualquier otro atributo. Los datos NO están ordenados por esta clave |
| **Clustered** | Los datos físicos están ordenados según el índice (solo puede haber uno) |
| **Non-clustered** | El índice apunta a la ubicación de los datos (puede haber varios) |
| **Denso** | Tiene una entrada por cada registro |
| **Disperso** | Solo tiene entradas para algunos registros (bloques) |

### Estructura B-tree

El **B-tree** (árbol B) es la estructura de índice más utilizada en DBMS:

```mermaid
graph TD
    R["🔑 Raíz<br/>50"] --> L["🔑 Nodo<br/>20, 35"]
    R --> M["🔑 Nodo<br/>65, 80"]
    L --> L1["📄 1-19"]
    L --> L2["📄 20-34"]
    L --> L3["📄 35-49"]
    M --> M1["📄 50-64"]
    M --> M2["📄 65-79"]
    M --> M3["📄 80-99"]
```

**Propiedades del B-tree:**
- Balanceado (todas las hojas al mismo nivel)
- Eficiente para búsquedas exactas **y** por rango
- Costo: O(log n) para buscar, insertar, eliminar
- Usado por defecto en MySQL (InnoDB)

### Índice Hash

Usa una **función hash** para calcular la ubicación del registro:

```
ubicación = hash(clave) mod número_buckets
```

**Ventaja:** Búsqueda exacta en O(1)
**Desventaja:** No sirve para consultas por rango (BETWEEN, <, >)

### Crear índices en MySQL

```sql
-- Índice simple
CREATE INDEX idx_empleado_nombre ON Empleado(nombre);

-- Índice compuesto
CREATE INDEX idx_venta_fecha_cliente ON Venta(fecha, id_cliente);

-- Índice único
CREATE UNIQUE INDEX idx_alumno_correo ON Alumno(correo_electronico);

-- Ver índices de una tabla
SHOW INDEX FROM Empleado;

-- Eliminar índice
DROP INDEX idx_empleado_nombre ON Empleado;
```

### ¿Cuándo crear índices?

| ✅ Crear índice cuando | ❌ NO crear índice cuando |
|------------------------|--------------------------|
| La columna se usa frecuentemente en WHERE | La tabla tiene pocos registros |
| La columna se usa en JOIN | La columna se actualiza muy frecuentemente |
| La columna tiene alta selectividad (muchos valores distintos) | La columna tiene baja selectividad (pocos valores distintos, ej. sexo) |
| Las consultas son más frecuentes que las escrituras | La tabla se escribe mucho más de lo que se lee |

## 5. Estimación de espacio de almacenamiento

Para estimar el espacio necesario:

```
Tamaño_tabla = número_de_filas × tamaño_promedio_de_fila

Tamaño_fila = Σ tamaño_de_cada_columna + overhead_del_DBMS
```

**Ejemplo:**
```
EMPLEADO: 10,000 filas
- dni CHAR(8) = 8 bytes
- nombre VARCHAR(50) ≈ 25 bytes promedio
- salario DECIMAL(10,2) = 5 bytes
- Overhead InnoDB ≈ 20 bytes

Tamaño_fila ≈ 8 + 25 + 5 + 20 = 58 bytes
Tamaño_tabla ≈ 10,000 × 58 = 580,000 bytes ≈ 566 KB
```

## 6. Desnormalización controlada

A veces, un diseño perfectamente normalizado es **demasiado lento** para ciertas consultas porque requiere muchos JOINs. La **desnormalización** rompe deliberadamente la normalización para mejorar el rendimiento:

| Técnica | Descripción | Riesgo |
|---------|-------------|--------|
| **Columna redundante** | Copiar un dato de otra tabla para evitar JOIN | Inconsistencia si no se mantiene sincronizado |
| **Tabla resumen** | Pre-calcular agregaciones (totales, promedios) | Datos desactualizados |
| **Fusionar tablas** | Unir dos tablas 1:1 en una sola | Valores NULL si participación parcial |

> **Regla:** Solo desnormaliza cuando tienes **evidencia** de que la normalización causa problemas de rendimiento, y documenta cada decisión.

---

# Ejemplos

### Ejemplo 1: Índice sobre Lab5 SistemaVentas

```sql
-- Consulta frecuente: buscar ventas por fecha
SELECT * FROM Venta WHERE fecha BETWEEN '2026-05-20' AND '2026-05-25';

-- Sin índice: MySQL recorre TODAS las filas (Full Table Scan)
-- Con índice: MySQL usa el índice para ir directamente a las fechas

CREATE INDEX idx_venta_fecha ON Venta(fecha);

-- Ahora la consulta es mucho más rápida
-- EXPLAIN muestra que usa el índice:
EXPLAIN SELECT * FROM Venta WHERE fecha BETWEEN '2026-05-20' AND '2026-05-25';
```

### Ejemplo 2: Cuándo NO crear índice

```sql
-- La tabla Tienda del Lab5 tiene solo 10 registros
-- Un índice aquí NO mejora el rendimiento
-- De hecho, lo empeora porque añade overhead de mantenimiento

-- ❌ Innecesario:
CREATE INDEX idx_tienda_nombre ON Tienda(nombre);

-- El Full Table Scan de 10 filas es más rápido que usar un índice
```

---

# Aplicación en el proyecto

En la presentación final del proyecto:

1. **Identifica las consultas más frecuentes** de tu sistema
2. **Crea índices** sobre las columnas usadas en WHERE y JOIN
3. **Justifica** cada índice (qué consulta mejora y por qué)
4. **Estima** el espacio de almacenamiento de las tablas principales

---

# Casos típicos de examen

1. **¿Cuáles son los tipos de organización de archivos? Explique cada uno.**
2. **¿Qué es un índice y para qué sirve? ¿Cuándo conviene crear uno?**
3. **Explique la diferencia entre índice clustered y non-clustered.**
4. **¿Qué es la desnormalización? ¿Cuándo se justifica?**
5. **Dado un esquema y un conjunto de consultas frecuentes, proponga qué índices crear.**

---

# Errores frecuentes

| Error | Corrección |
|-------|------------|
| Crear índices en todas las columnas | Solo crear índices donde haya beneficio real |
| Usar índice hash para consultas con BETWEEN | Hash solo sirve para búsqueda exacta; usa B-tree |
| Desnormalizar sin justificación | Solo desnormaliza con evidencia de problemas de rendimiento |
| No considerar el costo de mantenimiento del índice | Los índices se actualizan con cada INSERT/UPDATE/DELETE |
| Confundir diseño físico con diseño lógico | Físico = almacenamiento; Lógico = estructura de tablas |

---

# Preguntas de recuperación activa

1. **Explica con tus palabras** por qué un índice B-tree es preferible a un índice hash para consultas con rangos.

2. **¿Qué diferencia existe entre** un índice clustered y un non-clustered? ¿Por qué solo puede haber un clustered?

3. **¿Cómo resolverías** un problema donde una consulta con JOIN de 4 tablas tarda demasiado?

4. **¿Por qué ocurre** que agregar más índices puede hacer que los INSERTs sean más lentos?

5. **¿Cuándo se justifica** desnormalizar una tabla que ya está en 3FN? ¿Qué evidencia necesitarías para tomar esa decisión y qué riesgos asumes al hacerlo?

---

# Autoevaluación

- [ ] ¿Puedo explicar los tipos de organización de archivos?
- [ ] ¿Sé cuándo crear y cuándo NO crear un índice?
- [ ] ¿Entiendo la estructura de un B-tree?
- [ ] ¿Puedo justificar una decisión de desnormalización?
- [ ] ¿Qué conceptos sigo confundiendo?
- [ ] ¿Qué debo volver a revisar?

---

# Resumen de una página

El **diseño físico** define CÓMO se almacenan los datos. Se ubica en el nivel interno de la arquitectura ANSI/SPARC y depende del DBMS utilizado.

Los datos se organizan en archivos con 4 tipos de organización: **heap** (sin orden, inserción rápida), **secuencial** (ordenado, rangos eficientes), **hash** (búsqueda exacta O(1)) y **B-tree** (búsqueda y rangos eficientes, O(log n)).

Los **índices** son estructuras auxiliares que aceleran consultas. Tipos: primario/secundario, clustered/non-clustered, denso/disperso. El **B-tree** es el más usado (por defecto en MySQL/InnoDB). El **hash** es rápido para búsqueda exacta pero no sirve para rangos.

Crea índices en columnas usadas frecuentemente en WHERE y JOIN, con alta selectividad, y donde las lecturas superan las escrituras. No crear índices en tablas pequeñas ni en columnas con baja selectividad.

La **desnormalización** rompe deliberadamente la normalización para mejorar rendimiento (columnas redundantes, tablas resumen, fusión de tablas). Solo se justifica con **evidencia** de problemas de rendimiento.

Para estimar espacio: Tamaño = filas × tamaño_promedio_fila. Incluir overhead del DBMS.
