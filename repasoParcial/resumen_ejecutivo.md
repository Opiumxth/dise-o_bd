# 📋 Resumen Ejecutivo y Material Final de Repaso

## Diseño de Base de Datos · UNMSM 2026-I · Examen Parcial (Semana 8)

---

# 1. RESUMEN EJECUTIVO DEL CURSO

El curso recorre el **ciclo completo del diseño de bases de datos**, desde los fundamentos conceptuales hasta la implementación en SQL/MySQL:

| Fase | Semanas | Contenido |
|------|---------|-----------|
| **Fundamentos** | 1-2 | Dato vs información, SA vs BD, DBMS, Arquitectura ANSI/SPARC, independencia de datos |
| **Modelado Conceptual** | 3-4 | Modelo E-R (entidades, atributos, relaciones, cardinalidad, participación, entidades débiles) + E-R Extendido (generalización/especialización, agregación) |
| **Modelado Lógico** | 5 | Modelo Relacional (relaciones, tuplas, claves, restricciones de integridad) |
| **Implementación** | 6-7 | DDL (CREATE, ALTER, DROP, restricciones en SQL) + DML (SELECT, INSERT, UPDATE, DELETE, JOINs, subconsultas, GROUP BY/HAVING) |

> **El examen parcial cubre la Unidad II** (semanas 1-8) y vale **30% de la nota final**.

---

# 2. HOJA DE REPASO RÁPIDO (15-20 minutos antes del examen)

## ⚡ Los 20 conceptos que DEBES tener claros

1. **Dato** = hecho aislado → **Información** = dato procesado con significado
2. **Redundancia → Inconsistencia → Pérdida de integridad** (cadena de problemas)
3. **BD ventajas sobre SA:** menos redundancia, integridad, seguridad, concurrencia, recuperación
4. **DBMS** = software que gestiona acceso a la BD (MySQL, Oracle, PostgreSQL)
5. **Esquema** = diseño (no cambia) ≠ **Instancia** = datos en un momento (cambia siempre)
6. **Independencia lógica** = apps no se afectan por cambios en estructura lógica
7. **Independencia física** = estructura lógica no se afecta por cambios en almacenamiento
8. **ANSI/SPARC:** Externo (vistas usuario) → Conceptual (toda la BD) → Interno (almacenamiento)
9. **Entidad fuerte** = tiene PK propia | **Entidad débil** = depende de propietaria, tiene clave parcial
10. **Cardinalidad:** 1:1, 1:N, M:N | **Participación:** Total (═══) o Parcial (───)
11. **(mín, máx):** mín=0 → parcial, mín>0 → total
12. **Especialización** = top-down (diferencias) | **Generalización** = bottom-up (similitudes)
13. **Disjunto (d)** = máximo 1 subtipo | **Solapado (o)** = puede estar en varios
14. **Total** = DEBE pertenecer a algún subtipo | **Parcial** = puede no pertenecer
15. **Agregación** = tratar una relación como entidad para relacionarla con otra
16. **Claves:** Superclave ⊃ Candidata (mínima) → Primaria (elegida) | Foránea → referencia PK de otra tabla
17. **PK nunca NULL** (integridad de entidad) | **FK debe referenciar PK existente** (integridad referencial)
18. **WHERE** filtra filas (ANTES de agrupar) | **HAVING** filtra grupos (DESPUÉS)
19. **INNER JOIN** = solo matches | **LEFT JOIN** = todo de la izquierda + matches
20. **Subtipos en SQL:** la PK del subtipo ES TAMBIÉN FK al supertipo

## ⚡ Fórmulas y Notaciones

```
Promedio Final = 0.3 × EP + 0.4 × EC + 0.3 × EF

Esquema de relación: R(A1, A2, ..., An)
Clave primaria de entidad débil = PK_propietaria + clave_parcial

CREATE TABLE subtipo (
    pk TIPO PRIMARY KEY REFERENCES supertipo,
    atributo_propio TIPO
);
```

## ⚡ Patrones SQL que debes escribir dormido

