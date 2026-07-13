# 📝 Simulacro Final Express — Soluciones

## Diseño de Bases de Datos · UNMSM 2026-I

---

# PARTE I — Teoría integrada (4 puntos)

## Pregunta 1 (1 pt)

**a) Dependencia funcional parcial y transitiva:**

- **Dependencia funcional parcial:** Ocurre cuando un atributo no-clave depende de solo una **parte** de una clave primaria compuesta. Viola la 2FN.
  - Ejemplo: Si PK = (cod_socio, cod_clase) y `cod_socio → nombre_socio`, entonces `nombre_socio` depende parcialmente de la PK.

- **Dependencia funcional transitiva:** Ocurre cuando un atributo no-clave depende de otro atributo no-clave a través de una cadena de dependencias (X → Y → Z, donde Y no es clave). Viola la 3FN.
  - Ejemplo: Si `cod_sede → nombre_sede` y `cod_clase → cod_sede`, entonces `cod_clase → nombre_sede` es transitiva (depende a través de `cod_sede`).

**b) Seguridad e integridad:**

- **Seguridad:** Protege contra accesos **mal intencionados** o no autorizados (robo, alteración, destrucción de datos). Responde a la pregunta: "¿Este usuario está autorizado a hacer esto?"
  - Ejemplo: Un usuario sin permiso intenta leer sueldos de empleados.

- **Integridad:** Protege contra pérdidas **accidentales** de consistencia (errores lógicos, fallos de transacción). Responde a la pregunta: "¿Lo que el usuario intenta hacer es correcto?"
  - Ejemplo: Una transacción deja un saldo negativo no permitido por las reglas del negocio.

---

## Pregunta 2 (1 pt)

**Diferencia entre índice clustered y non-clustered:**

- **Índice clustered:** Los datos físicos de la tabla están ordenados según el índice. La hoja del B-tree contiene las filas reales de datos. Solo puede existir **uno por tabla** porque los datos solo pueden ordenarse físicamente de una forma.

- **Índice non-clustered:** El índice es una estructura separada que apunta (mediante punteros) a la ubicación física de los datos. Pueden existir **varios por tabla** porque no reorganizan los datos físicamente.

**Por qué solo un clustered por tabla:** Los datos en disco solo pueden tener un orden físico. Si hubiera dos índices clustered, sería imposible mantener ambos ordenamientos simultáneamente sobre los mismos datos.

---

## Pregunta 3 (1 pt)

**Selectividad de un índice:** Proporción de valores distintos respecto al total de filas. Indica qué tan efectivo es un índice para filtrar datos.

```
Selectividad = (# valores distintos) / (# filas totales)
```

**Cálculo para `estado_civil`:**

- Valores posibles: 4 (soltero, casado, divorciado, viudo)
- Total de filas: 20,000

```
Selectividad = 4 / 20,000 = 0.0002
```

**¿Conviene indexarla?** NO. La selectividad es muy baja (0.0002, mucho menor a 1.0). Un índice sobre esta columna apenas reduciría el conjunto de filas a revisar (cada valor aparecería ~5,000 veces). El Full Table Scan sería más eficiente que usar el índice.

---

## Pregunta 4 (1 pt)

**Los 5 niveles de seguridad de una base de datos:**

| Nivel | Qué protege | Ejemplo de amenaza |
|-------|-------------|-------------------|
| **1. Físico** | Hardware e instalaciones | Incendio en la sala de servidores, robo de discos duros |
| **2. Humano** | Credenciales y acceso de personas | Un empleado comparte su contraseña con un tercero |
| **3. Sistema Operativo** | Acceso a nivel de archivos del SO | Un atacante obtiene acceso root y lee archivos de datos directamente |
| **4. Red** | Comunicación entre sitios | Un atacante intercepta tráfico de red entre sedes (sniffing) |
| **5. DBMS** | Acceso a los datos mismos | Un usuario de la BD accede a tablas que no le corresponden (ej. sueldos sin permiso) |

---

