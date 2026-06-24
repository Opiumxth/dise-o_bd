# Semana 01 — Introducción a Bases de Datos

## Diseño de Bases de Datos · UNMSM 2026-I

---

# Objetivos

- Distinguir con precisión entre dato e información.
- Comprender los problemas fundamentales de los sistemas de archivos.
- Explicar las ventajas del enfoque de bases de datos.
- Conocer la evolución histórica de las BD y los hitos más importantes.
- Definir redundancia, consistencia e integridad y su relación causal.

---

# Conceptos clave

| Concepto | Definición |
|----------|------------|
| **Dato** | Hecho conocido que se puede registrar. No tiene significado por sí solo |
| **Información** | Dato procesado, organizado y con significado útil para el destinatario |
| **Redundancia** | Existencia de datos duplicados que pueden causar inconsistencia |
| **Consistencia** | Garantía de que la información sea uniforme, precisa y confiable en todos los sistemas |
| **Integridad** | Garantía de exactitud y fiabilidad de la información |
| **Base de datos** | Conjunto estructurado y centralizado de datos almacenados sistemáticamente, organizados en base a un modelo de datos |
| **Sistema de archivos** | Estructura que organiza información guardada en una unidad de almacenamiento |

---

# Explicación detallada

## 1. Dato vs. Información

Esta distinción es el punto de partida de todo el curso y aparece en casi todo examen.

Un **dato** es un valor aislado sin contexto: `30`, `"rojo"`, `25/10/2025`. No dice nada por sí solo.

La **información** es lo que obtenemos cuando procesamos y organizamos datos para que tengan significado: *"Hubo 30 autos rojos en el estacionamiento el 25/10/2025"*.

### Propiedades de la información

| Propiedad | Dimensión | Pregunta que responde |
|-----------|-----------|----------------------|
| **Relevancia** | Valor | ¿Es importante para el destinatario? |
| **Vigencia** | Espacio-tiempo | ¿Es actual o desfasada? |
| **Validez** | Emisor | ¿El emisor es fiable? |
| **Valor** | Activo intangible | ¿Cuánto vale esta información? |

## 2. La cadena causal: Redundancia → Inconsistencia → Pérdida de integridad

Este es uno de los conceptos más importantes del curso. Entiéndelo como una reacción en cadena:

```mermaid
flowchart LR
    A["🚫 Redundancia<br/>(datos duplicados)"] -->|"provoca"| B["⚠️ Inconsistencia<br/>(datos contradictorios)"]
    B -->|"destruye"| C["💀 Pérdida de integridad<br/>(datos no confiables)"]
    style A fill:#ff6b6b,color:#fff
    style B fill:#ffd93d,color:#333
    style C fill:#333,color:#fff
```

**Ejemplo concreto:** Si guardamos la dirección de un cliente en la tabla de pedidos *y también* en la tabla de clientes (redundancia), cuando el cliente se muda y solo actualizamos una tabla, la otra queda desactualizada (inconsistencia). Ahora no sabemos cuál es la dirección real (pérdida de integridad).

**Regla de oro:** Evitando la redundancia → se garantiza la consistencia → se asegura la integridad.

## 3. Sistemas de archivos vs. Bases de datos

### Problemas del Sistema de Archivos (SA)

Los SA fueron la primera forma de organizar datos en computadoras. Presentan 7 problemas fundamentales:

1. **Redundancia e inconsistencia** — Los mismos datos se almacenan en múltiples archivos con formatos diferentes
2. **Problemas de integridad** — No hay mecanismos automáticos para garantizar reglas de negocio
3. **Dificultad de acceso** — Anomalías de inserción, borrado y actualización
4. **Aislamiento de datos** — Formatos de archivos incompatibles entre aplicaciones
5. **Problemas de recuperación** — No hay mecanismos automáticos de backup/recovery
6. **Anomalías de concurrencia** — Múltiples usuarios modificando el mismo archivo
7. **Problemas de seguridad** — Control de acceso limitado al nivel del sistema operativo

### Ventajas del enfoque de BD