```sql
-- Crear tabla con todas las restricciones
CREATE TABLE empleado (
    dni CHAR(8) PRIMARY KEY,
    nombre VARCHAR(30) NOT NULL,
    jefe CHAR(8) REFERENCES empleado(dni),
    salario DECIMAL(10,2) CHECK (salario > 0),
    dpto INT NOT NULL REFERENCES departamento(codigo)
);

-- JOIN + GROUP BY + HAVING
SELECT d.nombre, COUNT(*) AS total, AVG(e.salario)
FROM empleado e
JOIN departamento d ON e.dpto = d.codigo
GROUP BY d.codigo, d.nombre
HAVING AVG(e.salario) > 3000
ORDER BY total DESC;

-- Subconsulta
SELECT nombre FROM empleado
WHERE salario > (SELECT AVG(salario) FROM empleado);
```

---

# 3. CONCEPTOS MÁS IMPORTANTES A DOMINAR

## Prioridad ALTA (casi seguro en el examen)
- [ ] Dibujar un diagrama E-R completo con cardinalidades y participaciones
- [ ] Diferenciar entidad fuerte vs débil y construir la PK de una entidad débil
- [ ] Escribir CREATE TABLE con PK, FK, CHECK, UNIQUE, NOT NULL
- [ ] Escribir consultas con JOIN + GROUP BY + HAVING
- [ ] Explicar los 3 niveles ANSI/SPARC
- [ ] Restricciones del modelo relacional (4 tipos)
- [ ] Generalización/especialización con restricciones (disjunto/solapado + total/parcial)

## Prioridad MEDIA
- [ ] Implementar supertipos/subtipos en SQL
- [ ] Subconsultas (en WHERE, FROM, SELECT)
- [ ] Diferencia WHERE vs HAVING
- [ ] ON DELETE CASCADE vs SET NULL vs RESTRICT
- [ ] Agregación en E-R extendido

## Prioridad BAJA (pero no descartar)
- [ ] Historia de BD (Codd 1970, Chen 1975, SQL estándar 1980s)
- [ ] Clasificación de DBMS (libres, comerciales)
- [ ] Operadores ANY/ALL en subconsultas
- [ ] Funciones de grupo anidadas

---

# 4. CHEAT SHEET — Modelos, Reglas y Procedimientos

## Notación del Modelo E-R

| Símbolo | Significado |
|---------|-------------|
| `▭` Rectángulo | Entidad fuerte |
| `▭▭` Doble rectángulo | Entidad débil |
| `◇` Rombo | Relación |
| `◇◇` Doble rombo | Relación identificadora (de entidad débil) |
| `○` Óvalo | Atributo |
| `○○` Doble óvalo | Atributo multivaluado |
| `○̇` Óvalo punteado | Atributo derivado |
| `___` Subrayado | Atributo clave |
| `_ _ _` Subrayado punteado | Clave parcial (discriminante) |
| ─── Línea simple | Participación parcial |
| ═══ Doble línea | Participación total |

## Cardinalidades

| Notación | Lectura |
|----------|---------|
| `1 ─── 1` | Uno a uno |
| `1 ─── N` | Uno a muchos |
| `M ─── N` | Muchos a muchos |
| `(0,1)` | Parcial, máximo 1 |
| `(1,1)` | Total, exactamente 1 |
| `(0,N)` | Parcial, sin límite |
| `(1,N)` | Total, al menos 1 |

## Restricciones del Modelo Relacional

| # | Restricción | Regla |
|---|-------------|-------|
| 1 | **Dominio** | Valores atómicos, dentro del tipo definido |
| 2 | **Clave** | No pueden existir dos tuplas idénticas |
| 3 | **Integridad de Entidad** | PK ≠ NULL |
| 4 | **Integridad Referencial** | FK debe referenciar PK existente (o ser NULL si participación parcial) |

## Proceso: De E-R a SQL

```
1. Cada ENTIDAD FUERTE → CREATE TABLE con PK
2. Cada ENTIDAD DÉBIL → CREATE TABLE con PK = PK_propietaria + discriminante + FK
3. Cada RELACIÓN 1:1 → FK en cualquiera de las dos tablas (preferir la de participación total)
4. Cada RELACIÓN 1:N → FK en el lado "muchos" (N)
5. Cada RELACIÓN M:N → Tabla intermedia con dos FK (PK compuesta)
6. Cada GENERALIZACIÓN → Supertipo como tabla + Subtipos con PK=FK al supertipo
7. Cada ATRIBUTO MULTIVALUADO → Tabla separada con FK a la entidad
```

