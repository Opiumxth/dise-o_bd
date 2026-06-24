# Semana 00 — Presentación del Curso y Sílabo

## Diseño de Bases de Datos · UNMSM 2026-I

---

# Objetivos

- Comprender la estructura, metodología y sistema de evaluación del curso.
- Identificar las competencias que se desarrollarán a lo largo del ciclo.
- Conocer las herramientas y recursos disponibles.
- Entender por qué el diseño de bases de datos es una competencia esencial en la carrera.

---

# Conceptos clave

| Concepto | Descripción |
|----------|-------------|
| **Diseño de BD** | Proceso de definir la estructura, almacenamiento y mecanismos de acceso a los datos |
| **Ciclo de vida de una BD** | Análisis de requisitos → Diseño conceptual → Diseño lógico → Diseño físico → Implementación → Mantenimiento |
| **Competencia del curso** | Diseñar, implementar y gestionar bases de datos relacionales aplicando metodologías y estándares |

---

# Explicación detallada

## ¿Qué es el Diseño de Bases de Datos?

El diseño de bases de datos no es simplemente "crear tablas en MySQL". Es un proceso de ingeniería que transforma los requisitos de información de una organización en una estructura de datos eficiente, consistente y mantenible.

El curso sigue un recorrido progresivo que refleja exactamente el ciclo de vida real de una base de datos:

```mermaid
flowchart TD
    A["📋 Análisis de requisitos<br/>(Sem 01-02)"] --> B["🎨 Diseño conceptual<br/>(Sem 03-04: Modelo E-R)"]
    B --> C["📐 Diseño lógico<br/>(Sem 05, 09, 11: Modelo Relacional)"]
    C --> D["🔧 Implementación<br/>(Sem 06-07: SQL)"]
    D --> E["📊 Diseño físico<br/>(Sem 10: Almacenamiento)"]
    E --> F["🧮 Validación<br/>(Sem 08: Álgebra Relacional)"]
    F --> G["✅ Normalización<br/>(Sem 11: Calidad del diseño)"]
```

## Estructura del curso

| Unidad | Semanas | Contenido |
|--------|---------|-----------|
| **I. Fundamentos** | 1-2 | Conceptos de BD, DBMS, arquitectura, modelos de datos |
| **II. Modelado conceptual y lógico** | 3-5 | Modelo E-R, E-R extendido, modelo relacional |
| **III. Implementación SQL** | 6-8 | DDL, DML, álgebra relacional |
| **IV. Diseño avanzado** | 9-12 | Transformación E-R→relacional, diseño físico, normalización |

## Sistema de evaluación

```
Promedio Final = 0.3 × EP + 0.4 × EC + 0.3 × EF

EP = Examen Parcial (30%)
EC = Evaluación Continua — prácticas, quizzes, laboratorios (40%)
EF = Examen Final (30%)
```

## Herramientas del curso

| Herramienta | Uso |
|-------------|-----|
| **MySQL / MySQL Workbench** | DBMS principal para implementación |
| **Lucidchart / Visual Paradigm** | Diagramas E-R |
| **Draw.io** | Alternativa gratuita para diagramas |
| **Git / GitHub** | Control de versiones (laboratorios grupales) |

## ¿Por qué este curso importa?

Casi toda aplicación de software interactúa con una base de datos. Un mal diseño de BD produce:

- **Redundancia** → datos duplicados, espacio desperdiciado
- **Inconsistencia** → datos contradictorios entre registros
- **Anomalías** → problemas al insertar, actualizar o eliminar datos
- **Pérdida de rendimiento** → consultas lentas, índices ineficientes
- **Vulnerabilidades** → accesos no autorizados, datos corruptos

Un buen diseñador de BD previene todos estos problemas **antes** de escribir una sola línea de código SQL.

---

# Ejemplos

### Ejemplo: Mal diseño vs. buen diseño

**Mal diseño (todo en una tabla):**

