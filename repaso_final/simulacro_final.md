# 📝 Simulacro de Examen Final

## Diseño de Bases de Datos · UNMSM 2026-I

**Duración sugerida:** 120 minutos
**Puntaje total:** 20 puntos
**Instrucciones:** Resuelve todo sin consultar apuntes. Luego revisa tus respuestas con las soluciones.

---

# PARTE I — Teoría (6 puntos)

## Pregunta 1 (1.5 pts)

Explica los tres niveles de la arquitectura ANSI/SPARC. Para cada nivel indica:
- ¿Qué muestra?
- ¿Cuántas vistas tiene?
- ¿Quién lo usa?
- ¿Qué tipo de independencia de datos proporciona la transformación hacia el nivel adyacente?

**Espacio para responder:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

| Nivel | ¿Qué muestra? | ¿Cuántas vistas? | ¿Quién lo usa? | Independencia |
|-------|---------------|-------------------|-----------------|---------------|
| **Externo** | Vista parcial según necesidades de cada usuario | Múltiples | Usuarios finales, programadores | — |
| **Conceptual** | Toda la BD completa (estructura lógica global) | Una sola | DBA, diseñadores | Externo↔Conceptual = **Independencia lógica** |
| **Interno** | Cómo se almacenan los datos (archivos, índices) | Una sola | DBA, sistema | Conceptual↔Interno = **Independencia física** |

**Independencia lógica:** Modificar el esquema conceptual sin afectar las vistas externas.
**Independencia física:** Modificar el almacenamiento sin afectar el esquema conceptual.

</details>

---

## Pregunta 2 (1.5 pts)

Define y diferencia:
a) Superclave, clave candidata y clave primaria
b) Integridad de entidad e integridad referencial
c) Dependencia funcional parcial y transitiva

**Espacio para responder:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**a)**
- **Superclave:** Cualquier conjunto de atributos que identifica unívocamente cada tupla. Puede tener atributos redundantes.
- **Clave candidata:** Superclave **mínima** — si se quita cualquier atributo, deja de ser superclave.
- **Clave primaria:** Clave candidata **elegida** por el diseñador como medio principal de identificación.

**b)**
- **Integridad de entidad:** La PK nunca puede ser NULL. Garantiza que cada tupla sea identificable.
- **Integridad referencial:** Toda FK debe referirse a una PK existente en la tabla referenciada, o ser NULL. Garantiza que las referencias entre tablas sean válidas.

**c)**
- **Parcial:** Un atributo no-clave depende de **parte** de la PK compuesta (no de toda la PK). Viola 2FN.
- **Transitiva:** Un atributo no-clave depende de la PK **a través** de otro atributo no-clave (X → Y → Z, donde Y no es clave). Viola 3FN.

</details>

---

## Pregunta 3 (1.5 pts)

Dado el siguiente escenario, determina las restricciones de la generalización:

> "En un sistema de transporte público, los VEHÍCULOS pueden ser AUTOBUSES, TAXIS o MOTOS. Un vehículo solo puede pertenecer a una categoría. Todo vehículo registrado debe pertenecer a alguna categoría."

a) ¿Es disjunta o solapada? Justifica.
b) ¿Es total o parcial? Justifica.
c) Si cambiamos el requisito a "un vehículo puede ser taxi y moto a la vez (mototaxi)", ¿cambian las restricciones?

**Espacio para responder:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**a) Disjunta (d):** Un vehículo solo pertenece a UNA categoría — nunca es autobús y taxi al mismo tiempo.

**b) Total:** Todo vehículo registrado DEBE pertenecer a alguna categoría — no puede haber un vehículo sin clasificar.

**Combinación: Total + Disjunta** → Cada vehículo pertenece a **exactamente 1** subtipo.

**c) Si permitimos mototaxi:** La restricción de disjunción cambia de **disjunta (d)** a **solapada (o)**, porque ahora un vehículo puede pertenecer a dos subtipos simultáneamente (taxi + moto). La completitud sigue siendo total.

Nueva combinación: **Total + Solapada** → Cada vehículo pertenece a **al menos 1** subtipo (puede ser varios).

</details>

---

## Pregunta 4 (1.5 pts)

Explica las 6 operaciones fundamentales del álgebra relacional. Para cada una indica: nombre, símbolo, tipo (unaria/binaria) y equivalente SQL.

**Espacio para responder:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