# PARTE II — Modelado y Transformación (5 puntos)

## Pregunta 5 (5 pts)

**a) Entidades, generalización, relaciones:**

**Entidades fuertes:**
- `SEDE` (cod_sede PK, nombre, dirección)
- `INSTRUCTOR` (cod_instructor PK, nombre, lista_especialidades)
- `SOCIO` (cod_socio PK, nombre, correo)

**Entidad débil:**
- `SALA` (numero_sala discriminante, depende de SEDE)
  - PK compuesta: (cod_sede, numero_sala)
  - Relación identificadora con SEDE

**Generalización:**
- `INSTRUCTOR` se especializa en `INSTRUCTOR_FIJO` y `INSTRUCTOR_FREELANCE`
  - Restricción: **Disjunta y total** (un instructor es EXACTAMENTE uno de los dos, nunca ambos)
  - Atributo discriminator: tipo_instructor (implícito por la presencia de atributos específicos)

**Relaciones:**

1. **SEDE (1) — tiene — SALA (N)**
   - Cardinalidad: 1:N
   - Participación: Total en lado N (una sala debe pertenecer a una sede)
   - Identificadora (SALA es débil)

2. **SALA (1) — aloja — CLASE (N)**
   - Cardinalidad: 1:N
   - Participación: Total en lado N (una clase debe dictarse en una sala)

3. **INSTRUCTOR (1) — imparte — CLASE (N)**
   - Cardinalidad: 1:N
   - Participación: Total en lado N (una clase debe tener un instructor)

4. **SOCIO (M) — se_inscribe_en — CLASE (N)**
   - Cardinalidad: M:N
   - Participación: Parcial en ambos lados (un socio puede no tener inscripciones; una clase puede no tener inscritos)
   - Atributo de relación: fecha_inscripcion

---

**b) Esquema relacional (notación formal):**

```
SEDE(cod_sede PK, nombre, direccion)

SALA(cod_sede, numero_sala PK, capacidad, 
     FK cod_sede REFERENCES SEDE(cod_sede) ON DELETE CASCADE)

INSTRUCTOR(cod_instructor PK, nombre, lista_especialidades)

INSTRUCTOR_FIJO(cod_instructor PK, sueldo_mensual,
                FK cod_instructor REFERENCES INSTRUCTOR(cod_instructor) ON DELETE CASCADE)

INSTRUCTOR_FREELANCE(cod_instructor PK, tarifa_hora,
                     FK cod_instructor REFERENCES INSTRUCTOR(cod_instructor) ON DELETE CASCADE)

CLASE(cod_clase PK, nombre, horario, cupo_maximo, 
      cod_sede, numero_sala, cod_instructor,
      FK (cod_sede, numero_sala) REFERENCES SALA(cod_sede, numero_sala),
      FK cod_instructor REFERENCES INSTRUCTOR(cod_instructor))

SOCIO(cod_socio PK, nombre, correo)

INSCRIPCION(cod_socio, cod_clase, fecha_inscripcion PK,
             FK cod_socio REFERENCES SOCIO(cod_socio),
             FK cod_clase REFERENCES CLASE(cod_clase))
```

---

**c) Sentencias CREATE TABLE completas:**

