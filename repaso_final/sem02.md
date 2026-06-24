# Semana 02 — Modelos de Datos y Arquitectura de BD

## Diseño de Bases de Datos · UNMSM 2026-I

---

# Objetivos

- Diferenciar los tres niveles de modelos de datos (conceptual, lógico, físico).
- Explicar la diferencia entre esquema e instancia.
- Describir la arquitectura ANSI/SPARC de tres niveles y sus transformaciones.
- Comprender los tipos de independencia de datos.
- Conocer la estructura, funciones y clasificación de un DBMS.
- Entender el rol del diccionario de datos.

---

# Conceptos clave

| Concepto | Definición |
|----------|------------|
| **Modelo de datos** | Marco conceptual que define cómo se representan y organizan los datos |
| **Esquema** | Descripción/diseño de la BD. No cambia frecuentemente |
| **Instancia** | Datos reales almacenados en un momento dado. Cambia continuamente |
| **DBMS** | Software que gestiona el acceso, almacenamiento y manipulación de una BD |
| **Independencia de datos** | Capacidad de modificar un nivel sin afectar a los demás |
| **Diccionario de datos** | Repositorio de metadatos que describe todos los objetos de la BD |

---

# Explicación detallada

## 1. Modelos de datos: tres niveles de abstracción

Un modelo de datos define **cómo se representan los datos**. Existen tres niveles de abstracción que van desde lo más cercano al usuario hasta lo más cercano al almacenamiento físico:

```mermaid
graph TD
    A["🧑 Modelo Conceptual<br/>(Alto nivel)"] --> B["📐 Modelo Lógico<br/>(Nivel intermedio)"]
    B --> C["💾 Modelo Físico<br/>(Bajo nivel)"]
    
    A -.- A1["Cercano al usuario<br/>Describe QUÉ datos se almacenan<br/>Ejemplo: Modelo E-R"]
    B -.- B1["Estructura sin detalles físicos<br/>Ejemplo: Modelo Relacional<br/>(tablas, claves, restricciones)"]
    C -.- C1["Cercano al almacenamiento<br/>Describe CÓMO se almacenan<br/>(archivos, índices, bloques)"]
```

| Modelo | Nivel | ¿Qué describe? | Ejemplo |
|--------|-------|-----------------|---------|
| **Conceptual** | Alto | QUÉ datos se almacenan | Modelo E-R (entidades, relaciones) |
| **Lógico** | Intermedio | Estructura sin detalles de almacenamiento | Modelo Relacional (tablas, claves) |
| **Físico** | Bajo | CÓMO se almacenan los datos | Archivos, índices, páginas de disco |

**Analogía:** Piensa en construir una casa:
- **Conceptual** = los planos del arquitecto ("aquí va la cocina, aquí el baño")
- **Lógico** = los planos de ingeniería ("paredes de 15cm, columnas de concreto")
- **Físico** = el proceso de construcción ("ladrillos tipo X, cemento marca Y, profundidad de cimientos")

## 2. Esquema vs. Instancia

Esta distinción es fundamental y aparece en casi todo examen:

| Aspecto | Esquema | Instancia |
|---------|---------|-----------|
| **¿Qué es?** | El diseño/estructura de la BD | Los datos reales almacenados |
| **¿Cambia?** | Rara vez | Constantemente |
| **Analogía** | El plano de una casa | Los muebles que hay dentro |
| **Ejemplo** | `ALUMNO(id, nombre, correo)` | `(1, "Ada", "ada@unmsm.edu.pe")` |

## 3. Independencia de datos

El objetivo principal de la arquitectura de BD es lograr que los cambios en un nivel **no afecten** a los demás. Hay dos tipos:

| Tipo | Definición | Ejemplo |
|------|------------|---------|
| **Independencia lógica** | Modificar la estructura lógica sin afectar las aplicaciones | Agregar una columna a una tabla sin que las apps existentes dejen de funcionar |
| **Independencia física** | Modificar la estructura de almacenamiento sin afectar la estructura lógica | Cambiar de disco HDD a SSD, o crear un índice, sin modificar las tablas |