Las bases de datos resuelven **cada uno** de estos problemas:

| Problema del SA | Solución de la BD |
|----------------|-------------------|
| Redundancia | Diseño normalizado, datos centralizados |
| Inconsistencia | Un solo punto de verdad (single source of truth) |
| Integridad | Restricciones definidas en el esquema (PK, FK, CHECK) |
| Aislamiento | DBMS como intermediario universal |
| Recuperación | Mecanismos de backup/recovery automáticos |
| Concurrencia | Control de transacciones (ACID) |
| Seguridad | Permisos granulares por usuario/rol (GRANT, REVOKE) |

### Definición formal de Base de Datos

> Conjunto de datos pertenecientes a un mismo contexto, almacenados sistemáticamente y organizados en base a un **modelo de datos específico** para su posterior uso. Es un **repositorio centralizado**, compuesto por datos que pueden ser usados **simultáneamente** por múltiples usuarios.

## 4. Evolución histórica

| Década | Paradigma | Característica |
|--------|-----------|----------------|
| **1970s** | Mainframe | Procesamiento centralizado. Terminales "elementales" |
| **1980s** | Escritorio | Procesamiento localizado. Clientes con GUI |
| **1990s** | Cliente/Servidor | Servidores de BD + servidores de apps + clientes finos |
| **2000s** | Grid Computing | Pool de recursos distribuidos |
| **2010s+** | Nube | IaaS, PaaS, SaaS |

### Hitos fundamentales de las BD

| Año | Hito | Importancia |
|-----|------|-------------|
| 1959 | CODASYL → COBOL | Primeras estructuras de datos en archivos |
| 1963 | Aparece el término "base de datos" | System Development Corporation |
| 1964-66 | Bachman y Dodd | Modelos jerárquico y en red |
| **1970** | **Edgar Codd propone la teoría relacional** | **El más importante del curso** |
| **1975** | **Peter Chen propone el modelo E-R** | Base del diseño conceptual |
| 1975-80 | System R, Ingres | Primeros DBMS relacionales |
| 1980-90 | SQL se vuelve estándar | Lenguaje universal de BD |
| 1990-2000 | Internet, PHP, MySQL | BD accesibles vía web |
| 2000+ | NoSQL, Cloud, Big Data | Nuevos paradigmas |

---

# Ejemplos

### Ejemplo 1: Dato vs. Información en un contexto real

**Datos aislados:**
```
38    35    37.5    39    36.8
```

**Información (datos procesados):**
```
Temperaturas del paciente Juan Pérez durante 5 días:
38°C → 35°C → 37.5°C → 39°C → 36.8°C
Diagnóstico: Fiebre intermitente. La temperatura del día 4 fue la más alta.
```

### Ejemplo 2: Anomalías del sistema de archivos

Supongamos que un banco maneja datos en archivos separados:

**Archivo de cuentas:** `|cuenta|nombre|saldo|sucursal|`
**Archivo de préstamos:** `|prestamo|nombre|monto|sucursal|`

Si el cliente "María García" tiene cuenta Y préstamo, su nombre aparece en **ambos archivos**. Si se casa y cambia su nombre, hay que actualizarlo en ambos archivos. Si solo se actualiza uno → **inconsistencia**.

### Ejemplo 3: Del laboratorio — Sistema Universidad

```sql
-- En el Lab5, el SistemaUniversidad usa BD (no archivos)
-- Cada dato se almacena UNA sola vez:
--   - El nombre del profesor está SOLO en la tabla Profesor
--   - El nombre del curso está SOLO en la tabla Curso
--   - La matrícula REFERENCIA a ambos mediante FK
CREATE TABLE Matricula (
    id_matricula INT AUTO_INCREMENT,
    estudiante INT NOT NULL,    -- FK → Alumno
    curso INT NOT NULL,         -- FK → Curso
    PRIMARY KEY (id_matricula),
    FOREIGN KEY (estudiante) REFERENCES Alumno(id_alumno),
    FOREIGN KEY (curso) REFERENCES Curso(id_curso)
);
```

