# Semana 12 — Optimización del Diseño de Base de Datos

## Repaso Express · Diseño de Bases de Datos

> Nota: este tema **no está cubierto en `repaso_final`** (esa guía fue escrita para un sílabo de 12 semanas donde la 12 era repaso general). El contenido de este archivo se construyó directamente desde `sem12/teoria/T12-Optimización...pdf`.

---

## 1. ¿Dónde estamos?

**Problema que resuelve:** en la semana 10 aprendiste **qué son** los índices y las estructuras de almacenamiento. Esta semana responde una pregunta distinta: dado un esquema **ya construido y en uso real**, ¿cómo decides, con criterio y evidencia, qué optimizar?

**Por qué aparece ahora:** optimizar sin un diseño correcto previo (E-R, transformación, normalización) es "poner un buen motor en un auto mal armado". Por eso la optimización se dicta al final: asume que ya sabes diseñar bien, y ahora te enseña a medir y ajustar.

**Conexión con lo anterior:** retoma los índices de la semana 10, pero agrega el criterio de **selectividad** para decidir si vale la pena crearlos, y retoma la normalización (sem 11) para decidir cuándo **desnormalizar** deliberadamente.

**Cómo prepara lo siguiente:** una base de datos optimizada pero insegura sigue siendo un problema — la semana 13 (Seguridad) protege lo que aquí se hizo eficiente.

---

## 2. Conceptos fundamentales

**Selectividad de un índice:** proporción de valores distintos respecto al total de filas.

```
Selectividad = (# valores distintos) / (# filas totales)
```

- Selectividad **alta** (cercana a 1.0) → buen candidato a índice. Ej.: `documento_cliente` en una tabla de 10,000 clientes con 10,000 documentos distintos → selectividad = 1.0.
- Selectividad **baja** → mal candidato. Ej.: columna `género` (M/F) en 1,000 filas → selectividad = 2/1000 = 0.002.
- Un índice `UNIQUE` siempre tiene selectividad 1.0 (la mejor posible).

**Cuándo el motor NO usa un índice aunque exista** (provoca Full Table Scan):

| Situación | Ejemplo |
|-----------|---------|
| Sin `WHERE` | `SELECT * FROM Venta;` |
| Se usa `NOT` o `<>` | `WHERE NOT ciudad = 'Lima'` |
| Función sobre la columna indexada | `WHERE UPPER(ciudad) = 'LIMA'` |
| Comodín al inicio de un `LIKE` | `WHERE ciudad LIKE '%ima'` |

**Normalizar vs. desnormalizar — la tensión central de esta semana:**

| | Normalizar | Desnormalizar |
|---|-----------|----------------|
| Beneficio | Consistencia, sin redundancia, escrituras eficientes | Lecturas más rápidas, menos JOINs |
| Costo | Más JOINs en lectura | Redundancia, riesgo de inconsistencia |
| Cuándo | Por defecto (diseño lógico) | Solo con evidencia medida de cuello de botella |

**Escalado horizontal (nivel conceptual, baja profundidad esperada):**

| Técnica | Idea |
|---------|------|
| **Particionado** | Dividir una tabla grande en partes (por rango, lista o fecha) dentro del mismo servidor |
| **Sharding** | Repartir los datos entre **varios servidores** independientes |
| **Replicación** | Copias de la BD para lecturas y alta disponibilidad |

> Teorema CAP (mención breve): a mayor distribución, más disponibilidad y tolerancia a fallos, pero más difícil mantener consistencia fuerte.

---

## 3. Diagrama conceptual

```mermaid
flowchart TD
    A["Diseño ya construido<br/>(Sem 09-11)"] --> B["Medir<br/>(métricas reales, EXPLAIN)"]
    B --> C{"¿Dónde está<br/>el cuello de botella?"}
    C -->|"Consultas lentas<br/>por falta de índice"| D["Crear índice selectivo<br/>B-tree / compuesto"]
    C -->|"Muchos JOINs<br/>en reportes frecuentes"| E["Desnormalizar<br/>con evidencia"]
    C -->|"Volumen/usuarios<br/>crecen mucho"| F["Particionar / Shardear /<br/>Replicar"]
    D --> G["Volver a medir"]
    E --> G
    F --> G
```

---

## 4. Ejemplo completo (Cineplanet)

**Escenario real de negocio (Segundo Entregable del proyecto):** con ~2.3 millones de entradas vendidas al mes, el equipo debe decidir con criterio (no por defecto) cuáles índices crear y si conviene desnormalizar algo.

**Paso 1 — Medir el patrón de consultas real:**

```sql
-- Consulta frecuente: reporte financiero diario por sede
EXPLAIN SELECT id_sede, SUM(monto_total)
FROM Venta
WHERE fecha BETWEEN '2026-05-01' AND '2026-05-31'
GROUP BY id_sede;
```

Si `EXPLAIN` muestra `type: ALL` (Full Table Scan) sobre 2.3 millones de filas, hay un problema real de rendimiento — **esta es la evidencia** que justifica optimizar.

**Paso 2 — Evaluar selectividad antes de indexar:**

```
Venta.fecha: ~30 valores distintos por mes / 2,300,000 filas -> selectividad por sí sola es baja,
pero combinada con id_sede (compuesto) sí filtra bien porque reduce el conjunto por ambos criterios.
```

**Paso 3 — Crear el índice compuesto (ya visto en sem 10, aquí se justifica con datos):**

