# Semana 11 — Normalización

## Repaso Express · Diseño de Bases de Datos

---

## 1. ¿Dónde estamos?

**Problema que resuelve:** al aplicar las 7 reglas de transformación (sem 09) obtienes tablas válidas, pero **no garantizadas libres de redundancia**. La normalización es el proceso de **verificación y corrección** de ese esquema: detecta y elimina anomalías de inserción, actualización y borrado.

**Por qué aparece ahora:** necesitas ya el esquema relacional completo (sem 09) para poder analizar sus dependencias funcionales. No se normaliza un diagrama E-R, se normalizan tablas.

**Conexión con lo anterior:** la transformación NO garantiza 3FN automáticamente — sobre todo cuando el diseñador copia atributos "por comodidad" (ej. incluir `nombre_departamento` en la tabla `Empleado`). Esa es exactamente la redundancia que la normalización detecta.

**Cómo prepara lo siguiente:** el esquema normalizado (3FN) es el que se implementa físicamente (sem 10) y el que eventualmente se **desnormaliza con criterio** en la semana 12 si hay evidencia real de que el JOIN es demasiado costoso. Normalización y desnormalización son procesos inversos y deliberados — nunca accidentales.

---

## 2. Conceptos fundamentales

| Concepto | Definición |
|----------|------------|
| **Dependencia funcional (DF)** | X → Y: si dos filas comparten el valor de X, necesariamente comparten el de Y |
| **Dependencia parcial** | Y depende de solo una **parte** de una PK compuesta |
| **Dependencia transitiva** | X → Y → Z, donde Z depende de X *a través* de un atributo no-clave Y |
| **Anomalía** | Problema al insertar, actualizar o borrar por mal diseño |

**Las formas normales (progresivas):**

| FN | Regla | Solo relevante si... |
|----|-------|----------------------|
| **1FN** | Valores atómicos (sin multivaluados/compuestos) | Siempre |
| **2FN** | 1FN + sin dependencias **parciales** | La PK es **compuesta** (con PK simple ya se cumple automáticamente) |
| **3FN** | 2FN + sin dependencias **transitivas** | Siempre relevante |
| **FNBC** | Todo determinante es superclave | Casos con varias claves candidatas superpuestas |

**Regla mnemotécnica:** 2FN = "depende de TODA la clave, no de una parte"; 3FN = "depende SOLO de la clave, no de otro atributo no-clave".

---

## 3. Diagrama conceptual

```mermaid
graph TD
    UNF["Tabla sin normalizar"] --> FN1["1FN<br/>valores atómicos"]
    FN1 --> FN2["2FN<br/>sin dependencias parciales<br/>(solo aplica con PK compuesta)"]
    FN2 --> FN3["3FN<br/>sin dependencias transitivas"]
    FN3 --> FNBC["FNBC<br/>todo determinante es superclave"]
    style FN3 fill:#4ecdc4,color:#000
```

---

## 4. Ejemplo completo (estilo proyecto: Cineplanet)

**Tabla sin normalizar** (registro de venta plano, tal como podría llegar de un reporte):

```
VENTA_REPORTE(
    num_venta, fecha,
    documento_cliente, nombre_cliente, correo_cliente,
    id_sede, nombre_sede, distrito_sede,
    id_producto, nombre_producto, precio_unit, cantidad
)
PK = (num_venta, id_producto)
```

**Paso 1 — Identificar dependencias funcionales:**

```
num_venta → fecha, documento_cliente, id_sede
documento_cliente → nombre_cliente, correo_cliente     (parcial)
id_sede → nombre_sede, distrito_sede                     (transitiva, vía num_venta→id_sede)
id_producto → nombre_producto, precio_unit                (parcial)
{num_venta, id_producto} → cantidad                        (completa, correcta)
```

**Paso 2 — 1FN:** ya cumple (valores atómicos, sin listas).

**Paso 3 — 2FN (eliminar dependencias parciales):**
`documento_cliente → nombre_cliente, correo_cliente` y `id_producto → nombre_producto, precio_unit` dependen solo de **parte** de la PK compuesta `(num_venta, id_producto)`.

```
VENTA (num_venta PK, fecha, documento_cliente, id_sede)
PRODUCTO (id_producto PK, nombre_producto, precio_unit)
DETALLE_VENTA (num_venta FK, id_producto FK, cantidad, PK(num_venta, id_producto))
```

