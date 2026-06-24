# 🗂️ Cheatsheet — Diseño de Bases de Datos

## Referencia rápida para examen

---

## 1. Terminología Formal

| Informal | Formal (Modelo Relacional) |
|----------|---------------------------|
| Tabla | Relación |
| Fila / Registro | Tupla |
| Columna / Campo | Atributo |
| Tipo de dato | Dominio |
| # columnas | Grado |
| # filas | Cardinalidad |

---

## 2. Jerarquía de Claves

```
Superclave (cualquier conjunto que identifica unívocamente)
  └── Clave candidata (superclave MÍNIMA)
       └── Clave primaria (candidata ELEGIDA)
            ← Clave foránea (referencia PK de otra tabla)
```

- **PK:** Nunca NULL, identifica cada fila
- **FK:** Puede ser NULL (participación parcial)
- **UNIQUE:** Impone unicidad sin ser PK

---

## 3. Modelo E-R — Símbolos

| Componente | Representación |
|------------|----------------|
| Entidad fuerte | Rectángulo |
| Entidad débil | Doble rectángulo |
| Atributo | Óvalo |
| Atributo clave | Óvalo subrayado |
| Atributo multivaluado | Doble óvalo |
| Atributo derivado | Óvalo punteado |
| Atributo compuesto | Óvalo con sub-óvalos |
| Relación | Rombo |
| Relación identificadora | Doble rombo |
| Participación total | Doble línea (═══) |
| Participación parcial | Línea simple (───) |

---

## 4. Cardinalidad y Participación

| Notación (mín, máx) | Participación | Cardinalidad máx |
|---------------------|---------------|-------------------|
| (0, 1) | Parcial | Máximo 1 |
| (1, 1) | Total | Exactamente 1 |
| (0, N) | Parcial | Sin límite |
| (1, N) | Total | Al menos 1 |

---

## 5. Generalización/Especialización — 4 Combinaciones

| Combinación | Significado |
|-------------|-------------|
| **Total + Disjunto** | Exactamente 1 subtipo |
| **Total + Solapado** | Al menos 1, puede ser varios |
| **Parcial + Disjunto** | 0 o exactamente 1 subtipo |
| **Parcial + Solapado** | 0, 1 o varios subtipos |

---

## 6. Las 7 Reglas de Transformación E-R → Relacional

| # | Componente E-R | Resultado |
|---|----------------|-----------|
| 1 | Entidad fuerte | Tabla con PK |
| 2 | Entidad débil | Tabla con PK = PK_propietaria + discriminante + FK CASCADE |
| 3 | Relación 1:1 | FK (UNIQUE) en tabla con participación total |
| 4 | Relación 1:N | FK en el lado N |
| 5 | Relación M:N | Tabla intermedia con PK compuesta |
| 6 | Atributo multivaluado | Tabla separada con FK |
| 7 | Generalización | Supertipo + subtipos con PK=FK |

---

## 7. Restricciones del Modelo Relacional

| Restricción | Regla |
|-------------|-------|
| **Dominio** | Valores atómicos del tipo definido |
| **Clave** | No tuplas duplicadas |
| **Integridad de entidad** | PK ≠ NULL |
| **Integridad referencial** | FK → PK existente o NULL |

---

## 8. DDL — Sintaxis SQL

### CREATE TABLE
```sql
CREATE TABLE nombre (
    col1 TIPO [NOT NULL] [DEFAULT val] [UNIQUE] [CHECK (cond)],
    col2 TIPO,
    PRIMARY KEY (col1),
    CONSTRAINT nombre_fk FOREIGN KEY (col2) REFERENCES otra_tabla(pk_col)
        ON DELETE {CASCADE|SET NULL|RESTRICT} ON UPDATE {CASCADE|SET NULL|RESTRICT}
);
```

### ALTER TABLE
```sql
ALTER TABLE t ADD COLUMN col TIPO;        -- agregar
ALTER TABLE t MODIFY COLUMN col TIPO;     -- cambiar tipo
ALTER TABLE t DROP COLUMN col;            -- eliminar
ALTER TABLE t ADD CONSTRAINT nombre FK;   -- agregar restricción
```

### DROP TABLE
```sql
DROP TABLE nombre;  -- Orden: hijos → padres
```

---

## 9. DML — Sintaxis SQL

### INSERT
```sql
INSERT INTO tabla (col1, col2) VALUES (val1, val2);
```

### UPDATE
```sql
UPDATE tabla SET col1 = val1 WHERE condicion;  -- ¡SIN WHERE modifica TODO!
```

### DELETE
```sql
DELETE FROM tabla WHERE condicion;  -- ¡SIN WHERE elimina TODO!
```

### SELECT completo
```sql
SELECT [DISTINCT] columnas
FROM tabla(s)
[WHERE condicion]           -- filtra FILAS (antes de agrupar)
[GROUP BY col1, col2]       -- agrupa
[HAVING condicion_grupo]    -- filtra GRUPOS (después de agrupar)
[ORDER BY col [ASC|DESC]]
[LIMIT n];
```

### Orden de ejecución
```
FROM → WHERE → GROUP BY → funciones → HAVING → SELECT → ORDER BY
```