```sql
CREATE INDEX idx_venta_fecha_sede ON Venta(fecha, id_sede);
```

**Paso 4 — Evaluar si conviene desnormalizar:** el reporte financiero también necesita el `nombre_sede` (actualmente en la tabla `Sede`, requiere JOIN). Si el reporte se ejecuta miles de veces al día y el nombre de sede casi nunca cambia:

```sql
-- Desnormalización con criterio: columna redundante para evitar JOIN en el reporte más frecuente
ALTER TABLE Venta ADD COLUMN nombre_sede_cache VARCHAR(100);
-- Riesgo aceptado: si se renombra una sede, hay que actualizar Venta.nombre_sede_cache también
-- (se documenta la decisión y se automatiza con un trigger o proceso batch).
```

**Paso 5 — Volver a medir con `EXPLAIN`** para confirmar que el `type` cambió de `ALL` a `range` o `ref`.

**Conclusión del ejemplo:** la optimización no es "crear índices por si acaso" — es medir, decidir con datos, y volver a medir. Cada decisión de desnormalización debe documentarse (qué se ganó, qué riesgo se aceptó).

---

## 5. Casos típicos de examen

- **Dado un conjunto de consultas frecuentes y un esquema**, propone qué índices crear y justifica el tipo (simple/compuesto, B-tree/hash) usando el criterio de selectividad.
- **Detecta el error:** una consulta con `WHERE UPPER(nombre) = 'ANA'` sobre una columna indexada — explica por qué el índice no se usa y cómo reescribir la consulta.
- **Justifica** una decisión de desnormalización con un caso de negocio (evidencia + riesgo aceptado).
- **Corrige:** un diseño con 6 índices en una tabla de transacciones de alta escritura — ¿qué problema genera y cómo lo reducirías?
- **¿Qué ocurriría si...?** una tabla crece a 50 millones de filas sin particionar ni indexar adecuadamente.
- **Compara** particionado vs. sharding vs. replicación: ¿cuál usarías si el problema es "un solo servidor ya no soporta el volumen de escritura"?

---

## 6. Preguntas de recuperación

1. ¿Cómo se calcula la selectividad de un índice y por qué un índice `UNIQUE` siempre es óptimo en ese criterio?
2. ¿En qué situaciones el motor ignora un índice existente y hace Full Table Scan?
3. ¿Qué diferencia hay entre normalizar y desnormalizar en términos de costo/beneficio?
4. ¿Qué evidencia necesitas antes de tomar la decisión de desnormalizar?
5. ¿Cuál es la diferencia entre particionado, sharding y replicación?
6. ¿Por qué "medir antes y después" es un principio central de la optimización?
7. ¿Qué relación hay entre el número de índices de una tabla y la velocidad de sus `INSERT`/`UPDATE`?

---

## 7. Mini práctica

1. Dada la columna `Cliente.tipo_documento` (valores: DNI, CE, Pasaporte — 3 valores distintos en 500,000 filas), calcula su selectividad y decide si conviene indexarla sola.
2. Reescribe la consulta `SELECT * FROM Alumno WHERE UPPER(apellido) = 'PEREZ'` para que sí pueda usar un índice sobre `apellido`.
3. Un reporte de ventas mensuales hace JOIN entre `Venta`, `Sede` y `Cliente` 50,000 veces al día y tarda 8 segundos. Propone dos alternativas de optimización (una de índices, una de desnormalización) y explica el trade-off de cada una.
4. Explica con tus palabras por qué "crear más índices siempre ayuda" es un error frecuente, usando el caso de una tabla con muchas escrituras.

---

## 8. Autoevaluación

- [ ] ¿Puedo calcular e interpretar la selectividad de una columna?
- [ ] ¿Sé identificar por qué una consulta no usa un índice existente?
- [ ] ¿Puedo justificar (con evidencia, no solo intuición) una decisión de desnormalización?
- [ ] ¿Distingo cuándo usar particionado, sharding o replicación a nivel conceptual?
- [ ] ¿Entiendo por qué "optimizar con datos, no con suposiciones" es el principio rector de esta semana?

---

## 9. Resumen ejecutivo

Optimizar no es crear índices al azar: es medir el comportamiento real del sistema (métricas, `EXPLAIN`, registros de consultas lentas) y decidir con criterio. La **selectividad** (valores distintos / total de filas) determina si una columna es buena candidata a índice — selectividad alta (cercana a 1.0, como en columnas `UNIQUE`) es ideal; selectividad baja (ej. sexo, estado con pocos valores) casi nunca lo justifica. Un índice existente puede ser ignorado por el motor si la consulta usa `NOT`, `<>`, funciones sobre la columna indexada, o comodines al inicio de un `LIKE`. La tensión central de la semana es **normalizar vs. desnormalizar**: normalizar da consistencia y escrituras eficientes; desnormalizar (columnas redundantes, tablas resumen, fusión de tablas) da lecturas más rápidas a costa de redundancia y mantenimiento — y solo se justifica con evidencia medida de un cuello de botella real, documentando la decisión. Para crecer más allá de lo que un índice puede resolver existen el particionado (dividir una tabla dentro del mismo servidor), el sharding (repartir datos entre varios servidores) y la replicación (copias para lectura/alta disponibilidad) — contenido de nivel conceptual, no de implementación en este curso. Regla de oro repetida en el material: define claves e índices desde el diseño, usa el tipo de dato correcto, evita `SELECT *` en producción, y mide antes y después de cada cambio.