## Sintaxis SQL Esencial

```sql
-- DDL
CREATE TABLE t (col TIPO [restricciones], ...);
ALTER TABLE t ADD COLUMN col TIPO;
ALTER TABLE t MODIFY COLUMN col NUEVO_TIPO;
ALTER TABLE t CHANGE COLUMN old new TIPO;
ALTER TABLE t DROP COLUMN col;
ALTER TABLE t RENAME TO nuevo;
DROP TABLE t;

-- Restricciones
PRIMARY KEY (col, ...)
FOREIGN KEY (col) REFERENCES tabla(col) [ON DELETE CASCADE|SET NULL|RESTRICT]
UNIQUE (col)
CHECK (condición)
NOT NULL
DEFAULT valor

-- DML
INSERT INTO t (cols) VALUES (vals);
UPDATE t SET col=val WHERE condición;
DELETE FROM t WHERE condición;
SELECT cols FROM t [JOIN t2 ON ...] [WHERE ...] [GROUP BY ...] [HAVING ...] [ORDER BY ...];
```

---

## Preguntas de recuperación

1. **¿Qué problema resuelve** seguir el ciclo completo de diseño (requisitos → E-R → relacional → SQL) en lugar de saltar directamente a escribir CREATE TABLE? ¿Qué errores concretos se previenen?

2. **¿Cuál es la diferencia entre** el diseño conceptual y el diseño lógico? Si le muestras a un cliente un diagrama E-R y un esquema relacional, ¿cuál entendería mejor y por qué?

3. **¿Qué ocurriría si** diseñaras un sistema sin normalizar y con el tiempo acumularas millones de registros? Describe cómo se manifestarían las anomalías de inserción, actualización y borrado en ese escenario.

4. **¿Cómo conectarías** los conceptos de redundancia (Semana 1), integridad referencial (Semana 5) y normalización (Semana 11 en el curso completo) en una explicación coherente sobre la calidad de un diseño de BD?

5. **¿Cuándo se justifica** usar `ON DELETE CASCADE` frente a `ON DELETE SET NULL` o `ON DELETE RESTRICT`? Relaciona tu respuesta con los conceptos de participación total/parcial del modelo E-R.

6. **Si tuvieras que defender tu diseño de BD ante un equipo técnico**, ¿qué argumentos usarías para justificar cada decisión de modelado: la elección de entidades, las cardinalidades, la ubicación de las FK y las restricciones CHECK?

---

# 5. SIMULACRO DE EXAMEN

## Pregunta 1 (4 pts) — Teoría

**a)** Explique los tres niveles de la arquitectura ANSI/SPARC y qué tipo de independencia de datos proporciona cada transformación entre niveles. **(2 pts)**

**b)** Defina integridad de entidad e integridad referencial. Dé un ejemplo de violación de cada una. **(2 pts)**

### ✅ Respuesta 1a:
- **Nivel Externo:** Cercano a los usuarios. Cada usuario/grupo tiene su propia vista parcial de la BD. Múltiples esquemas externos.
- **Nivel Conceptual:** Representación completa de toda la BD. Una sola vista conceptual. "Los datos tal como son."
- **Nivel Interno:** Cercano al almacenamiento. Define cómo se almacenan físicamente los datos (archivos, índices, secuencias).
- **Transformación Externo↔Conceptual:** Proporciona **independencia lógica** (cambiar la estructura conceptual sin afectar las vistas externas).
- **Transformación Conceptual↔Interno:** Proporciona **independencia física** (cambiar el almacenamiento sin afectar la estructura conceptual).

### ✅ Respuesta 1b:
- **Integridad de entidad:** La clave primaria nunca puede ser NULL. Violación: `INSERT INTO Empleado VALUES (NULL, 'López', ...)` — el codEm es NULL.
- **Integridad referencial:** Una FK debe referenciar una PK existente. Violación: `INSERT INTO Empleado (..., nDep=9)` cuando no existe departamento con numDep=9.

---

## Pregunta 2 (6 pts) — Modelado E-R

**Modele el siguiente caso con un diagrama E-R completo:**