| # | Operación | Símbolo | Tipo | SQL equivalente |
|---|-----------|---------|------|-----------------|
| 1 | **Selección** | σ | Unaria | `WHERE` |
| 2 | **Proyección** | π | Unaria | `SELECT DISTINCT` |
| 3 | **Unión** | ∪ | Binaria | `UNION` |
| 4 | **Diferencia** | − | Binaria | `EXCEPT` / `NOT IN` |
| 5 | **Producto cartesiano** | × | Binaria | `CROSS JOIN` |
| 6 | **Renombramiento** | ρ | Unaria | `AS` |

</details>

---

# PARTE II — Modelado E-R (5 puntos)

## Pregunta 5 (5 pts)

Dado el siguiente caso de negocio, dibuja el diagrama E-R completo:

> **Sistema de Gestión de Conferencias**
>
> Una organización gestiona conferencias académicas. Cada CONFERENCIA tiene un código único, nombre, fecha de inicio y fecha de fin.
>
> Los ASISTENTES se registran con un código único, nombre, correo (único) e institución. Un asistente puede ser PONENTE o OYENTE (nunca ambos, y todo asistente debe ser uno u otro). Los ponentes tienen un campo "tema_principal". Los oyentes tienen un campo "motivo_asistencia".
>
> Cada conferencia tiene múltiples SESIONES. Una sesión se identifica por un número secuencial dentro de cada conferencia (es decir, puede haber sesión #1 de la conferencia A y sesión #1 de la conferencia B). Cada sesión tiene horario y sala.
>
> Los ponentes presentan en sesiones. Un ponente puede presentar en varias sesiones, y una sesión puede tener varios ponentes. Se registra el título de cada presentación.
>
> Los asistentes pueden inscribirse en múltiples conferencias, y una conferencia puede tener muchos asistentes. Se registra la fecha de inscripción.

Identifica:
- Todas las entidades (fuertes y débiles)
- Todos los atributos con sus tipos (simple, compuesto, multivaluado, clave)
- Todas las relaciones con cardinalidad y participación
- Generalización/especialización con restricciones
- Restricciones estructurales (mín, máx) donde sea relevante

**Espacio para responder:**

```
Tu respuesta aquí (describe el diagrama)
```

<details>
<summary><strong>Solución</strong></summary>

**Entidades fuertes:**
- CONFERENCIA(#cod_conferencia, *nombre, *fecha_inicio, *fecha_fin)
- ASISTENTE(#cod_asistente, *nombre, *correo [UNIQUE], *institución)

**Entidad débil:**
- SESION(num_sesion [clave parcial/discriminante], *horario, *sala) — depende de CONFERENCIA

**Generalización:**
- ASISTENTE → PONENTE, OYENTE
  - PONENTE: tema_principal
  - OYENTE: motivo_asistencia
  - Restricciones: **Disjunta + Total** (exactamente 1 subtipo)

**Relaciones:**
1. CONFERENCIA ═══ tiene ═══ SESION: **1:N**, participación total de SESION (entidad débil)
2. PONENTE ─── presenta_en ─── SESION: **M:N**, atributo: titulo_presentacion
3. ASISTENTE ─── se_inscribe ─── CONFERENCIA: **M:N**, atributo: fecha_inscripcion

**Restricciones (mín, máx):**
- CONFERENCIA (1,N) tiene SESION — cada conferencia tiene al menos 1 sesión
- SESION (1,1) pertenece a CONFERENCIA — cada sesión pertenece a exactamente 1 conferencia
- PONENTE (0,N) presenta en SESION — un ponente puede no presentar aún
- SESION (1,N) tiene PONENTE — cada sesión tiene al menos 1 ponente

</details>

---

# PARTE III — Transformación y SQL (5 puntos)

## Pregunta 6 (2.5 pts)

Transforma el diagrama E-R de la Pregunta 5 a esquema relacional. Indica PK, FK y restricciones.

**Espacio para responder:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

```
-- Regla 1: Entidades fuertes
CONFERENCIA (cod_conferencia PK, nombre NOT NULL, fecha_inicio NOT NULL, fecha_fin)
ASISTENTE (cod_asistente PK, nombre NOT NULL, correo UNIQUE NOT NULL, institucion)

-- Regla 7: Generalización (disjunta, total)
PONENTE (cod_asistente PK FK→ASISTENTE, tema_principal)
OYENTE (cod_asistente PK FK→ASISTENTE, motivo_asistencia)

-- Regla 2: Entidad débil
SESION (cod_conferencia FK→CONFERENCIA, num_sesion,
        horario, sala,
        PK(cod_conferencia, num_sesion))

-- Regla 5: M:N (Ponente-Sesion)
PRESENTACION (cod_asistente FK→PONENTE,
              cod_conferencia, num_sesion,
              titulo_presentacion,
              PK(cod_asistente, cod_conferencia, num_sesion),
              FK(cod_conferencia, num_sesion) → SESION)

-- Regla 5: M:N (Asistente-Conferencia)
INSCRIPCION (cod_asistente FK→ASISTENTE,
             cod_conferencia FK→CONFERENCIA,
             fecha_inscripcion,
             PK(cod_asistente, cod_conferencia))
```

**Total: 7 tablas.**

</details>

---

## Pregunta 7 (2.5 pts)

Escribe las sentencias CREATE TABLE para el esquema de la Pregunta 6. Incluye todas las restricciones (PK, FK, CHECK, NOT NULL, UNIQUE) y define ON DELETE/ON UPDATE donde corresponda.

```sql
-- Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

```sql
-- 1. Conferencia (sin dependencias)
CREATE TABLE Conferencia (
    cod_conferencia INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(200) NOT NULL,
    fecha_inicio DATE NOT NULL,
    fecha_fin DATE,
    CONSTRAINT chk_fechas CHECK (fecha_fin IS NULL OR fecha_fin >= fecha_inicio)
);

-- 2. Asistente (sin dependencias)
CREATE TABLE Asistente (
    cod_asistente INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(100) NOT NULL,
    correo VARCHAR(100) UNIQUE NOT NULL,
    institucion VARCHAR(100)
);

-- 3. Ponente (subtipo, PK=FK)
CREATE TABLE Ponente (
    cod_asistente INT PRIMARY KEY,
    tema_principal VARCHAR(200),
    CONSTRAINT fk_ponente_asistente
        FOREIGN KEY (cod_asistente) REFERENCES Asistente(cod_asistente)
        ON DELETE CASCADE
);

-- 4. Oyente (subtipo, PK=FK)
CREATE TABLE Oyente (
    cod_asistente INT PRIMARY KEY,
    motivo_asistencia TEXT,
    CONSTRAINT fk_oyente_asistente
        FOREIGN KEY (cod_asistente) REFERENCES Asistente(cod_asistente)
        ON DELETE CASCADE
);

-- 5. Sesion (entidad débil, PK compuesta)
CREATE TABLE Sesion (
    cod_conferencia INT,
    num_sesion INT,
    horario DATETIME,
    sala VARCHAR(50),
    PRIMARY KEY (cod_conferencia, num_sesion),
    CONSTRAINT fk_sesion_conferencia
        FOREIGN KEY (cod_conferencia) REFERENCES Conferencia(cod_conferencia)
        ON DELETE CASCADE
);

-- 6. Presentacion (M:N Ponente-Sesion)
CREATE TABLE Presentacion (
    cod_asistente INT,
    cod_conferencia INT,
    num_sesion INT,
    titulo_presentacion VARCHAR(300) NOT NULL,
    PRIMARY KEY (cod_asistente, cod_conferencia, num_sesion),
    CONSTRAINT fk_present_ponente
        FOREIGN KEY (cod_asistente) REFERENCES Ponente(cod_asistente)
        ON DELETE CASCADE,
    CONSTRAINT fk_present_sesion
        FOREIGN KEY (cod_conferencia, num_sesion)
        REFERENCES Sesion(cod_conferencia, num_sesion)
        ON DELETE CASCADE
);

-- 7. Inscripcion (M:N Asistente-Conferencia)
CREATE TABLE Inscripcion (
    cod_asistente INT,
    cod_conferencia INT,
    fecha_inscripcion DATE NOT NULL,
    PRIMARY KEY (cod_asistente, cod_conferencia),
    CONSTRAINT fk_inscr_asistente
        FOREIGN KEY (cod_asistente) REFERENCES Asistente(cod_asistente)
        ON DELETE CASCADE,
    CONSTRAINT fk_inscr_conferencia
        FOREIGN KEY (cod_conferencia) REFERENCES Conferencia(cod_conferencia)
        ON DELETE CASCADE
);
```

</details>

---

# PARTE IV — Normalización (4 puntos)

## Pregunta 8 (4 pts)

Normaliza la siguiente tabla hasta 3FN. Muestra CADA paso (identificar DF, verificar cada FN, descomponer).

```
REGISTRO_ACADEMICO (
    cod_alumno, nombre_alumno, correo_alumno,
    cod_escuela, nombre_escuela, director_escuela,
    cod_curso, nombre_curso, creditos,
    cod_profesor, nombre_profesor,
    nota, ciclo
)

PK = (cod_alumno, cod_curso, ciclo)
```

Dependencias funcionales:
```
cod_alumno → nombre_alumno, correo_alumno, cod_escuela
cod_escuela → nombre_escuela, director_escuela
cod_curso → nombre_curso, creditos, cod_profesor
cod_profesor → nombre_profesor
{cod_alumno, cod_curso, ciclo} → nota
```

a) ¿En qué FN está actualmente? Justifica.
b) Llévala a 2FN. ¿Qué dependencias eliminaste?
c) Llévala a 3FN. ¿Qué dependencias eliminaste?
d) Escribe el esquema final en notación formal.

**Espacio para responder:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**a) ¿En qué FN está?**

- 1FN: ✅ Valores atómicos.
- 2FN: ❌ Hay dependencias **parciales**:
  - `cod_alumno → nombre_alumno, correo_alumno, cod_escuela` (depende de solo parte de la PK)
  - `cod_curso → nombre_curso, creditos, cod_profesor` (depende de solo parte de la PK)

**Está en 1FN, no en 2FN.**

---

**b) 1FN → 2FN: eliminar dependencias parciales**

Separamos lo que depende de cada parte de la PK:

```
ALUMNO (cod_alumno PK, nombre_alumno, correo_alumno, cod_escuela, nombre_escuela, director_escuela)
CURSO (cod_curso PK, nombre_curso, creditos, cod_profesor, nombre_profesor)
REGISTRO (cod_alumno FK, cod_curso FK, ciclo, nota, PK(cod_alumno, cod_curso, ciclo))
```

Dependencias parciales eliminadas:
- `cod_alumno → nombre_alumno, correo_alumno, cod_escuela`
- `cod_curso → nombre_curso, creditos, cod_profesor`

✅ Ahora en 2FN.

---

**c) 2FN → 3FN: eliminar dependencias transitivas**

En ALUMNO: `cod_alumno → cod_escuela → nombre_escuela, director_escuela` (transitiva)
En CURSO: `cod_curso → cod_profesor → nombre_profesor` (transitiva)

```
ALUMNO (cod_alumno PK, nombre_alumno, correo_alumno, cod_escuela FK)
ESCUELA (cod_escuela PK, nombre_escuela, director_escuela)
CURSO (cod_curso PK, nombre_curso, creditos, cod_profesor FK)
PROFESOR (cod_profesor PK, nombre_profesor)
REGISTRO (cod_alumno FK, cod_curso FK, ciclo, nota, PK(cod_alumno, cod_curso, ciclo))
```

Dependencias transitivas eliminadas:
- `cod_escuela → nombre_escuela, director_escuela`
- `cod_profesor → nombre_profesor`

✅ Ahora en 3FN.

---

**d) Esquema final (3FN):**

```
ESCUELA (cod_escuela PK, nombre_escuela NOT NULL, director_escuela)
PROFESOR (cod_profesor PK, nombre_profesor NOT NULL)
ALUMNO (cod_alumno PK, nombre_alumno NOT NULL, correo_alumno UNIQUE, cod_escuela FK→ESCUELA)
CURSO (cod_curso PK, nombre_curso NOT NULL, creditos, cod_profesor FK→PROFESOR)
REGISTRO (cod_alumno FK→ALUMNO, cod_curso FK→CURSO, ciclo, nota, PK(cod_alumno, cod_curso, ciclo))
```

**5 tablas en 3FN** (de 1 tabla original).

</details>

---

# Tabla de puntuación

| Pregunta | Tema | Puntos |
|----------|------|--------|
| 1 | ANSI/SPARC | 1.5 |
| 2 | Definiciones | 1.5 |
| 3 | Generalización | 1.5 |
| 4 | Álgebra relacional | 1.5 |
| 5 | Diagrama E-R | 5.0 |
| 6 | Transformación | 2.5 |
| 7 | SQL DDL | 2.5 |
| 8 | Normalización | 4.0 |
| **Total** | | **20.0** |

---

# Criterios de autoevaluación

| Nota | Rango | Interpretación |
|------|-------|----------------|
| 18-20 | Excelente | Dominas el curso completamente |
| 15-17 | Bueno | Conocimiento sólido con algunas brechas |
| 12-14 | Regular | Necesitas reforzar temas específicos |
| 9-11 | Insuficiente | Revisa las semanas donde fallaste |
| < 9 | Crítico | Repasa desde el principio con las guías semanales |

---

# Después del simulacro

1. **Marca los temas donde fallaste** y vuelve a estudiar esas semanas específicas.
2. **Repite los ejercicios de práctica** de las semanas problemáticas.
3. **Usa el cheatsheet** como referencia rápida, pero intenta resolver sin él primero.
4. **Revisa el catálogo de errores frecuentes** para evitar los mismos problemas.
