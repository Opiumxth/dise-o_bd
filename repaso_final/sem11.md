# Semana 11 — Normalización

## Diseño de Bases de Datos · UNMSM 2026-I

---

# Objetivos

- Comprender por qué la normalización es necesaria.
- Dominar el concepto de dependencia funcional.
- Aplicar las formas normales: 1FN, 2FN, 3FN y FNBC.
- Identificar anomalías de datos (inserción, actualización, borrado).
- Normalizar una tabla paso a paso.

---

# Conceptos clave

| Concepto | Definición |
|----------|------------|
| **Normalización** | Proceso de organizar los atributos en tablas para minimizar redundancia y anomalías |
| **Dependencia funcional** | Si conocer X determina unívocamente Y, entonces X → Y |
| **Anomalía** | Problema que surge al insertar, actualizar o eliminar datos en un diseño deficiente |
| **Forma normal** | Nivel de calidad del diseño de una tabla |

---

# Explicación detallada

## 1. ¿Por qué normalizar?

Un diseño sin normalizar produce **anomalías**:

| Anomalía | Descripción | Ejemplo |
|----------|-------------|---------|
| **Inserción** | No se puede insertar datos sin información adicional | No puedo registrar un curso nuevo si no tiene alumnos |
| **Actualización** | Un cambio requiere modificar múltiples filas | Si cambio el nombre del departamento, debo actualizar TODAS las filas de empleados de ese departamento |
| **Borrado** | Eliminar un dato causa pérdida de información no relacionada | Si elimino al único alumno de un curso, pierdo toda la información del curso |

**Ejemplo de tabla con anomalías:**

| cod_emp | nombre_emp | cod_dep | nombre_dep | proyecto | horas |
|---------|-----------|---------|-----------|----------|-------|
| E1 | Ana | D1 | Ventas | P1 | 20 |
| E1 | Ana | D1 | Ventas | P2 | 10 |
| E2 | Bob | D1 | Ventas | P1 | 15 |
| E3 | Carlos | D2 | TI | P3 | 30 |

**Problemas:**
- "Ana" y "Ventas" se repiten (redundancia)
- Si renombro "Ventas" a "Comercial", debo actualizar 3 filas (anomalía de actualización)
- Si borro a Carlos, pierdo que existe el departamento "TI" (anomalía de borrado)

## 2. Dependencias funcionales (DF) ⭐

Una **dependencia funcional** X → Y significa: si dos tuplas tienen el mismo valor de X, **necesariamente** tienen el mismo valor de Y.

```
X → Y  se lee: "X determina funcionalmente a Y"
         o: "Y depende funcionalmente de X"
```

**Ejemplo:** En EMPLEADO(cod_emp, nombre, cod_dep, nombre_dep):

```
cod_emp → nombre         ✅ (el código determina el nombre)
cod_emp → cod_dep        ✅ (el código determina el departamento)
cod_dep → nombre_dep     ✅ (el código de depto determina su nombre)
nombre → cod_emp         ❌ (puede haber homónimos)
```

### Tipos de dependencias funcionales

| Tipo | Definición | Ejemplo |
|------|------------|---------|
| **Completa** | Y depende de TODO X (no de un subconjunto) | {cod_emp, proyecto} → horas |
| **Parcial** | Y depende de un SUBCONJUNTO de X | {cod_emp, proyecto} → nombre_emp (solo depende de cod_emp) |
| **Transitiva** | X → Y → Z (Z depende de X a través de Y) | cod_emp → cod_dep → nombre_dep |

## 3. Las formas normales ⭐⭐

### Primera Forma Normal (1FN)

**Regla:** Todos los atributos deben contener valores **atómicos** (indivisibles). No se permiten atributos multivaluados ni compuestos.

**Ejemplo — Violación de 1FN:**

| alumno | telefonos |
|--------|-----------|
| Ana | 999111222, 999333444 |

**Solución:** Crear una tabla separada para teléfonos.

| alumno | telefono |
|--------|----------|
| Ana | 999111222 |
| Ana | 999333444 |

### Segunda Forma Normal (2FN)

**Regla:** Estar en 1FN + no tener **dependencias parciales** (todo atributo no-clave depende de TODA la PK, no de un subconjunto).

> **Solo aplica a tablas con PK compuesta.** Si la PK es simple (un solo atributo), la tabla automáticamente está en 2FN.

**Ejemplo — Violación de 2FN:**

Tabla INSCRIPCION con PK = {id_alumno, id_curso}