> Una clínica veterinaria atiende mascotas. Cada mascota pertenece obligatoriamente a un dueño. Un dueño puede tener varias mascotas. Los veterinarios atienden mascotas en consultas, registrando la fecha y diagnóstico. Un veterinario puede atender muchas mascotas y una mascota puede ser atendida por varios veterinarios. Algunas mascotas tienen un historial de vacunas (entidad débil con nombre de vacuna y fecha).

**Identifique:** entidades, atributos, claves, relaciones, cardinalidades, participaciones, entidades débiles.

### ✅ Respuesta 2:

**Entidades fuertes:** DUEÑO(#dni, *nombre, *teléfono), MASCOTA(#codMascota, *nombre, *especie, *raza), VETERINARIO(#codVet, *nombre, *especialidad)

**Entidad débil:** VACUNA(*nombreVacuna, *fechaVacuna) — clave parcial: (nombreVacuna, fechaVacuna). PK = codMascota + nombreVacuna + fechaVacuna

**Relaciones:**
- DUEÑO ═══ tiene (1:N) ─── MASCOTA → Participación total de MASCOTA (toda mascota tiene dueño)
- VETERINARIO ─── atiende (M:N) ─── MASCOTA → atributos de relación: fecha, diagnóstico
- MASCOTA ═══ registra (1:N) ═══ VACUNA → Participación total de VACUNA (entidad débil)

---

## Pregunta 3 (5 pts) — E-R Extendido + Modelo Relacional

**a)** En el modelo anterior, suponga que las mascotas pueden ser PERRO o GATO (especialización). Los perros tienen atributo "raza_pura" (boolean) y los gatos "indoor" (boolean). Una mascota puede ser solo perro o gato. Toda mascota debe ser una u otra. ¿Qué restricciones aplican? **(2 pts)**

**b)** Convierta el modelo E-R completo a esquemas relacionales, indicando PK, FK y restricciones. **(3 pts)**

### ✅ Respuesta 3a:
- **Disjunta:** Una mascota es PERRO o GATO, nunca ambos → restricción `d`
- **Total:** Toda mascota DEBE ser perro o gato → restricción total
- Combinación: **Total + Disjunta** → toda mascota pertenece a exactamente UN subtipo

### ✅ Respuesta 3b:
```sql
DUEÑO (dni PK, nombre NOT NULL, teléfono)
MASCOTA (codMascota PK, nombre NOT NULL, especie, raza, dni_dueño FK→DUEÑO NOT NULL)
VETERINARIO (codVet PK, nombre NOT NULL, especialidad)
CONSULTA (codVet FK→VETERINARIO, codMascota FK→MASCOTA, fecha, diagnóstico, PK(codVet, codMascota, fecha))
VACUNA (codMascota FK→MASCOTA, nombreVacuna, fechaVacuna, PK(codMascota, nombreVacuna, fechaVacuna))
PERRO (codMascota PK FK→MASCOTA, raza_pura BOOLEAN)
GATO (codMascota PK FK→MASCOTA, indoor BOOLEAN)
```

---

## Pregunta 4 (5 pts) — SQL

**a)** Escriba el CREATE TABLE para MASCOTA y VACUNA con todas las restricciones. **(2 pts)**

**b)** Escriba una consulta que muestre el nombre de cada veterinario y la cantidad de mascotas distintas que ha atendido, solo para los que han atendido más de 3 mascotas. **(1.5 pts)**

**c)** Escriba una consulta que muestre las mascotas que han sido atendidas por todos los veterinarios que tienen especialidad = 'Cirugía'. **(1.5 pts)**

### ✅ Respuesta 4a:
```sql
CREATE TABLE Mascota (
    codMascota INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(50) NOT NULL,
    especie VARCHAR(30),
    raza VARCHAR(50),
    dni_dueño CHAR(8) NOT NULL,
    CONSTRAINT fk_mascota_dueño
        FOREIGN KEY (dni_dueño)
        REFERENCES Dueño(dni)
        ON DELETE RESTRICT
);

CREATE TABLE Vacuna (
    codMascota INT NOT NULL,
    nombreVacuna VARCHAR(50) NOT NULL,
    fechaVacuna DATE NOT NULL,
    PRIMARY KEY (codMascota, nombreVacuna, fechaVacuna),
    CONSTRAINT fk_vacuna_mascota
        FOREIGN KEY (codMascota)
        REFERENCES Mascota(codMascota)
        ON DELETE CASCADE
);
```

