# 📘 Guía de Estudio — Parte 1: Semanas 1–3

## Diseño de Base de Datos · UNMSM 2026-I
### Prof. Robert Elías Espinoza Domínguez

---

## 📑 Índice

1. [Semana 1: Introducción a Bases de Datos](#semana-1-introducción-a-bases-de-datos)
2. [Semana 2: Modelos y Arquitectura de BD](#semana-2-modelos-y-arquitectura-de-bd)
3. [Semana 3: Modelo Entidad-Relación (E-R)](#semana-3-modelo-entidad-relación-e-r)
4. [Tablas Comparativas](#tablas-comparativas)
5. [Errores Comunes y Conceptos que se Confunden](#errores-comunes-y-conceptos-que-se-confunden)
6. [Posibles Preguntas de Examen](#posibles-preguntas-de-examen)

---

## Semana 1: Introducción a Bases de Datos

### 1.1 Dato vs. Información

> [!IMPORTANT]
> Esta distinción es fundamental y aparece en casi todo examen.

| Concepto | Definición | Ejemplo |
|----------|-----------|---------|
| **Dato** | Hecho conocido que se puede registrar. No tiene significado por sí solo | `30`, `"rojo"`, `25/10/2025` |
| **Información** | Dato procesado, organizado y con significado útil para el destinatario | "Hubo 30 autos rojos en el estacionamiento el 25/10/2025" |

**Propiedades de la información:**
- **Relevancia** (dimensión del valor): ¿Es importante para el destinatario?
- **Vigencia** (espacio-tiempo): ¿Es actual o desfasada?
- **Validez** (relativa al emisor): ¿El emisor es fiable?
- **Valor** (activo intangible volátil): ¿Es de utilidad y cuánto?

### 1.2 Conceptos Clave que DEBES Memorizar

| Concepto | Definición |
|----------|-----------|
| **Redundancia** | Existencia de datos duplicados que pueden causar inconsistencia |
| **Consistencia** | Garantía de que la información sea uniforme, precisa y confiable en todos los sistemas |
| **Integridad** | Garantía de exactitud y fiabilidad de la información |

> [!TIP]
> **Regla de oro:** Evitando la redundancia → se garantiza la consistencia → se asegura la integridad.

```mermaid
flowchart LR
    A["🚫 Eliminar Redundancia"] --> B["✅ Garantizar Consistencia"]
    B --> C["🛡️ Asegurar Integridad"]
    style A fill:#ff6b6b,color:#fff
    style B fill:#ffd93d,color:#333
    style C fill:#6bcb77,color:#fff
```

### 1.3 Organización de los Datos: Dos Enfoques

#### Sistema de Archivos (SA)

**Definición:** Estructura la información guardada en una unidad de almacenamiento.

**Problemas del Sistema de Archivos:**
1. **Redundancia e inconsistencia** de datos
2. **Problemas de integridad**
3. **Dificultad en el acceso a datos** → anomalías de inserción, borrado y actualización
4. **Aislamiento de datos** → formatos de archivos incompatibles
5. **Problemas de recuperación de fallos**
6. **Anomalías en el acceso concurrente**
7. **Problemas de seguridad**

#### Base de Datos (BD)

**Definición:** Conjunto estructurado y centralizado de datos almacenados en un sistema de computadoras que proporciona medios para recuperar, agregar, modificar y suprimir datos.

**Definición formal:** Conjunto de datos pertenecientes a un mismo contexto, almacenados sistemáticamente y organizados en base a un **modelo de datos específico** para su posterior uso. Es un **repositorio centralizado**, compuesto por datos que pueden ser usados **simultáneamente** por múltiples usuarios.

**Ventajas del enfoque de BD:**
- ✅ Disminuir la redundancia
- ✅ Evitar la inconsistencia
- ✅ Compartir los datos
- ✅ Hacer cumplir normas
- ✅ Aplicar restricciones de seguridad
- ✅ Mantener la integridad
- ✅ Equilibrar requerimientos opuestos

### 1.4 Evolución Histórica de la Computación y las BD

| Década | Paradigma | Característica Principal |
|--------|-----------|-------------------------|
| **1970s** | Mainframe | Procesamiento centralizado. Terminales "elementales" dependían del mainframe |
| **1980s** | Escritorio | Procesamiento localizado. Clientes "inteligentes" con GUI (Word, Excel, PPT) |
| **1990s** | Cliente/Servidor | Procesamiento local + centralizado. Servidores de BD + servidores de apps + clientes finos |
| **2000s** | Grid Computing | Procesamiento compartido. Pool de recursos distribuidos |
| **2010s** | Nube | Procesamiento basado en Internet: IaaS, PaaS, SaaS |

### 1.5 Historia de las Bases de Datos

| Año/Período | Hito |
|-------------|------|
| **1959** | CODASYL → COBOL (estructurar datos en archivos, registros tipo, grupos, data ítems) |
| **1963** | Aparece el término "base de datos" (System Development Corporation) |
| **1964-66** | Bachman y Dodd → estructura jerárquica y en red |
| **1967-73** | CODASYL Data Base Task Group. **1970: Edgar Codd propone la teoría relacional** |
| **1975-80** | **Peter Chen propone el modelo E-R**. System R e Ingres (primeros DBMS relacionales). 6 formas normales definidas |
| **1980-90** | Desarrollo de múltiples DBMS. SQL se vuelve estándar |
| **1990-2000** | Internet, PHP, MySQL, Web 2.0, OLAP |
| **2000+** | NoSQL (MongoDB), SQLite, Cloud Computing, Big Data |

---

## Semana 2: Modelos y Arquitectura de BD

### 2.1 Modelos de Datos

```mermaid
graph TD
    A["Modelos de Datos"] --> B["Modelo Conceptual"]
    A --> C["Modelo Lógico"]
    A --> D["Modelo Físico"]
    B --> B1["Alto nivel / Cercano al usuario"]
    B --> B2["Ejemplo: Modelo E-R"]
    C --> C1["Nivel intermedio"]
    C --> C2["Ejemplo: Modelo Relacional"]
    D --> D1["Bajo nivel / Cercano al almacenamiento"]
    D --> D2["Describe cómo se almacenan los datos físicamente"]
```

| Modelo | Nivel | Descripción |
|--------|-------|-------------|
| **Conceptual** | Alto nivel | Cercano al usuario. Describe QUÉ datos se almacenan. Ej: Modelo E-R |
| **Lógico** | Intermedio | Estructura de datos sin detalles físicos. Ej: Modelo Relacional |
| **Físico** | Bajo nivel | Cómo se almacenan los datos físicamente (archivos, índices) |

### 2.2 Esquema de Base de Datos

> [!IMPORTANT]
> **Esquema** = Descripción/diseño de la BD (no cambia frecuentemente) ≠ **Instancia** = Datos reales almacenados en un momento dado (cambia continuamente)

### 2.3 Independencia de los Datos

**Objetivo de los DBS:** Inmunidad de las aplicaciones ante cambios de:
- La estructura de almacenamiento
- La técnica de almacenamiento
- Las entidades e interrelaciones del modelo lógico

| Tipo | Definición |
|------|-----------|
| **Independencia lógica** | Inmunidad de las aplicaciones a los cambios en la **estructura lógica** de la BD |
| **Independencia física** | Libertad del DBA para modificar la **estructura o técnica de almacenamiento** |

### 2.4 DBMS (Sistema de Gestión de Base de Datos)

**Definición:** Colección de datos interrelacionados y un conjunto de programas que maneja el acceso a dichos datos.

#### Características de un DBMS:
1. **Abstracción de datos**
2. **Disminución de la redundancia**
3. **Evitar la inconsistencia**
4. **Integridad**
5. **Seguridad**
6. **Concurrencia**
7. **Respaldo y recuperación**

#### Propiedades Relevantes:
- Control global único de la BD
- Separación entre esquema y aplicaciones
- Soporte a diferentes visiones de los datos
- Independencia de los datos

#### Funciones del DBMS:
- Definición de datos (DDL)
- Manipulación de datos (DML)
- Seguridad e integridad
- Recuperación y concurrencia
- Diccionario de datos
- Desempeño

### 2.5 Diccionario de Datos

**Definición:** Conjunto de **metadatos** que contiene las características lógicas y puntuales de los objetos en la BD.

**Contiene:**
- Estructura lógica y física de la BD
- Definiciones de todos los objetos (tablas, vistas, índices, procedimientos, etc.)
- Espacio asignado y utilizado
- Valores por defecto de columnas
- Restricciones de integridad
- Privilegios y roles de usuarios
- Auditoría

### 2.6 Estructura Interna de un DBMS

| Componente | Función |
|------------|---------|
| **Compilador DDL** | Define estructuras de almacenamiento, crea esquemas conceptuales |
| **Compilador DML** | Traduce instrucciones DML al lenguaje anfitrión |
| **Procesador de consultas** | Optimizador de DML |
| **Manejador de BD** | Traducción entre diferentes esquemas |
| **Administrador de datos** | Controla acceso a información en disco |
| **Procesador run-time** | Operaciones de recuperación y actualización |
| **Subsistema de concurrencia** | Controla acceso simultáneo |
| **Subsistema de seguridad** | Restringe acceso de usuarios |
| **Subsistema de respaldo** | Respaldo y recuperación |

### 2.7 Clasificación de DBMS

| Categoría | Ejemplos |
|-----------|----------|
| **Libres** | PostgreSQL, MySQL, MariaDB, Firebird, SQLite |
| **Gratuitos** | SQL Server Compact, Sybase ASE (Linux), Oracle Express |
| **Comerciales** | dBase, Fox Pro, IBM DB2, IBM Informix, MS Access, MS SQL Server, Oracle, Sybase |

### 2.8 Arquitectura Cliente/Servidor

```mermaid
flowchart LR
    C["Cliente (Front-End)"] -- "Petición" --> S["Servidor (Back-End / DBMS)"]
    S -- "Respuesta" --> C
    subgraph Red
        C
        S
    end
```

| Componente | Descripción |
|------------|-------------|
| **Back-End** | Es el servidor. Es el DBMS. Lleva a cabo todas las funciones básicas |
| **Front-End** | Diversas aplicaciones ejecutadas sobre el DBMS (propias del usuario + integradas) |

### 2.9 Arquitectura ANSI/SPARC (Tres Niveles) ⭐

> [!IMPORTANT]
> Esta arquitectura es MUY PROBABLE que aparezca en el examen. Memoriza los 3 niveles.

```mermaid
graph TB
    subgraph Nivel Externo
        V1["Vista Externa 1"]
        V2["Vista Externa 2"]
        V3["Vista Externa N"]
    end
    subgraph Nivel Conceptual
        VC["Vista Conceptual (Toda la BD)"]
    end
    subgraph Nivel Interno
        VI["Vista Interna (Almacenamiento físico)"]
    end
    V1 --> VC
    V2 --> VC
    V3 --> VC
    VC --> VI
```

| Nivel | Cercanía | Descripción | Ejemplo de Registro |
|-------|----------|-------------|---------------------|
| **Externo** | Usuarios | Forma como los usuarios individuales perciben los datos. Cada usuario tiene su propia vista. Esquemas externos | `DCL 1 EMPP, 2 EMP# CHAR(6), 3 SAL FIXED BIN(31)` |
| **Conceptual** | Mediación | Representación de TODA la información de la BD. Panorama de los datos "tal como son" | `EMPLEADO: NUMERO_EMPLEADO CHARACTER(6), NUMERO_DEPARTAMENTO CHARACTER(4), SALARIO NUMERIC(5)` |
| **Interno** | Almacenamiento | Representación de bajo nivel. Cómo se almacenan los datos (archivos, índices, secuencia física) | `EMP_ALMACENADO BYTES=20, PREFIX TYPE=BYTES(6), OFFSET=0` |

**Tres características inherentes de la arquitectura ANSI/SPARC:**
1. Separación entre programas de aplicación y datos
2. Manejo de múltiples vistas por los usuarios
3. Uso de un catálogo para almacenar el esquema

---

## Semana 3: Modelo Entidad-Relación (E-R)

### 3.1 Componentes del Modelo E-R

```mermaid
graph TD
    ER["Modelo E-R"] --> E["Entidades (Rectángulos)"]
    ER --> A["Atributos (Óvalos)"]
    ER --> R["Relaciones (Rombos)"]
    E --> EF["Entidad Fuerte"]
    E --> ED["Entidad Débil (Doble rectángulo)"]
    A --> AS["Simple"]
    A --> AC["Compuesto"]
    A --> AM["Multivaluado (Doble óvalo)"]
    A --> AD["Derivado (Óvalo punteado)"]
    A --> AK["Clave (Subrayado)"]
```

### 3.2 Entidades

**Definición:** Objeto, concepto o "cosa" que existe en el mundo real con existencia independiente. Se representan con **rectángulos**.

| Tipo | Descripción | Representación |
|------|-------------|----------------|
| **Entidad Fuerte** | Tiene atributo clave propio. Existencia independiente | Rectángulo simple |
| **Entidad Débil** | No tiene atributo clave propio. Depende de una entidad propietaria | Doble rectángulo |

### 3.3 Atributos

**Definición:** Propiedades que describen a las entidades. Se representan con **óvalos**.

| Tipo de Atributo | Descripción | Representación |
|------------------|-------------|----------------|
| **Simple** | No se puede dividir | Óvalo normal |
| **Compuesto** | Se puede dividir en sub-atributos (ej: dirección → calle, ciudad, código postal) | Óvalo con sub-óvalos |
| **Multivaluado** | Puede tener múltiples valores (ej: teléfonos) | **Doble óvalo** |
| **Derivado** | Se calcula a partir de otro atributo (ej: edad a partir de fecha_nacimiento) | **Óvalo punteado** |
| **Clave** | Identifica unívocamente a cada entidad | **Subrayado** |

### 3.4 Relaciones (Conjuntos de Relaciones)

**Definición:** Asociaciones entre dos o más entidades que representan un hecho o situación del mundo real. Se representan con **rombos**.

#### Grado de una Relación
Es el número de tipos de entidades que participan:
- **Binaria:** 2 entidades (la más común)
- **Ternaria:** 3 entidades
- **N-aria:** N entidades

#### Atributos de Relación
Cuando dos entidades relacionadas requieren almacenar un dato que no corresponde a ninguna de ellas.
- Ejemplo: Cliente **compra** Artículo → la **fecha de compra** es atributo de la relación "compra", no del cliente ni del artículo.

### 3.5 Roles

- Cada entidad tiene un **rol** cuando participa en una relación.
- Normalmente no se escriben cuando los nombres son autodescriptivos.
- **Relaciones recursivas:** La misma entidad participa más de una vez con roles diferentes.

```mermaid
erDiagram
    EMPLEADO ||--o| EMPLEADO : "supervisa/es supervisado por"
```

### 3.6 Restricciones de Relación ⭐

> [!IMPORTANT]
> Las restricciones de cardinalidad y participación son FUNDAMENTALES para el examen.

#### Razón de Cardinalidad

| Cardinalidad | Significado | Ejemplo |
|--------------|-------------|---------|
| **1:1** (Uno a uno) | Una entidad de A se asocia con máximo una de B y viceversa | Un empleado **dirige** un departamento |
| **1:N** (Uno a muchos) | Una entidad de A se asocia con muchas de B, pero cada B con solo una de A | Un vendedor **visita** muchos clientes |
| **M:N** (Muchos a muchos) | Una entidad de A con muchas de B y viceversa | Un alumno se **matricula** en muchos cursos; un curso tiene muchos alumnos |

#### Restricción de Participación

| Tipo | Representación | Significado |
|------|----------------|-------------|
| **Total** | Doble línea (═══) | TODA entidad del conjunto participa en al menos una relación |
| **Parcial** | Línea simple (───) | Algunas entidades pueden NO participar en ninguna relación |

**Ejemplo:**
- "Todo empleado debe pertenecer a un departamento" → **Participación total** de Empleado
- "No todo empleado dirige un departamento" → **Participación parcial** de Empleado en "dirige"

### 3.7 Entidades Débiles ⭐

> [!IMPORTANT]
> Las entidades débiles SIEMPRE tienen participación total y carecen de atributo clave propio.

**Características:**
1. No poseen atributos clave propios
2. Dependen existencialmente de la entidad **propietaria** (o fuerte)
3. Tienen una **clave parcial** (discriminante)
4. Su clave primaria = Clave primaria de la entidad propietaria + Clave parcial

**Ejemplo clásico:**
- **PRÉSTAMO** (numPrestamo, importe, fechPrestamo) → Entidad fuerte
- **PAGO** (numPago, fechaPago, importe) → Entidad débil
  - `numPago` no es único por sí solo
  - Clave primaria de PAGO = `numPrestamo` (de PRÉSTAMO) + `numPago`

```mermaid
erDiagram
    PRESTAMO ||--|{ PAGO : "tiene"
    PRESTAMO {
        string numPrestamo PK
        float importe
        date fechPrestamo
    }
    PAGO {
        string numPago "Clave parcial"
        date fechaPago
        float importe
    }
```

### 3.8 Restricciones Estructurales (min, max)

Otra forma de expresar cardinalidad + participación usando un par **(mín, máx)**.

- **mín = 0** → Participación **parcial**
- **mín > 0** → Participación **total**
- **máx** → Cardinalidad máxima

**Interpretación:** Para cada entidad `e` de `E`, `e` debe participar en **al menos mín** y **como máximo máx** relaciones de `R`.

> [!TIP]
> Las restricciones estructurales son **necesarias** cuando se modelan entidades débiles.

---

## Tablas Comparativas

### Sistema de Archivos vs. Base de Datos

| Aspecto | Sistema de Archivos | Base de Datos |
|---------|-------------------|---------------|
| **Redundancia** | Alta (datos duplicados) | Controlada/Mínima |
| **Consistencia** | Difícil de mantener | Garantizada por el DBMS |
| **Integridad** | No asegurada | Restricciones definidas |
| **Concurrencia** | Problemática | Gestionada por el DBMS |
| **Seguridad** | Básica (nivel SO) | Granular (por usuario/rol) |
| **Recuperación** | Manual/Compleja | Automática (backup/recovery) |
| **Independencia de datos** | No existe | Lógica y física |
| **Compartición** | Limitada | Múltiples usuarios simultáneos |

### Niveles de la Arquitectura ANSI/SPARC

| Aspecto | Externo | Conceptual | Interno |
|---------|---------|------------|---------|
| **Cercanía** | Usuarios | Intermediario | Almacenamiento |
| **¿Qué muestra?** | Vista parcial (lo que necesita cada usuario) | Toda la BD (panorama completo) | Cómo se almacena físicamente |
| **Número de vistas** | Múltiples (una por usuario/grupo) | Una sola | Una sola |
| **Quién lo usa** | Usuarios finales, programadores | DBA, diseñadores | DBA, sistema |
| **Lenguaje** | SQL / Lenguaje host | DDL conceptual | DDL interno |

### Tipos de Cardinalidad

| Cardinalidad | Ejemplo | Lectura |
|--------------|---------|---------|
| **1:1** | Empleado ↔ Departamento (dirige) | Un empleado dirige un departamento; un departamento es dirigido por un empleado |
| **1:N** | Vendedor → Clientes | Un vendedor visita muchos clientes; un cliente es visitado por un vendedor |
| **M:N** | Alumno ↔ Curso | Un alumno se matricula en muchos cursos; en un curso se matriculan muchos alumnos |

---

## Errores Comunes y Conceptos que se Confunden

### ❌ Error 1: Confundir Dato con Información
- **Dato** = valor aislado sin contexto → `38`, `35`
- **Información** = dato procesado con significado → "Temperaturas del paciente: 38°C, 35°C"

### ❌ Error 2: Confundir Esquema con Instancia
- **Esquema** = diseño/estructura de la BD (rara vez cambia)
- **Instancia** = datos almacenados en un momento dado (cambia constantemente)

### ❌ Error 3: Confundir Independencia Lógica con Física
- **Lógica** = cambiar la estructura lógica (agregar tablas, columnas) sin afectar apps
- **Física** = cambiar el almacenamiento (índices, archivos) sin afectar la estructura lógica

### ❌ Error 4: Creer que la Entidad Débil "no tiene clave"
- **SÍ tiene clave**, pero es una **clave parcial** (discriminante) que solo funciona en combinación con la clave de la entidad propietaria.

### ❌ Error 5: Confundir Participación Total con Cardinalidad 1
- **Participación total** = TODA entidad participa (puede ser 1:N o M:N)
- **Cardinalidad** = CUÁNTAS entidades participan (1:1, 1:N, M:N)

### ❌ Error 6: Poner atributos de relación en las entidades
- Si un dato pertenece a la **asociación** entre dos entidades (como la fecha de compra), va como **atributo de la relación**, no como atributo de ninguna entidad.

---

## Preguntas de recuperación

1. **¿Qué problema fundamental resuelve** el enfoque de bases de datos respecto al sistema de archivos, y por qué ese problema no se soluciona simplemente con más disciplina de los programadores?

2. **¿Cuál es la diferencia entre** redundancia y backup? Un compañero afirma que tener datos duplicados es bueno porque funciona como respaldo. ¿Cómo le explicarías por qué eso es incorrecto?

3. **¿Qué ocurriría si** la arquitectura ANSI/SPARC no existiera y cada aplicación accediera directamente al almacenamiento físico? ¿Qué tipo de independencia se perdería y qué consecuencias tendría?

4. **¿Cuándo se utiliza** la participación total frente a la participación parcial en una relación del modelo E-R? Inventa un escenario donde la misma entidad tenga participación total en una relación y parcial en otra.

5. **¿Cómo explicarías** la cadena causal redundancia → inconsistencia → pérdida de integridad a alguien que no estudia informática? Usa una analogía del mundo real diferente a las vistas en clase.

6. **¿Qué relación tiene** el concepto de esquema e instancia (Semana 2) con la forma en que se diseñan las entidades y atributos en el modelo E-R (Semana 3)? ¿En qué momento del diseño defines cada uno?

7. **¿Qué diferencia existe entre** un atributo de una entidad y un atributo de una relación? ¿Qué criterio usas para decidir dónde colocar un dato como "fecha de inscripción" en un diagrama E-R?

---

## Posibles Preguntas de Examen

### Preguntas Teóricas

1. **Defina qué es un dato y qué es información. Dé un ejemplo de cada uno.**

2. **Explique los tres conceptos: redundancia, consistencia e integridad, y cómo se relacionan entre sí.**

3. **Mencione al menos 5 problemas de los sistemas de archivos que las bases de datos solucionan.**

4. **Describa los tres niveles de la arquitectura ANSI/SPARC. ¿Qué tipo de independencia de datos garantiza cada transformación entre niveles?**

5. **¿Qué es el diccionario de datos y qué información almacena?**

6. **Defina entidad fuerte y entidad débil. ¿Cómo se forma la clave primaria de una entidad débil?**

7. **Explique la diferencia entre participación total y participación parcial en una relación. Dé un ejemplo de cada una.**

8. **¿Qué son las restricciones estructurales (mín, máx)? Interprete la notación (0, N) y (1, 1).**

### Preguntas Prácticas

9. **Dado el siguiente escenario, dibuje el diagrama E-R:**
   - Una empresa tiene departamentos. Cada departamento tiene un único gerente.
   - Los empleados pertenecen obligatoriamente a un departamento.
   - Un empleado puede supervisar a otros empleados.
   - Los departamentos manejan proyectos, y los empleados trabajan en proyectos con una cantidad de horas.

10. **Identifique las entidades, atributos, relaciones y cardinalidades de un sistema de biblioteca donde:**
    - Los socios pueden tomar libros prestados
    - Cada libro tiene un autor (o varios autores)
    - Se registra la fecha de préstamo y devolución

11. **Explique por qué PAGO es una entidad débil en el ejemplo de préstamos bancarios. ¿Cuál es su clave parcial y cómo se forma su clave primaria?**

---

> [!NOTE]
> **Siguiente parte →** [Parte 2: Semanas 4–5](parte2_semanas_4_5.md) — Modelo E-R Extendido y Modelo Relacional