| id | alumno | correo | curso | profesor | nota |
|----|--------|--------|-------|----------|------|
| 1 | Ada | ada@unmsm | Algoritmos | Turing | 18 |
| 2 | Ada | ada@unmsm | BD | Codd | 16 |
| 3 | Bob | bob@unmsm | Algoritmos | Turing | 14 |

**Problemas:**
- Si Ada cambia de correo, hay que actualizar **2 filas** (redundancia)
- Si borramos la matrícula de Bob en Algoritmos, perdemos toda información de Bob (anomalía de borrado)

**Buen diseño (normalizado):**

- **ALUMNO**(id_alumno, nombre, correo)
- **CURSO**(id_curso, nombre, id_profesor)
- **MATRICULA**(id_alumno, id_curso, nota)

→ Cada dato se almacena **una sola vez**.

---

# Aplicación en el proyecto

El proyecto del curso sigue exactamente el ciclo de vida presentado aquí:

1. **Entregable 1** (11 mayo): Análisis de requisitos + diseño conceptual (diagrama E-R)
2. **Entregable 2** (8 junio): Diseño lógico + implementación en SQL
3. **Presentación final** (6 julio): Sistema completo con datos y consultas

Entender el ciclo completo desde la semana 0 te permite planificar el proyecto con anticipación.

---

# Casos típicos de examen

Esta semana no tiene contenido evaluable directamente, pero el profesor puede preguntar:

1. **¿Cuáles son las fases del ciclo de vida de una base de datos?**
2. **¿Qué diferencia hay entre diseño conceptual y diseño lógico?**
3. **¿Por qué es importante el diseño de BD antes de la implementación?**

---

# Errores frecuentes

| Error | Corrección |
|-------|------------|
| Pensar que diseñar una BD es simplemente crear tablas | El diseño incluye análisis, modelado, validación y optimización |
| Ignorar los requisitos y saltar directamente a SQL | El diseño conceptual (E-R) debe preceder a la implementación |
| No entender las fases del ciclo de vida | Cada fase produce un artefacto distinto: diagrama E-R, esquema relacional, script SQL, etc. |

---

# Preguntas de recuperación activa

1. **Explica con tus palabras** por qué un mal diseño de base de datos causa problemas que no se solucionan con mejor hardware.

2. **¿Qué diferencia existe entre** el diseño conceptual y el diseño lógico de una BD? ¿Qué herramienta o modelo se usa en cada uno?

3. **¿Cómo resolverías** la situación donde un cliente te pide "hazme una base de datos" sin darte requisitos claros?

4. **¿Por qué ocurre** que muchos sistemas tienen problemas de datos duplicados o inconsistentes? ¿En qué fase del diseño se previene esto?

5. **¿Qué relación tiene** la estructura del curso (12 semanas progresivas) con el ciclo de vida real de una base de datos? ¿Por qué importa seguir ese orden en la práctica profesional?

---

# Autoevaluación

- [ ] ¿Puedo explicar las fases del ciclo de vida de una BD sin mirar apuntes?
- [ ] ¿Podría justificar por qué el diseño conceptual es necesario antes de implementar?
- [ ] ¿Qué conceptos sigo confundiendo?
- [ ] ¿Qué debo volver a revisar?

---

# Resumen de una página

**Diseño de Bases de Datos** es el proceso de definir cómo se estructura, almacena y accede a la información en un sistema. No se trata solo de "crear tablas", sino de seguir un ciclo de vida completo: análisis de requisitos → diseño conceptual (modelo E-R) → diseño lógico (modelo relacional) → implementación (SQL) → diseño físico → normalización.

El curso de la UNMSM 2026-I recorre este ciclo en 12 semanas. Las herramientas principales son MySQL y Lucidchart. La evaluación se distribuye en examen parcial (30%), evaluación continua (40%) y examen final (30%).

Un buen diseño de BD previene redundancia, inconsistencia, anomalías de datos y problemas de rendimiento. Estos problemas no se solucionan con hardware más potente ni con parches en el código — se previenen con un diseño correcto desde el inicio.

El proyecto del curso aplica directamente estas fases: el primer entregable cubre análisis y diseño conceptual, el segundo la implementación, y la presentación final integra todo.