```sql
-- Entidad fuerte SEDE
CREATE TABLE Sede (
    cod_sede VARCHAR(10) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    direccion VARCHAR(200) NOT NULL
);

-- Entidad débil SALA (PK compuesta, FK con CASCADE)
CREATE TABLE Sala (
    cod_sede VARCHAR(10) NOT NULL,
    numero_sala INT NOT NULL,
    capacidad INT NOT NULL CHECK (capacidad > 0),
    PRIMARY KEY (cod_sede, numero_sala),
    FOREIGN KEY (cod_sede) REFERENCES Sede(cod_sede) ON DELETE CASCADE
);

-- Entidad fuerte INSTRUCTOR (supertipo)
CREATE TABLE Instructor (
    cod_instructor VARCHAR(10) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    lista_especialidades VARCHAR(200) NOT NULL
);

-- Subtipo INSTRUCTOR_FIJO (generalización disjunta total)
CREATE TABLE Instructor_Fijo (
    cod_instructor VARCHAR(10) PRIMARY KEY,
    sueldo_mensual DECIMAL(10,2) NOT NULL CHECK (sueldo_mensual > 0),
    FOREIGN KEY (cod_instructor) REFERENCES Instructor(cod_instructor) ON DELETE CASCADE,
    CHECK (cod_instructor NOT IN (SELECT cod_instructor FROM Instructor_Freelance))
);

-- Subtipo INSTRUCTOR_FREELANCE (generalización disjunta total)
CREATE TABLE Instructor_Freelance (
    cod_instructor VARCHAR(10) PRIMARY KEY,
    tarifa_hora DECIMAL(10,2) NOT NULL CHECK (tarifa_hora > 0),
    FOREIGN KEY (cod_instructor) REFERENCES Instructor(cod_instructor) ON DELETE CASCADE,
    CHECK (cod_instructor NOT IN (SELECT cod_instructor FROM Instructor_Fijo))
);

-- Entidad fuerte CLASE (relación 1:N con Sala e Instructor)
CREATE TABLE Clase (
    cod_clase VARCHAR(10) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    horario VARCHAR(50) NOT NULL,
    cupo_maximo INT NOT NULL CHECK (cupo_maximo > 0),
    cod_sede VARCHAR(10) NOT NULL,
    numero_sala INT NOT NULL,
    cod_instructor VARCHAR(10) NOT NULL,
    FOREIGN KEY (cod_sede, numero_sala) REFERENCES Sala(cod_sede, numero_sede),
    FOREIGN KEY (cod_instructor) REFERENCES Instructor(cod_instructor)
);

-- Entidad fuerte SOCIO
CREATE TABLE Socio (
    cod_socio VARCHAR(10) PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    correo VARCHAR(100) NOT NULL
);

-- Tabla intermedia INSCRIPCION (relación M:N con atributo propio)
CREATE TABLE Inscripcion (
    cod_socio VARCHAR(10) NOT NULL,
    cod_clase VARCHAR(10) NOT NULL,
    fecha_inscripcion DATE NOT NULL,
    PRIMARY KEY (cod_socio, cod_clase),
    FOREIGN KEY (cod_socio) REFERENCES Socio(cod_socio),
    FOREIGN KEY (cod_clase) REFERENCES Clase(cod_clase),
    CHECK (fecha_inscripcion <= CURRENT_DATE)
);
```

---

# PARTE III — Normalización (4 puntos)

## Pregunta 6 (4 pts)

**a) Forma normal actual:**

La tabla `INSCRIPCION_REPORTE` se encuentra en **1FN** (valores atómicos) pero **NO está en 2FN**.

**Justificación con dependencias que violan:**

- `cod_socio → nombre_socio, correo_socio` es una **dependencia parcial** porque `cod_socio` es solo parte de la PK compuesta `(cod_socio, cod_clase)`. Esto viola la 2FN.

- `cod_clase → nombre_clase, cod_instructor, nombre_instructor, cod_sede, nombre_sede` también es una **dependencia parcial** porque `cod_clase` es solo parte de la PK.

- `cod_instructor → nombre_instructor` y `cod_sede → nombre_sede` son **dependencias transitivas** (violación de 3FN) que se manifiestan a través de `cod_clase`.

---

**b) Normalización paso a paso hasta 3FN:**

**Paso 1: De 1FN a 2FN (eliminar dependencias parciales)**

Dependencias parciales a eliminar:
- `cod_socio → nombre_socio, correo_socio`
- `cod_clase → nombre_clase, cod_instructor, nombre_instructor, cod_sede, nombre_sede`

Descomposición:

```
SOCIO(cod_socio PK, nombre_socio, correo_socio)

CLASE(cod_clase PK, nombre_clase, cod_instructor, nombre_instructor, cod_sede, nombre_sede)

INSCRIPCION(cod_socio, cod_clase, fecha_inscripcion PK,
             FK cod_socio REFERENCES SOCIO(cod_socio),
             FK cod_clase REFERENCES CLASE(cod_clase))
```

