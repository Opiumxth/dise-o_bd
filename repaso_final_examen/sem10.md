# Semana 10 — Modelado de Datos Físico

## Repaso Express · Diseño de Bases de Datos

---

## 1. ¿Dónde estamos?

**Problema que resuelve:** ya tienes un esquema relacional (sem 09) que además debería estar libre de anomalías (sem 11). Pero un esquema correcto en papel no garantiza que responda rápido en un DBMS real. El modelado físico define **cómo se almacenan** físicamente esos datos: en qué archivos, con qué estructuras auxiliares (índices), y cuánto espacio ocuparán.

**Por qué aparece ahora:** es la última capa antes de que la base de datos exista "de verdad". El diseño lógico (tablas, PK, FK) es independiente del motor; el diseño físico **sí depende del DBMS** (MySQL, PostgreSQL, etc.).

**Conexión con lo anterior:** todo lo que definiste en la transformación (sem 09) — sobre todo las columnas que participan en FK y en relaciones M:N — son las primeras candidatas a índice aquí.

**Cómo prepara lo siguiente:** esta semana te da el "vocabulario" de estructuras (B-tree, hash, clustered) y las reglas básicas de cuándo indexar. La semana 12 (Optimización) retoma exactamente estos conceptos pero enfocada en la **decisión**: cómo medir selectividad, leer un `EXPLAIN`, y cuándo desnormalizar con evidencia real.

---

## 2. Conceptos fundamentales

| Concepto | Idea clave |
|----------|------------|
| **Diseño físico** | Define CÓMO se almacenan los datos (archivos, bloques, índices). Nivel **interno** de ANSI/SPARC. |
| **Organización de archivos** | Cómo se disponen físicamente los registros: heap, secuencial, hash, árbol. |
| **Índice** | Estructura auxiliar que evita recorrer toda la tabla (Full Table Scan) para encontrar filas. |
| **Desnormalización** | Romper deliberadamente reglas de normalización a cambio de rendimiento. |

**Tipos de organización de archivos:**

| Tipo | Ventaja | Desventaja |
|------|---------|------------|
| Heap (montón) | Inserción rápida | Búsqueda lenta (recorre todo) |
| Secuencial | Rangos eficientes | Inserción lenta (reordenar) |
| Hash | Búsqueda exacta O(1) | No sirve para rangos |
| Árbol (B-tree) | Búsqueda y rangos eficientes O(log n) | Overhead de mantenimiento |

**Tipos de índice:**

| Tipo | Definición |
|------|------------|
| Primario | Sobre la PK; los datos están ordenados por ella |
| Secundario | Sobre cualquier otro atributo |
| Clustered | Los datos físicos están ordenados según el índice — **solo uno por tabla** |
| Non-clustered | El índice apunta a la ubicación real del dato — pueden ser varios |

---

## 3. Diagrama conceptual

```mermaid
flowchart LR
    A["Diseño conceptual<br/>(E-R)"] --> B["Diseño lógico<br/>(Relacional + 3FN)"]
    B --> C["🎯 Diseño físico<br/>Archivos, índices,<br/>estimación de espacio"]
    style C fill:#ff6b6b,color:#fff
```

```mermaid
graph TD
    R["🔑 Raíz: 50"] --> L["20, 35"]
    R --> M["65, 80"]
    L --> L1["1-19"]
    L --> L2["20-34"]
    L --> L3["35-49"]
    M --> M1["50-64"]
    M --> M2["65-79"]
    M --> M3["80-99"]
```
*B-tree: balanceado, todas las hojas al mismo nivel — la estructura de índice por defecto en MySQL/InnoDB.*

---

## 4. Ejemplo completo (Cineplanet)

**Escenario:** la tabla `VENTA` de Cineplanet recibe ~2.3 millones de registros/mes (alta volumetría). Las consultas más frecuentes del negocio son: reportes financieros por fecha y sede, y validación rápida de clientes del programa de fidelización.

**Razonamiento:**

1. **Identificar patrones de acceso:** ¿qué columnas aparecen en `WHERE` o `JOIN` con más frecuencia? → `fecha`, `id_sede`, `documento_cliente`.
2. **Elegir tipo de índice:** las consultas son por rango de fechas → **B-tree** (no hash, porque hash no sirve para `BETWEEN`).
3. **Decidir compuesto vs. simple:** como las consultas filtran por fecha **y** sede juntas, conviene un índice **compuesto** (más selectivo que dos índices simples).
4. **Estimar espacio:** antes de indexar, calcula cuánto pesará la tabla.

```sql
-- Índice compuesto: acelera reportes financieros por fecha y sede
CREATE INDEX idx_venta_fecha_sede ON Venta(fecha, id_sede);

-- Índice simple sobre columna de alta selectividad usada en búsquedas puntuales
CREATE INDEX idx_cliente_documento ON Cliente(documento_cliente);
-- (En la práctica, documento_cliente ya es PK -> ya tiene índice implícito en InnoDB;
--  este índice sería redundante. Es un buen ejemplo de "índice innecesario".)

-- Verificar que el motor efectivamente usa el índice:
EXPLAIN SELECT * FROM Venta
WHERE fecha BETWEEN '2026-05-01' AND '2026-05-31' AND id_sede = 'S01';
```