---

## 10. Funciones de Agregación

| Función | Descripción | NULLs |
|---------|-------------|-------|
| `COUNT(*)` | Todas las filas | Incluye |
| `COUNT(col)` | Valores no nulos | Ignora |
| `COUNT(DISTINCT col)` | Valores distintos | Ignora |
| `SUM(col)` | Suma | Ignora |
| `AVG(col)` | Promedio | Ignora |
| `MIN(col)` | Mínimo | Ignora |
| `MAX(col)` | Máximo | Ignora |

---

## 11. JOINs

| Tipo | Resultado |
|------|-----------|
| `INNER JOIN` | Solo coincidencias de ambas tablas |
| `LEFT JOIN` | Todas las de la izquierda + matches derecha (NULL si no) |
| `RIGHT JOIN` | Todas las de la derecha + matches izquierda (NULL si no) |
| `CROSS JOIN` | Producto cartesiano (todas × todas) |

---

## 12. Operadores de Comparación

| Operador | Uso |
|----------|-----|
| `BETWEEN a AND b` | Rango inclusivo |
| `IN (v1, v2, ...)` | Pertenencia a lista |
| `LIKE 'A%'` | Patrón (% = cualquier cadena, _ = 1 carácter) |
| `IS NULL` | Comprobación de nulo |
| `< ANY(sub)` | Menor que alguno (= < MAX) |
| `> ALL(sub)` | Mayor que todos (= > MAX) |

---

## 13. Álgebra Relacional — Equivalencias

| Operación | Símbolo | SQL |
|-----------|---------|-----|
| Selección | σ | WHERE |
| Proyección | π | SELECT DISTINCT |
| Unión | ∪ | UNION |
| Diferencia | − | EXCEPT / NOT IN |
| Producto cartesiano | × | CROSS JOIN |
| Renombramiento | ρ | AS |
| Join natural | ⋈ | JOIN ON |
| División | ÷ | NOT EXISTS + NOT IN |

---

## 14. Normalización — Formas Normales

| FN | Requisito | Elimina |
|----|-----------|---------|
| **1FN** | Valores atómicos | Multivaluados |
| **2FN** | 1FN + sin dep. parciales | Redundancia por PK compuesta |
| **3FN** | 2FN + sin dep. transitivas | Redundancia por atributos no-clave |
| **FNBC** | Todo determinante es superclave | Anomalías restantes |

### Tipos de dependencia funcional

| Tipo | Definición | Viola |
|------|------------|-------|
| **Completa** | Y depende de TODA la PK | — (válida) |
| **Parcial** | Y depende de PARTE de la PK | 2FN |
| **Transitiva** | X → Y → Z (Y no es clave) | 3FN |

---

## 15. Índices

| Tipo | Ventaja | Cuándo usar |
|------|---------|-------------|
| **B-tree** | Exacta + rangos | Por defecto, columnas en WHERE/JOIN |
| **Hash** | Exacta O(1) | Solo búsqueda exacta |
| **Clustered** | Datos ordenados | Solo 1 por tabla (PK en InnoDB) |
| **Non-clustered** | Apunta a datos | Varios por tabla |

### Crear/Eliminar
```sql
CREATE INDEX idx_nombre ON Tabla(columna);
CREATE UNIQUE INDEX idx_nombre ON Tabla(columna);
DROP INDEX idx_nombre ON Tabla;
SHOW INDEX FROM Tabla;
```

---

## 16. ON DELETE / ON UPDATE

| Opción | Comportamiento |
|--------|---------------|
| `CASCADE` | Borra/actualiza las hijas |
| `SET NULL` | FK de hijas = NULL |
| `RESTRICT` | Impide la operación (default) |
| `SET DEFAULT` | FK de hijas = valor default |

---

## 17. Tipos de Datos MySQL

| Tipo | Bytes | Uso |
|------|-------|-----|
| `INT` | 4 | IDs, cantidades |
| `DECIMAL(p,s)` | Variable | **Dinero** (nunca FLOAT) |
| `CHAR(n)` | n | Longitud fija (DNI, códigos) |
| `VARCHAR(n)` | Variable | Longitud variable (nombres) |
| `DATE` | 3 | Fechas (YYYY-MM-DD) |
| `DATETIME` | 8 | Fecha y hora |
| `TIMESTAMP` | 4 | Auto-actualizable |
| `BOOLEAN` | 1 | Verdadero/Falso |
| `TEXT` | Variable | Texto largo |

---

## 18. Fórmulas Útiles

```
Promedio Final = 0.3 × EP + 0.4 × EC + 0.3 × EF

Tamaño_tabla = número_filas × tamaño_promedio_fila
Costo búsqueda B-tree = O(log n)
Costo búsqueda Hash = O(1)
Costo Full Table Scan = O(n)
```

---

## 19. Personajes Históricos

| Persona | Aporte | Año |
|---------|--------|-----|
| **Edgar Codd** | Modelo relacional | 1970 |
| **Peter Chen** | Modelo E-R | 1975 |
| **Richard Barker** | Notación Barker (Oracle) | 1980s |
| **Charles Bachman** | Modelo en red | 1960s |