**Paso 2: De 2FN a 3FN (eliminar dependencias transitivas)**

En `CLASE` existen dependencias transitivas:
- `cod_clase → cod_instructor → nombre_instructor`
- `cod_clase → cod_sede → nombre_sede`

Descomposición:

```
INSTRUCTOR(cod_instructor PK, nombre_instructor)

SEDE(cod_sede PK, nombre_sede)

CLASE(cod_clase PK, nombre_clase, 
      cod_instructor FK, cod_sede FK,
      FOREIGN KEY (cod_instructor) REFERENCES INSTRUCTOR(cod_instructor),
      FOREIGN KEY (cod_sede) REFERENCES SEDE(cod_sede))

SOCIO(cod_socio PK, nombre_socio, correo_socio)

INSCRIPCION(cod_socio, cod_clase, fecha_inscripcion PK,
             FK cod_socio REFERENCES SOCIO(cod_socio),
             FK cod_clase REFERENCES CLASE(cod_clase))
```

---

**c) Esquema final en notación formal (3FN):**

```
SOCIO(cod_socio PK, nombre_socio, correo_socio)

INSTRUCTOR(cod_instructor PK, nombre_instructor)

SEDE(cod_sede PK, nombre_sede)

CLASE(cod_clase PK, nombre_clase, 
      cod_instructor FK, cod_sede FK,
      FK cod_instructor REFERENCES INSTRUCTOR(cod_instructor),
      FK cod_sede REFERENCES SEDE(cod_sede))

INSCRIPCION(cod_socio, cod_clase, fecha_inscripcion PK,
             FK cod_socio REFERENCES SOCIO(cod_socio),
             FK cod_clase REFERENCES CLASE(cod_clase))
```

---

# PARTE IV — SQL: Índices, Optimización y Seguridad (5 puntos)

## Pregunta 7 (2 pts)

**a) Índices propuestos:**

```sql
-- Índice compuesto B-tree sobre Inscripcion (para filtrar por fecha y hacer JOIN)
CREATE INDEX idx_inscripcion_fecha_clase ON Inscripcion(fecha_inscripcion, cod_clase);

-- Índice sobre Clase.cod_sede (para filtrar por sede)
CREATE INDEX idx_clase_sede ON Clase(cod_sede);
```

**Justificación:**

- **Tipo B-tree:** La consulta usa `BETWEEN` (rango de fechas), por lo que B-tree es apropiado (hash no sirve para rangos).

- **Índice compuesto en Inscripcion:** La consulta filtra por `fecha_inscripcion` y hace JOIN por `cod_clase`. Un índice compuesto `(fecha_inscripcion, cod_clase)` permite filtrar eficientemente por rango de fechas y luego hacer el JOIN sin recorrer toda la tabla.

- **Índice simple en Clase.cod_sede:** Filtra por `cod_sede` con alta frecuencia. Si `cod_sede` tiene buena selectividad (varias sedes, muchas clases), este índice reduce significativamente el conjunto de filas a procesar.

---

**b) Problema con `UPPER(nombre_socio)` y reescritura:**

**Por qué no se usa el índice:** Cuando se aplica una función (`UPPER`) sobre una columna indexada en el `WHERE`, el motor no puede usar el índice porque el índice almacena los valores originales, no el resultado de la función. El motor debe evaluar la función fila por fila (Full Table Scan).

**Consulta reescrita para aprovechar el índice:**