**Estimación de espacio (tabla `Venta`, ~2,300,000 filas/mes):**

```
num_venta       BIGINT      = 8 bytes
fecha           DATETIME    = 8 bytes
monto_total     DECIMAL(10,2) ≈ 5 bytes
id_metodoPago   VARCHAR(5)  ≈ 5 bytes
documento_cliente VARCHAR(15) ≈ 15 bytes
id_sede         VARCHAR(5)  ≈ 5 bytes
Overhead InnoDB ≈ 20 bytes

Tamaño_fila ≈ 8+8+5+5+15+5+20 = 66 bytes
Tamaño_tabla (1 mes) ≈ 2,300,000 × 66 ≈ 151.8 MB
```

**Conclusión del ejemplo:** no todos los índices "estratégicos" son necesarios — `idx_cliente_documento` es redundante porque ya existe un índice implícito por ser PK. Detectar esto es exactamente el tipo de razonamiento que se evalúa en el examen.

---

## 5. Casos típicos de examen

- **¿Cuáles son los tipos de organización de archivos?** Explica ventaja/desventaja de cada uno.
- **Diseña** los índices para un esquema dado con sus consultas frecuentes, justificando tipo (B-tree/hash) y si es simple o compuesto.
- **Detecta el error:** un índice creado sobre una columna que ya es PK, o un índice hash usado para una consulta con `BETWEEN`.
- **Corrige:** una tabla con 200 filas que tiene 5 índices — ¿es una buena decisión?
- **Justifica** una decisión de desnormalización dado un caso con evidencia de rendimiento.
- **¿Qué ocurriría si...?** se elimina el índice de la PK de una tabla con 10 millones de filas.

---

## 6. Preguntas de recuperación

1. ¿Por qué un índice B-tree es preferible a un índice hash para consultas con rangos?
2. ¿Qué diferencia hay entre un índice clustered y uno non-clustered? ¿Por qué solo puede haber un clustered por tabla?
3. ¿Cuándo NO conviene crear un índice, aunque la columna se use en `WHERE`?
4. ¿Por qué agregar más índices puede hacer más lentos los `INSERT`/`UPDATE`/`DELETE`?
5. ¿Qué información necesitas antes de decidir si desnormalizar una tabla ya en 3FN?
6. ¿Cómo se calcula el tamaño estimado de una tabla?

---

## 7. Mini práctica

1. Dada la tabla `Empleado(dni, nombre, sexo, cod_dep, fecha_ingreso)` con 50,000 filas, ¿en qué columna(s) conviene crear un índice? ¿Cuál NO conviene (baja selectividad)?
2. Explica por qué `CREATE UNIQUE INDEX idx_correo ON Alumno(correo)` mejora tanto el rendimiento como la integridad.
3. Dado que una consulta usa `WHERE UPPER(ciudad) = 'LIMA'`, explica por qué el índice sobre `ciudad` NO se usará.
4. Estima el espacio de una tabla `Log(id BIGINT, mensaje VARCHAR(200), fecha DATETIME)` con 5,000,000 de filas (asume tamaño promedio de `mensaje` = 80 bytes, overhead 20 bytes).

---

## 8. Autoevaluación

- [ ] ¿Puedo explicar los 4 tipos de organización de archivos con ventaja/desventaja?
- [ ] ¿Sé cuándo SÍ y cuándo NO crear un índice?
- [ ] ¿Entiendo la diferencia entre clustered y non-clustered, y B-tree vs hash?
- [ ] ¿Puedo estimar el espacio de almacenamiento de una tabla dado su esquema?
- [ ] ¿Puedo justificar (no solo ejecutar) una decisión de desnormalización?

---

## 9. Resumen ejecutivo

El diseño físico define **cómo** se almacenan los datos (nivel interno de ANSI/SPARC), a diferencia del diseño lógico que define **qué** datos existen. Los archivos se organizan como heap (rápido para insertar, lento para buscar), secuencial (bueno para rangos, malo para insertar), hash (búsqueda exacta O(1), inútil para rangos) o B-tree (bueno para ambos, O(log n) — el más usado por defecto en MySQL/InnoDB). Un índice es primario/secundario según si es sobre la PK, y clustered/non-clustered según si ordena físicamente los datos (solo un clustered por tabla). Crea índices en columnas con alta selectividad usadas frecuentemente en `WHERE`/`JOIN`, evita indexar tablas pequeñas (<1000 filas) o columnas de baja selectividad (ej. sexo), y recuerda que cada índice tiene costo de mantenimiento en cada escritura. La desnormalización (columnas redundantes, tablas resumen, fusión de tablas 1:1) rompe deliberadamente la normalización, pero solo se justifica con **evidencia real** de un problema de rendimiento — nunca por defecto. Para estimar espacio: `filas × tamaño_promedio_de_fila`, incluyendo el overhead del motor.