## 4. DBMS (Sistema de Gestión de Base de Datos)

### ¿Qué es?

Un DBMS es el **software intermediario** entre los usuarios/aplicaciones y los datos. Ningún usuario accede directamente a los archivos — todo pasa por el DBMS.

### Características principales

1. **Abstracción de datos** — Oculta detalles de almacenamiento
2. **Disminución de redundancia** — Diseño centralizado
3. **Consistencia** — Un solo punto de verdad
4. **Integridad** — Restricciones automáticas (PK, FK, CHECK)
5. **Seguridad** — Permisos por usuario/rol
6. **Concurrencia** — Múltiples usuarios simultáneos sin conflictos
7. **Respaldo y recuperación** — Mecanismos automáticos de backup/recovery

### Funciones del DBMS

| Función | Descripción |
|---------|-------------|
| **Definición (DDL)** | Crear y modificar estructuras |
| **Manipulación (DML)** | Insertar, consultar, actualizar, eliminar datos |
| **Seguridad e integridad** | Controlar accesos y aplicar reglas |
| **Recuperación y concurrencia** | Transacciones ACID, backup |
| **Diccionario de datos** | Almacenar metadatos |
| **Desempeño** | Optimizar consultas |

### Estructura interna del DBMS

| Componente | Función |
|------------|---------|
| **Compilador DDL** | Define estructuras, crea esquemas conceptuales |
| **Compilador DML** | Traduce instrucciones de manipulación |
| **Procesador de consultas** | Optimiza las consultas SQL |
| **Manejador de BD** | Traduce entre esquemas |
| **Administrador de datos** | Controla acceso a disco |
| **Procesador run-time** | Ejecuta operaciones |
| **Subsistema de concurrencia** | Controla acceso simultáneo |
| **Subsistema de seguridad** | Restringe accesos |
| **Subsistema de respaldo** | Backup y recovery |

### Clasificación de DBMS

| Categoría | Ejemplos |
|-----------|----------|
| **Libres** | PostgreSQL, MySQL, MariaDB, Firebird, SQLite |
| **Gratuitos (con limitaciones)** | SQL Server Express, Oracle Express |
| **Comerciales** | Oracle, IBM DB2, MS SQL Server, Sybase |

## 5. Diccionario de datos

El diccionario de datos es un conjunto de **metadatos** — datos sobre los datos. Contiene:

- Estructura lógica y física de la BD
- Definiciones de todos los objetos (tablas, vistas, índices, procedimientos)
- Espacio asignado y utilizado
- Valores por defecto de columnas
- Restricciones de integridad
- Privilegios y roles de usuarios
- Información de auditoría

> **Analogía:** Si la BD es una biblioteca, el diccionario de datos es el catálogo que describe todos los libros, estantes, secciones y reglas de préstamo.

## 6. Arquitectura ANSI/SPARC (Tres Niveles) ⭐

Esta es una de las arquitecturas más importantes del curso. Define cómo se organizan los esquemas de una BD en tres niveles independientes:

```mermaid
graph TB
    subgraph "Nivel Externo (Vistas de usuarios)"
        V1["Vista 1<br/>(Secretaria)"]
        V2["Vista 2<br/>(Gerente)"]
        V3["Vista N<br/>(Programador)"]
    end
    subgraph "Nivel Conceptual"
        VC["Esquema Conceptual<br/>(Toda la BD)"]
    end
    subgraph "Nivel Interno"
        VI["Esquema Interno<br/>(Almacenamiento físico)"]
    end
    V1 --> VC
    V2 --> VC
    V3 --> VC
    VC --> VI
```

| Nivel | Cercanía | ¿Qué muestra? | ¿Cuántas vistas? | ¿Quién lo usa? |
|-------|----------|----------------|-------------------|----------------|
| **Externo** | Usuarios | Vista parcial según necesidades de cada usuario | Múltiples | Usuarios finales, programadores |
| **Conceptual** | Intermediario | Toda la BD completa, "los datos tal como son" | Una sola | DBA, diseñadores |
| **Interno** | Almacenamiento | Cómo se guardan físicamente (archivos, índices) | Una sola | DBA, sistema |

