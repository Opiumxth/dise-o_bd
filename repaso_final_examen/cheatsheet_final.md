# 🗂️ Cheatsheet Final — Semanas 09-13

## Repaso de 15 minutos antes del examen

> Solo tablas, reglas rápidas y sintaxis. Para explicaciones ve a `sem09.md` – `sem13.md`.

---

## 1. Las 7 Reglas de Transformación E-R → Relacional (Sem 09)

| # | Componente E-R | Resultado | Detalle |
|---|-----------------|-----------|---------|
| 1 | Entidad fuerte | Tabla con PK | Atributos → columnas |
| 2 | Entidad débil | Tabla con PK compuesta | PK = PK propietaria + discriminante; FK `ON DELETE CASCADE` |
| 3 | Relación 1:1 | FK en cualquiera | Preferir el de participación total + `UNIQUE` |
| 4 | Relación 1:N | **FK en el lado N** | La más evaluada |
| 5 | Relación M:N | Tabla intermedia | PK compuesta = 2 FK (+ atributos de la relación) |
| 6 | Atributo multivaluado | Tabla separada | FK a la entidad original |
| 7 | Generalización | Supertipo + subtipos | PK del subtipo = FK al supertipo |

**Notación Barker:** `#` = PK · `*` = obligatorio (NOT NULL) · `○` = opcional · pata de gallo = "muchos" · línea sólida = obligatorio · línea punteada = opcional.

---

## 2. Jerarquía de claves y restricciones (base para todo lo demás)

```
Superclave ⊇ Clave candidata (mínima) ⊇ Clave primaria (elegida)
```

| Restricción | Regla |
|-------------|-------|
| Integridad de entidad | PK nunca NULL |
| Integridad referencial | FK → PK existente, o NULL (si participación parcial) |

---

## 3. Normalización — Formas Normales (Sem 11)

| FN | Requisito | Elimina | ¿Cuándo es relevante? |
|----|-----------|---------|-------------------------|
| **1FN** | Valores atómicos | Multivaluados/compuestos | Siempre |
| **2FN** | 1FN + sin dep. parciales | Redundancia por PK compuesta | Solo si la PK es compuesta |
| **3FN** | 2FN + sin dep. transitivas | Redundancia por atributo no-clave | Siempre |
| **FNBC** | Todo determinante es superclave | Anomalías restantes | Claves candidatas superpuestas |

| Tipo de DF | Definición | Viola |
|------------|------------|-------|
| Completa | Y depende de TODA la PK | (válida) |
| Parcial | Y depende de PARTE de la PK | 2FN |
| Transitiva | X → Y → Z (Y no es clave) | 3FN |

**Proceso:** identificar DF → verificar 1FN → 2FN → 3FN → descomponer preservando información y DF.

---

## 4. Modelado Físico — Índices y Almacenamiento (Sem 10)

| Organización de archivo | Ventaja | Desventaja |
|--------------------------|---------|------------|
| Heap | Inserción rápida | Búsqueda lenta |
| Secuencial | Rangos eficientes | Inserción lenta |
| Hash | Exacta O(1) | Sin rangos |
| B-tree | Exacta + rangos, O(log n) | Overhead de mantenimiento |

| Tipo de índice | Descripción |
|----------------|-------------|
| Primario | Sobre la PK |
| Secundario | Sobre otro atributo |
| Clustered | Datos ordenados físicamente — solo 1 por tabla |
| Non-clustered | Apunta a los datos — varios por tabla |

```sql
CREATE INDEX idx_nombre ON Tabla(columna);
CREATE UNIQUE INDEX idx_nombre ON Tabla(columna);
CREATE INDEX idx_compuesto ON Tabla(col1, col2);
DROP INDEX idx_nombre ON Tabla;
SHOW INDEX FROM Tabla;
```

**Estimación de espacio:** `Tamaño_tabla = filas × tamaño_promedio_fila` (incluye overhead del motor).