**Paso 4 — 3FN (eliminar dependencias transitivas):**
En `VENTA`: `num_venta → documento_cliente → nombre_cliente, correo_cliente` y `num_venta → id_sede → nombre_sede, distrito_sede` son transitivas.

```
CLIENTE (documento_cliente PK, nombre_cliente, correo_cliente)
SEDE (id_sede PK, nombre_sede, distrito_sede)
VENTA (num_venta PK, fecha, documento_cliente FK, id_sede FK)
PRODUCTO (id_producto PK, nombre_producto, precio_unit)
DETALLE_VENTA (num_venta FK, id_producto FK, cantidad, PK(num_venta, id_producto))
```

**Resultado: 5 tablas en 3FN** (de 1 tabla original con redundancia masiva).

---

## 5. Casos típicos de examen

- **Dada una tabla con sus DF**, normaliza hasta 3FN mostrando cada paso.
- **Determina** en qué forma normal se encuentra un esquema dado y qué dependencia lo viola.
- **Corrige** un esquema con dependencias transitivas no detectadas.
- **Justifica** por qué una tabla con PK simple no puede violar 2FN.
- **¿Qué ocurriría si...?** no se normaliza y se mantiene la tabla plana — ¿qué anomalías concretas aparecen (inserción, actualización, borrado)?
- **Detecta el error:** un estudiante afirma que su tabla con PK compuesta ya está en 2FN "porque está en 1FN" — explica por qué eso no es suficiente.

---

## 6. Preguntas de recuperación

1. ¿Qué es una dependencia funcional transitiva? Da un ejemplo propio.
2. ¿Qué diferencia existe entre una dependencia parcial y una transitiva? ¿Qué forma normal viola cada una?
3. ¿Por qué una tabla con PK simple automáticamente está en 2FN?
4. ¿Cuándo aparece una tabla intermedia como consecuencia de normalizar (no de transformar)?
5. ¿Qué anomalías resuelve la normalización? Da un ejemplo de cada una (inserción, actualización, borrado).
6. ¿Qué problema resuelve la FNBC que la 3FN no resuelve?
7. Si una tabla ya cumple 3FN, ¿por qué alguien decidiría desnormalizarla de todos modos?

---

## 7. Mini práctica

1. Identifica las DF y determina la FN de: `INSCRIPCION(id_alumno, id_curso, nombre_alumno, nota)` con PK `(id_alumno, id_curso)`.
2. Normaliza hasta 3FN: `FACTURA(num_factura, fecha, cod_cliente, nombre_cliente, cod_producto, nombre_producto, cantidad)` con PK `(num_factura, cod_producto)`.
3. Dado `EMPLEADO(cod_emp PK, nombre, cod_dep, nombre_dep, salario)`, identifica la dependencia transitiva y corrige.
4. Explica por qué el atributo `promedio` (calculado desde `nota_parcial` y `nota_final`) no debería almacenarse como columna, y qué alternativa usarías en SQL.

---

## 8. Autoevaluación

- [ ] ¿Puedo identificar todas las DF de un esquema dado?
- [ ] ¿Puedo normalizar una tabla paso a paso hasta 3FN sin ayuda?
- [ ] ¿Distingo con seguridad dependencia parcial vs. transitiva?
- [ ] ¿Puedo explicar las 3 anomalías con un ejemplo propio cada una?
- [ ] ¿Sé cuándo NO seguir normalizando (3FN suele ser suficiente)?

---

## 9. Resumen ejecutivo

La normalización organiza atributos en tablas para eliminar redundancia y anomalías (inserción, actualización, borrado), basándose en dependencias funcionales: X → Y significa que X determina unívocamente a Y. Las dependencias problemáticas son la **parcial** (un atributo no-clave depende de solo parte de una PK compuesta, viola 2FN) y la **transitiva** (un atributo no-clave depende de otro atributo no-clave, viola 3FN). El proceso es siempre el mismo: identificar todas las DF → verificar 1FN (atómicos) → verificar 2FN (solo relevante con PK compuesta) → verificar 3FN (sin transitivas) → descomponer cuando se detecta una violación, verificando siempre que la descomposición permita reconstruir la tabla original mediante JOIN (preservación de información) y que no se pierdan las DF originales. La 3FN es el objetivo práctico mínimo en el curso; la FNBC es más estricta pero rara vez necesaria en tablas típicas. La normalización y la desnormalización (sem 12) son decisiones **conscientes y opuestas**: normalizas para consistencia y evitar redundancia; desnormalizas —solo con evidencia— para ganar velocidad de lectura a costa de mantenimiento adicional.