### ✅ Respuesta 4b:
```sql
SELECT v.nombre, COUNT(DISTINCT c.codMascota) AS total_mascotas
FROM Veterinario v
JOIN Consulta c ON v.codVet = c.codVet
GROUP BY v.codVet, v.nombre
HAVING COUNT(DISTINCT c.codMascota) > 3;
```

### ✅ Respuesta 4c:
```sql
SELECT m.nombre
FROM Mascota m
JOIN Consulta c ON m.codMascota = c.codMascota
JOIN Veterinario v ON c.codVet = v.codVet
WHERE v.especialidad = 'Cirugía'
GROUP BY m.codMascota, m.nombre
HAVING COUNT(DISTINCT v.codVet) = (
    SELECT COUNT(*) FROM Veterinario WHERE especialidad = 'Cirugía'
);
```

---

# 6. LO MÁS PROBABLE QUE PREGUNTE EL PROFESOR

> Basado en el análisis del sílabo, materiales de clase, laboratorios y la estructura de evaluación del Prof. Espinoza Domínguez.

## 🔴 Casi seguro (probabilidad > 80%)

1. **Diagrama E-R completo a partir de un caso de negocio** — El profesor enfatiza casos prácticos y el aula invertida. Espera que dibujes entidades, atributos, relaciones, cardinalidades y participaciones.

2. **Escribir CREATE TABLE con restricciones (PK, FK, CHECK, UNIQUE)** — Los laboratorios (Lab5) se centran exactamente en esto. El esquema DEPARTAMENTO-EMPLEADO con FK auto-referencial es un patrón favorito.

3. **Consultas con JOIN + GROUP BY + HAVING** — El Lab5 practica exactamente este patrón (conteo de alumnos por curso, carga académica de profesores).

4. **Identificar y explicar restricciones del modelo relacional** — Integridad de entidad e integridad referencial con ejemplos de violación son temas recurrentes en las diapositivas.

## 🟡 Muy probable (probabilidad 50-80%)

5. **Generalización/Especialización con restricciones** — Clasificar como disjunto/solapado y total/parcial. Implementar en SQL (PK que es también FK).

6. **Arquitectura ANSI/SPARC** — Describir los 3 niveles y los tipos de independencia.

7. **Transformar un E-R a esquema relacional** — Siguiendo el proceso: entidad→tabla, relación M:N→tabla intermedia, etc.

8. **Entidades débiles** — Identificar cuándo una entidad es débil, su clave parcial, y cómo formar su PK compuesta.

## 🟢 Posible (probabilidad 30-50%)

9. **Subconsultas** — Especialmente subconsultas en WHERE con operadores de comparación.

10. **ON DELETE CASCADE vs SET NULL** — Explicar qué pasa al borrar un registro padre.

11. **Agregación** — Cuándo y por qué usar agregación en E-R extendido.

12. **Diferencia dato vs información** — Pregunta rápida conceptual.

## 💡 Consejos Finales del Profesor (inferidos)

- El profesor valora el **diseño basado en casos reales** — practica con escenarios de empresa.
- Usa **herramientas como Lucidchart y Visual Paradigm** para diagramas E-R → familiarízate con la notación.
- El examen es **evaluación escrita** → practica escribir SQL a mano.
- Las **prácticas calificadas y quizzes** reflejan el estilo del examen → revisa tus prácticas pasadas.
- **MySQL** es el DBMS del curso → las sintaxis específicas de MySQL (AUTO_INCREMENT, etc.) son las que debes usar.

---

> [!TIP]
> **Estrategia de examen:** Lee TODAS las preguntas primero. Empieza por las que dominas para asegurar puntos. En diagramas E-R, identifica primero las entidades, luego las relaciones, y finalmente las restricciones. En SQL, escribe la estructura básica (SELECT-FROM-WHERE) y luego agrega JOIN, GROUP BY, HAVING según necesites.

---

*Material generado a partir del análisis completo de: sílabo, 7 PDFs de teoría, 2 scripts SQL de laboratorio, guía de monografía y guía de proyecto final del curso Diseño de Base de Datos — UNMSM 2026-I.*