---

## 5. Optimización (Sem 12)

**Selectividad** = (# valores distintos) / (# filas). Cercana a 1.0 → buen índice. `UNIQUE` = 1.0 siempre.

| El motor NO usa el índice si... | Ejemplo |
|-----------------------------------|---------|
| Falta `WHERE` | `SELECT * FROM T;` |
| Se usa `NOT`/`<>` | `WHERE NOT ciudad='Lima'` |
| Función sobre columna indexada | `WHERE UPPER(ciudad)='LIMA'` |
| Comodín al inicio de `LIKE` | `WHERE nombre LIKE '%ana'` |

| | Normalizar | Desnormalizar |
|---|-----------|----------------|
| Da | Consistencia, escritura eficiente | Lectura rápida, menos JOIN |
| Cuesta | Más JOINs | Redundancia, riesgo de inconsistencia |
| Cuándo | Por defecto | Solo con evidencia medida |

| Técnica de escalado | Idea |
|----------------------|------|
| Particionado | Divide una tabla dentro de un mismo servidor |
| Sharding | Reparte datos entre varios servidores |
| Replicación | Copias para lectura / alta disponibilidad |

`EXPLAIN <consulta>` → revisa si usa índice (`type: ref/range`) o Full Table Scan (`type: ALL`).

---

## 6. Seguridad (Sem 13)

| | Seguridad | Integridad |
|---|-----------|-------------|
| Protege de | Accesos mal intencionados | Pérdidas accidentales de consistencia |
| Pregunta | ¿Está autorizado? | ¿Es correcto lo que intenta hacer? |

**5 niveles:** Físico → Humano → Sistema Operativo → Red → **DBMS**.

**3 mecanismos a nivel DBMS:**

| Mecanismo | Qué hace |
|-----------|----------|
| Autenticación | Confirma identidad (sabe / posee / es) |
| Autorización + Vistas | Define permisos (lectura/inserción/actualización/eliminación); las vistas ocultan columnas/filas |
| Encriptación | Simétrica (1 clave) vs. Asimétrica (clave pública/privada) |

```sql
CREATE USER 'usuario'@'localhost' IDENTIFIED BY 'clave';
GRANT SELECT, INSERT ON bd.tabla TO 'usuario'@'localhost';
GRANT SELECT ON bd.* TO 'usuario'@'localhost';
REVOKE INSERT ON bd.tabla FROM 'usuario'@'localhost';
CREATE VIEW vw_publica AS SELECT col1, col2 FROM tabla; -- oculta columnas sensibles
```

**Principio rector:** mínimo privilegio necesario, nunca `GRANT ALL` por comodidad.

---

## 7. DDL / DML de referencia rápida (conexión con semanas anteriores)

```sql
CREATE TABLE t (
    col1 TIPO NOT NULL,
    col2 TIPO,
    PRIMARY KEY (col1),
    CONSTRAINT fk_nombre FOREIGN KEY (col2) REFERENCES otra(pk)
        ON DELETE {CASCADE|SET NULL|RESTRICT} ON UPDATE {CASCADE|SET NULL|RESTRICT}
);
```

| ON DELETE / ON UPDATE | Comportamiento |
|------------------------|-----------------|
| CASCADE | Borra/actualiza también las filas hijas |
| SET NULL | FK de hijas pasa a NULL |
| RESTRICT | Impide la operación (default) |

| Tipo MySQL | Uso |
|------------|-----|
| DECIMAL(p,s) | Dinero (nunca FLOAT) |
| CHAR(n) / VARCHAR(n) | Longitud fija / variable |
| DATE / DATETIME / TIMESTAMP | Fechas |

---

## 8. Fórmulas y costos

```
Tamaño_tabla = filas × tamaño_promedio_fila
Selectividad = valores_distintos / filas
Costo búsqueda B-tree = O(log n)
Costo búsqueda Hash   = O(1)
Costo Full Table Scan = O(n)
```