### Transformaciones entre niveles

```mermaid
flowchart LR
    E["Nivel Externo"] <-->|"Independencia<br/>LÓGICA"| C["Nivel Conceptual"]
    C <-->|"Independencia<br/>FÍSICA"| I["Nivel Interno"]
```

- **Externo ↔ Conceptual:** Proporciona **independencia lógica**
- **Conceptual ↔ Interno:** Proporciona **independencia física**

### Tres características inherentes de ANSI/SPARC

1. Separación entre programas de aplicación y datos
2. Manejo de múltiples vistas por los usuarios
3. Uso de un catálogo para almacenar el esquema

## 7. Arquitectura Cliente/Servidor

```mermaid
flowchart LR
    C["🖥️ Cliente<br/>(Front-End)"] -- "Petición SQL" --> S["🗄️ Servidor<br/>(Back-End / DBMS)"]
    S -- "Resultado" --> C
```

| Componente | Descripción |
|------------|-------------|
| **Back-End (Servidor)** | El DBMS. Ejecuta todas las funciones de BD |
| **Front-End (Cliente)** | Aplicaciones del usuario que envían peticiones al servidor |

---

# Ejemplos

### Ejemplo 1: Esquema vs. Instancia

**Esquema:**
```
ALUMNO (id_alumno INT, nombre VARCHAR(50), correo VARCHAR(100))
```

**Instancia en un momento dado:**

| id_alumno | nombre | correo |
|-----------|--------|--------|
| 1 | Ada Lovelace | ada.l@unmsm.edu.pe |
| 2 | Mateo Quispe | mateo.q@unmsm.edu.pe |

El esquema no cambia aunque insertemos o eliminemos alumnos. La instancia cambia con cada operación.

### Ejemplo 2: Los tres niveles ANSI/SPARC en un registro de empleado

| Nivel | Cómo se ve el dato |
|-------|-------------------|
| **Externo** | `DCL 1 EMPP, 2 EMP# CHAR(6), 3 SAL FIXED BIN(31)` |
| **Conceptual** | `EMPLEADO: NUMERO_EMPLEADO CHARACTER(6), NUMERO_DEPARTAMENTO CHARACTER(4), SALARIO NUMERIC(5)` |
| **Interno** | `EMP_ALMACENADO BYTES=20, PREFIX TYPE=BYTES(6), OFFSET=0` |

### Ejemplo 3: Independencia de datos en el Lab5

```sql
-- En el Lab5, si agregamos una columna a Profesor (cambio lógico)...
ALTER TABLE Profesor ADD COLUMN telefono VARCHAR(20);

-- ...las consultas existentes que no usan 'telefono' siguen funcionando:
SELECT nombre, apellido, especialidad FROM Profesor;
-- ↑ Esta consulta NO se rompe → independencia lógica

-- Si el DBA cambia el tipo de almacenamiento o crea un índice (cambio físico)...
CREATE INDEX idx_profesor_esp ON Profesor(especialidad);
-- ...ninguna tabla ni consulta cambia → independencia física
```

---

# Aplicación en el proyecto

En el proyecto, trabajarás en los tres niveles:

- **Conceptual:** Tu diagrama E-R es el diseño conceptual del sistema
- **Lógico:** El esquema relacional (tablas y claves) es el diseño lógico
- **Físico:** Los scripts SQL con CREATE TABLE son la implementación física en MySQL

El DBMS que usas (MySQL) proporciona todas las funciones estudiadas esta semana: DDL para definir, DML para manipular, control de concurrencia, seguridad, y un diccionario de datos accesible mediante `SHOW TABLES`, `DESCRIBE tabla`, etc.

---

# Casos típicos de examen

1. **Describa los tres niveles de la arquitectura ANSI/SPARC. ¿Qué tipo de independencia de datos garantiza cada transformación entre niveles?**