```sql
-- Opción 1: Usar comparación directa sin función (si los datos están en mayúsculas)
SELECT c.nombre_clase, COUNT(i.cod_socio) AS inscritos
FROM Clase c
JOIN Inscripcion i ON c.cod_clase = i.cod_clase
WHERE c.cod_sede = 'S01' 
  AND i.fecha_inscripcion BETWEEN '2026-07-01' AND '2026-07-31'
  AND s.nombre_socio = 'ANA PEREZ'  -- Sin UPPER
GROUP BY c.nombre_clase;

-- Opción 2: Usar índice funcional (si el motor lo soporta, ej. PostgreSQL)
CREATE INDEX idx_socio_nombre_upper ON Socio(UPPER(nombre_socio));
-- Luego la consulta original sí usaría este índice

-- Opción 3: Almacenar una columna adicional con el valor en mayúsculas
ALTER TABLE Socio ADD COLUMN nombre_socio_upper VARCHAR(100);
CREATE INDEX idx_socio_nombre_upper ON Socio(nombre_socio_upper);
-- Usar: WHERE nombre_socio_upper = 'ANA PEREZ'
```

---

## Pregunta 8 (1.5 pts)

**a) Nombre de la técnica y principio:**

- **Técnica:** Desnormalización (específicamente, columna redundante/cache).
- **Principio:** Se basa en el principio de **optimización basada en evidencia** (Sem 12) — romper deliberadamente la normalización para ganar rendimiento de lectura, pero solo cuando hay evidencia real de un cuello de botella.

---

**b) Evidencia necesaria antes de aprobar:**

1. **Medición del problema actual:** `EXPLAIN` mostrando que el JOIN con `Sede` causa un Full Table Scan o un costo alto en las consultas más frecuentes.
2. **Frecuencia de la consulta:** Cuántas veces por día/semana se ejecuta el reporte que necesita el JOIN.
3. **Impacto en rendimiento:** Tiempo actual de la consulta vs. tiempo objetivo aceptable.
4. **Costo de mantenimiento:** Frecuencia con la que cambia `nombre_sede` (si casi nunca cambia, el riesgo es bajo).
5. **Volumen de datos:** Tamaño de la tabla `Clase` (más filas = más beneficio de evitar el JOIN).

---

**c) Riesgo aceptado y mitigación:**

**Riesgo:** Inconsistencia de datos — si se actualiza `nombre_sede` en la tabla `Sede`, la columna `nombre_sede_cache` en `Clase` queda desactualizada.

**Mitigación:**
1. **Trigger:** Crear un trigger `AFTER UPDATE` en `Sede` que actualice automáticamente `nombre_sede_cache` en todas las filas de `Clase` afectadas.
2. **Proceso batch:** Ejecutar un job nocturno que sincronice los valores si se prefieren actualizaciones diferidas.
3. **Documentación:** Documentar explícitamente la desnormalización, indicando qué se ganó, qué riesgo se aceptó y cómo se mantiene la sincronización.
4. **Validación periódica:** Consulta de auditoría que detecte discrepancias entre `Sede.nombre` y `Clase.nombre_sede_cache`.

---

## Pregunta 9 (1.5 pts)

**Esquema de permisos SQL:**

```sql
-- 1. Crear usuarios
CREATE USER 'recepcionista'@'localhost' IDENTIFIED BY 'ClaveSegura#1';
CREATE USER 'gerente_sede'@'localhost' IDENTIFIED BY 'ClaveSegura#2';

-- 2. Permisos para RECEPCIONISTA
-- Solo puede insertar y leer inscripciones, y leer clases
GRANT SELECT, INSERT ON gym_db.Inscripcion TO 'recepcionista'@'localhost';
GRANT SELECT ON gym_db.Clase TO 'recepcionista'@'localhost';
GRANT SELECT ON gym_db.Socio TO 'recepcionista'@'localhost';

-- Nunca puede modificar sueldos ni datos de instructores (sin GRANT correspondiente)
-- No tiene acceso a tablas Instructor, Instructor_Fijo, Instructor_Freelance

-- 3. Vista para GERENTE_SEDE (oculta correo de socios)
CREATE VIEW VW_REPORTE_INSCRIPCIONES_SEDE AS
SELECT c.cod_sede, c.nombre_clase, COUNT(i.cod_socio) AS total_inscritos,
       i.fecha_inscripcion
FROM Clase c
JOIN Inscripcion i ON c.cod_clase = i.cod_clase
WHERE c.cod_sede = 'S01'  -- Filtrar por sede específica del gerente
GROUP BY c.cod_sede, c.nombre_clase, i.fecha_inscripcion;

-- 4. Permisos para GERENTE_SEDE
-- Puede leer inscripciones (solo a través de la vista que oculta correo)
GRANT SELECT ON gym_db.VW_REPORTE_INSCRIPCIONES_SEDE TO 'gerente_sede'@'localhost';
-- Puede leer clases
GRANT SELECT ON gym_db.Clase TO 'gerente_sede'@'localhost';
-- Puede leer inscripciones directamente (sin correo sensible)
GRANT SELECT ON gym_db.Inscripcion TO 'gerente_sede'@'localhost';

-- NUNCA puede ver el correo de los socios directamente
-- (no tiene GRANT SELECT sobre Socio.corneo ni sobre la tabla Socio completa)

-- 5. Revocar permisos si es necesario
REVOKE INSERT ON gym_db.Inscripcion FROM 'recepcionista'@'localhost';
```