| id_alumno | id_curso | nombre_alumno | nombre_curso | nota |
|-----------|----------|---------------|-------------|------|
| A1 | C1 | Ana | BD | 18 |
| A1 | C2 | Ana | Algo | 16 |
| A2 | C1 | Bob | BD | 14 |

**Dependencias:**
- {id_alumno, id_curso} → nota ✅ (depende de toda la PK)
- {id_alumno} → nombre_alumno ⚠️ (**dependencia parcial** — solo depende de parte de la PK)
- {id_curso} → nombre_curso ⚠️ (**dependencia parcial**)

**Solución:** Separar en 3 tablas:

```
ALUMNO (id_alumno PK, nombre_alumno)
CURSO (id_curso PK, nombre_curso)
INSCRIPCION (id_alumno FK, id_curso FK, nota, PK(id_alumno, id_curso))
```

### Tercera Forma Normal (3FN)

**Regla:** Estar en 2FN + no tener **dependencias transitivas** (ningún atributo no-clave depende de otro atributo no-clave).

**Ejemplo — Violación de 3FN:**

| cod_emp PK | nombre | cod_dep | nombre_dep |
|------------|--------|---------|-----------|
| E1 | Ana | D1 | Ventas |
| E2 | Bob | D1 | Ventas |

**Dependencia transitiva:**
```
cod_emp → cod_dep → nombre_dep
```

`nombre_dep` depende de `cod_dep`, que no es clave. Es una dependencia transitiva.

**Solución:** Separar en 2 tablas:

```
EMPLEADO (cod_emp PK, nombre, cod_dep FK)
DEPARTAMENTO (cod_dep PK, nombre_dep)
```

### Forma Normal de Boyce-Codd (FNBC)

**Regla:** Para toda dependencia funcional X → Y, X debe ser una **superclave**.

FNBC es más estricta que 3FN. En la práctica, la mayoría de tablas en 3FN ya están en FNBC.

**Ejemplo donde 3FN ≠ FNBC:**

Tabla TUTORIA con candidatas: {alumno, materia} y {alumno, profesor}

| alumno | materia | profesor |
|--------|---------|----------|
| Ana | BD | Codd |
| Bob | BD | Chen |
| Ana | SO | Tanenbaum |

Si cada profesor solo enseña UNA materia: `profesor → materia`

Pero profesor NO es superclave → viola FNBC.

**Solución:** Separar para que todo determinante sea superclave.

## 4. Resumen de formas normales

```mermaid
graph TD
    UNF["Tabla sin normalizar"] --> FN1["1FN<br/>Valores atómicos"]
    FN1 --> FN2["2FN<br/>Sin dependencias parciales"]
    FN2 --> FN3["3FN<br/>Sin dependencias transitivas"]
    FN3 --> FNBC["FNBC<br/>Todo determinante es superclave"]
    style FN3 fill:#4ecdc4,color:#fff
```

| FN | Requiere | Elimina |
|----|----------|---------|
| **1FN** | Valores atómicos | Atributos multivaluados |
| **2FN** | 1FN + sin dep. parciales | Redundancia por PK compuesta |
| **3FN** | 2FN + sin dep. transitivas | Redundancia por atributos no-clave |
| **FNBC** | Todo determinante es superclave | Anomalías restantes |

## 5. Proceso de normalización paso a paso

```
1. Identificar TODAS las dependencias funcionales
2. Verificar 1FN: ¿hay valores no atómicos? → Separar
3. Verificar 2FN: ¿hay dependencias parciales? → Crear tablas separadas
4. Verificar 3FN: ¿hay dependencias transitivas? → Crear tablas separadas
5. Verificar FNBC: ¿todo determinante es superclave? → Descomponer si es necesario
```

---

# Ejemplos

### Ejemplo completo de normalización

**Tabla original (sin normalizar):**