2. **¿Qué es el diccionario de datos y qué información almacena?**

3. **Explique la diferencia entre esquema e instancia con un ejemplo.**

4. **¿Qué es la independencia lógica de datos? ¿Y la física? Dé un ejemplo de cada una.**

5. **Mencione al menos 5 funciones de un DBMS.**

6. **¿Cuál es la diferencia entre un modelo conceptual y un modelo lógico?**

---

# Errores frecuentes

| Error | Por qué es incorrecto | Corrección |
|-------|----------------------|------------|
| Confundir esquema con instancia | El esquema es el diseño; la instancia son los datos | El esquema rara vez cambia, la instancia cambia constantemente |
| Confundir independencia lógica con física | Son dos tipos diferentes de inmunidad | Lógica = cambiar estructura sin afectar apps; Física = cambiar almacenamiento sin afectar estructura |
| Creer que ANSI/SPARC son 3 bases de datos separadas | Son 3 niveles de **la misma** BD | Representan diferentes perspectivas del mismo conjunto de datos |
| Pensar que el nivel conceptual es el nivel del usuario | El nivel del usuario es el **externo** | El conceptual es una vista completa e intermedia |
| Confundir DBMS con BD | El DBMS es el **software**; la BD son los **datos** | MySQL es un DBMS; la base de datos es lo que creas con `CREATE DATABASE` |

---

# Preguntas de recuperación activa

1. **Explica con tus palabras** los tres niveles de la arquitectura ANSI/SPARC. ¿Por qué se necesitan tres niveles en lugar de uno solo?

2. **¿Qué diferencia existe entre** independencia lógica e independencia física? ¿Cuál es más difícil de lograr y por qué?

3. **¿Cómo resolverías** la situación donde un DBA necesita cambiar el tipo de almacenamiento de una tabla sin afectar a las aplicaciones que la consultan?

4. **¿Por qué ocurre** que un cambio en el nivel interno (crear un índice) no afecta a las consultas SQL del usuario?

5. **Dibuja de memoria** el diagrama de la arquitectura ANSI/SPARC con los 3 niveles y las transformaciones. ¿Puedes hacerlo sin mirar apuntes?

---

# Autoevaluación

- [ ] ¿Puedo dibujar la arquitectura ANSI/SPARC de memoria?
- [ ] ¿Podría explicar la diferencia entre esquema e instancia con ejemplos?
- [ ] ¿Sé qué tipo de independencia proporciona cada transformación entre niveles?
- [ ] ¿Puedo enumerar al menos 5 funciones de un DBMS?
- [ ] ¿Qué conceptos sigo confundiendo?
- [ ] ¿Qué debo volver a revisar?

---

# Resumen de una página

Los **modelos de datos** se organizan en tres niveles: **conceptual** (alto nivel, cercano al usuario — ej. modelo E-R), **lógico** (intermedio — ej. modelo relacional) y **físico** (bajo nivel — cómo se almacenan los datos).

El **esquema** es el diseño de la BD que rara vez cambia; la **instancia** son los datos reales en un momento dado que cambian constantemente.

La **arquitectura ANSI/SPARC** organiza la BD en tres niveles: **externo** (vistas individuales de cada usuario), **conceptual** (toda la BD) e **interno** (almacenamiento físico). La transformación entre nivel externo y conceptual proporciona **independencia lógica**; entre conceptual e interno proporciona **independencia física**.

El **DBMS** es el software intermediario que gestiona todo: definición (DDL), manipulación (DML), seguridad, concurrencia, recuperación y el diccionario de datos. Se clasifica en libres (MySQL, PostgreSQL), gratuitos con limitaciones (Oracle Express) y comerciales (Oracle, SQL Server).

El **diccionario de datos** almacena metadatos: estructura de tablas, restricciones, privilegios, valores por defecto, y más. Es el "catálogo" de la BD.

La arquitectura **cliente/servidor** separa el front-end (aplicaciones) del back-end (DBMS), comunicándose mediante peticiones SQL y respuestas.