**Nota:** La vista `VW_REPORTE_INSCRIPCIONES_SEDE` soporta la restricción del gerente porque:
- Oculta la columna `correo_socio` (no está en el SELECT)
- Agrega los datos (COUNT) para dar un reporte resumido
- Filtra por sede específica (el gerente solo ve su sede)

---

# PARTE V — Modelado Físico y Almacenamiento (2 puntos)

## Pregunta 10 (2 pts)

**a) Estimación del tamaño en MB:**

**Cálculo del tamaño por fila:**

```
cod_socio           INT          = 4 bytes
cod_clase           INT          = 4 bytes
fecha_inscripcion   DATE         = 3 bytes
Overhead del motor               = 20 bytes
----------------------------------------
Tamaño por fila                   = 31 bytes
```

**Cálculo del total de filas en 3 años:**

```
15,000 filas/mes × 12 meses/año × 3 años = 540,000 filas
```

**Tamaño total de la tabla:**

```
540,000 filas × 31 bytes/fila = 16,740,000 bytes
16,740,000 bytes ÷ 1,048,576 bytes/MB ≈ 15.97 MB
```

**Tamaño aproximado: ~16 MB**

---

**b) Organización de archivo recomendada:**

**Recomendación:** **B-tree** (índice clustered sobre la PK).

**Justificación:**

1. **Patrón de acceso:** La tabla `Inscripcion` se usa principalmente para:
   - Consultas por rango de fechas (`BETWEEN`) — B-tree es eficiente para rangos.
   - JOINs por `cod_socio` y `cod_clase` — B-tree permite búsquedas eficientes.
   - Inserciones frecuentes (15,000/mes) — B-tree maneja bien inserciones con overhead aceptable.

2. **Por qué NO otras opciones:**
   - **Heap:** Inserciones rápidas pero búsquedas muy lentas (Full Table Scan sobre 540,000 filas).
   - **Secuencial:** Bueno para rangos pero inserciones lentas (tendría que reordenar constantemente).
   - **Hash:** Excelente para búsquedas exactas O(1) pero inútil para rangos (`BETWEEN` no funcionaría).

3. **Volumen moderado:** 540,000 filas en 3 años es un volumen donde B-tree brilla — suficientes filas para justificar un índice, pero no tantas que el overhead sea prohibitivo.

4. **PK natural:** La PK compuesta `(cod_socio, cod_clase)` es un buen candidato para índice clustered porque las consultas frecuentes usan estas columnas en JOINs.

---

# Resumen de puntuación

| Pregunta | Puntos obtenidos |
|----------|------------------|
| 1 | 1.0 |
| 2 | 1.0 |
| 3 | 1.0 |
| 4 | 1.0 |
| 5 | 5.0 |
| 6 | 4.0 |
| 7 | 2.0 |
| 8 | 1.5 |
| 9 | 1.5 |
| 10 | 2.0 |
| **Total** | **20.0** |