---

# Aplicación en el proyecto

En el proyecto del curso, el primer paso es identificar los **datos** que necesita el sistema y transformarlos en **información útil**. Antes de dibujar un diagrama E-R o escribir SQL, debes:

1. Entender qué datos existen en el dominio del problema
2. Identificar qué información necesita la organización
3. Asegurarte de que tu diseño elimine la redundancia desde el inicio

Un diseño que almacena el mismo dato en múltiples tablas viola el principio fundamental de esta semana.

---

# Casos típicos de examen

1. **Defina qué es un dato y qué es información. Dé un ejemplo de cada uno.**

2. **Explique los tres conceptos: redundancia, consistencia e integridad, y cómo se relacionan entre sí.**

3. **Mencione al menos 5 problemas de los sistemas de archivos que las bases de datos solucionan.**

4. **¿Cuáles son las propiedades de la información? Explique cada una.**

5. **¿Quién propuso el modelo relacional y en qué año? ¿Y el modelo E-R?**

---

# Errores frecuentes

| Error | Por qué es incorrecto | Corrección |
|-------|----------------------|------------|
| Confundir dato con información | `38` es un dato, no información | La información requiere contexto: "38°C de temperatura del paciente X" |
| Creer que redundancia = tener backups | La redundancia es duplicación innecesaria de datos **dentro** del diseño | Los backups son copias de seguridad planificadas, no redundancia |
| Pensar que las BD solo sirven para empresas grandes | Cualquier aplicación con datos persistentes se beneficia de una BD | Incluso una app personal de notas puede usar SQLite |
| Confundir consistencia con integridad | La consistencia es uniformidad; la integridad es exactitud | La redundancia causa inconsistencia, y la inconsistencia destruye la integridad |

---

# Preguntas de recuperación activa

1. **Explica con tus palabras** la cadena causal redundancia → inconsistencia → pérdida de integridad. Usa un ejemplo diferente al del curso.

2. **¿Qué diferencia existe entre** un sistema de archivos y una base de datos en cuanto al manejo de la concurrencia?

3. **¿Cómo resolverías** el problema de un sistema que almacena la dirección de un cliente en 5 tablas diferentes?

4. **¿Por qué ocurre** que los sistemas basados en archivos tienen problemas de seguridad que las BD resuelven?

5. **Si tuvieras que explicarle a alguien sin conocimientos técnicos** por qué una hoja de Excel no es lo mismo que una base de datos, ¿qué le dirías?

---

# Autoevaluación

- [ ] ¿Puedo explicar la diferencia entre dato e información con ejemplos propios?
- [ ] ¿Podría enumerar los 7 problemas del sistema de archivos sin mirar apuntes?
- [ ] ¿Puedo explicar la cadena redundancia → inconsistencia → integridad?
- [ ] ¿Conozco los hitos históricos clave (Codd 1970, Chen 1975)?
- [ ] ¿Qué conceptos sigo confundiendo?
- [ ] ¿Qué debo volver a revisar?

---

# Resumen de una página

La semana 1 establece los cimientos del curso. Un **dato** es un valor aislado sin significado (`30`), mientras que la **información** es dato procesado con contexto ("30°C de temperatura máxima"). La información tiene 4 propiedades: relevancia, vigencia, validez y valor.

Los **sistemas de archivos** fueron la primera forma de organizar datos, pero presentan 7 problemas graves: redundancia, inconsistencia, integridad, acceso difícil, aislamiento, concurrencia y seguridad. Las **bases de datos** resuelven estos problemas mediante un DBMS que centraliza el acceso y aplica restricciones automáticas.

La relación más importante de esta semana es la cadena causal: **redundancia → inconsistencia → pérdida de integridad**. Eliminar la redundancia es la primera línea de defensa para tener datos confiables.

Históricamente, **Edgar Codd** propuso el modelo relacional en **1970** y **Peter Chen** el modelo E-R en **1975**. SQL se convirtió en estándar en los 1980s. Hoy conviven modelos relacionales, NoSQL y soluciones en la nube.