PEDIDO(#num_pedido, fecha, cod_cliente, nombre_cliente, dir_cliente, {cod_producto, nombre_producto, precio, cantidad})

### Paso 1: 1FN (eliminar multivaluados)

```
PEDIDO (num_pedido, fecha, cod_cliente, nombre_cliente, dir_cliente)
DETALLE_PEDIDO (num_pedido, cod_producto, nombre_producto, precio, cantidad)
  PK: (num_pedido, cod_producto)
```

### Paso 2: 2FN (eliminar dep. parciales)

En DETALLE_PEDIDO:
- {num_pedido, cod_producto} → cantidad ✅ (completa)
- {cod_producto} → nombre_producto, precio ⚠️ (parcial)

```
PEDIDO (num_pedido PK, fecha, cod_cliente, nombre_cliente, dir_cliente)
PRODUCTO (cod_producto PK, nombre_producto, precio)
DETALLE_PEDIDO (num_pedido FK, cod_producto FK, cantidad, PK(num_pedido, cod_producto))
```

### Paso 3: 3FN (eliminar dep. transitivas)

En PEDIDO:
- num_pedido → cod_cliente → nombre_cliente, dir_cliente ⚠️ (transitiva)

```
PEDIDO (num_pedido PK, fecha, cod_cliente FK)
CLIENTE (cod_cliente PK, nombre_cliente, dir_cliente)
PRODUCTO (cod_producto PK, nombre_producto, precio)
DETALLE_PEDIDO (num_pedido FK, cod_producto FK, cantidad, PK(num_pedido, cod_producto))
```

**Resultado final: 4 tablas en 3FN** ✅

---

# Aplicación en el proyecto

Después de transformar tu E-R a tablas, **verifica** que cada tabla esté al menos en 3FN:

1. ¿Todos los valores son atómicos? (1FN)
2. Si la PK es compuesta, ¿todos los atributos dependen de TODA la PK? (2FN)
3. ¿Hay atributos que dependen de otros atributos no-clave? (3FN)

Si encuentras violaciones, **descompón** la tabla siguiendo el proceso de normalización.

---

# Casos típicos de examen

1. **Dada una tabla con dependencias funcionales, normalice hasta 3FN mostrando cada paso.**
2. **Identifique las dependencias funcionales en un esquema dado.**
3. **¿Cuál es la diferencia entre 2FN y 3FN?**
4. **¿Qué anomalías resuelve la normalización?**
5. **Determine en qué forma normal se encuentra una tabla dada.**

---

# Errores frecuentes

| Error | Corrección |
|-------|------------|
| Creer que 2FN se aplica a tablas con PK simple | 2FN solo es relevante con PK **compuesta** |
| Confundir dependencia parcial con transitiva | Parcial = depende de parte de la PK; Transitiva = depende a través de otro atributo no-clave |
| Normalizar sin identificar primero las DF | Siempre identifica TODAS las DF antes de normalizar |
| Pensar que más normalización siempre es mejor | A veces se desnormaliza deliberadamente por rendimiento |
| No verificar que la descomposición preserve información | Asegúrate de que puedes reconstruir la tabla original con JOINs |

---

# Preguntas de recuperación activa

1. **Explica con tus palabras** qué es una dependencia funcional transitiva. Da un ejemplo propio.

2. **¿Qué diferencia existe entre** una dependencia parcial y una transitiva?

3. **¿Cómo resolverías** la normalización de una tabla que tiene grupos repetitivos (violación de 1FN)?

4. **¿Por qué ocurre** que una tabla con PK simple automáticamente está en 2FN?

5. **Normaliza** la siguiente tabla hasta 3FN: FACTURA(num_factura, fecha, cod_cliente, nombre_cliente, ciudad_cliente, cod_producto, nombre_producto, cantidad, precio_unitario).

---

# Autoevaluación

- [ ] ¿Puedo identificar dependencias funcionales en un esquema?
- [ ] ¿Puedo normalizar una tabla paso a paso hasta 3FN?
- [ ] ¿Sé distinguir entre dependencia parcial y transitiva?
- [ ] ¿Puedo explicar las 3 anomalías de datos?
- [ ] ¿Qué conceptos sigo confundiendo?
- [ ] ¿Qué debo volver a revisar?

---

# Resumen de una página

La **normalización** organiza tablas para minimizar redundancia y anomalías (inserción, actualización, borrado). Se basa en **dependencias funcionales**: X → Y significa que conocer X determina unívocamente Y.

Las dependencias pueden ser: **completas** (depende de toda la PK), **parciales** (depende de parte de la PK) y **transitivas** (X → Y → Z, donde Z depende de X a través de Y no-clave).

Las formas normales son progresivas: **1FN** = valores atómicos (sin multivaluados); **2FN** = 1FN + sin dependencias parciales (solo relevante con PK compuesta); **3FN** = 2FN + sin dependencias transitivas; **FNBC** = todo determinante es superclave.

El proceso de normalización es: (1) Identificar todas las DF, (2) Verificar cada FN, (3) Descomponer cuando hay violación. Cada descomposición debe **preservar la información** (poder reconstruir con JOIN) y **preservar las DF**.

En la práctica, la **3FN** es el objetivo mínimo aceptable. La FNBC es más estricta pero rara vez necesaria. La **desnormalización** (romper FN deliberadamente) se justifica solo con evidencia de problemas de rendimiento.
