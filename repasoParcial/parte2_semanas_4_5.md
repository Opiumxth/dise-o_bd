# 📘 Guía de Estudio — Parte 2: Semanas 4–5

## Diseño de Base de Datos · UNMSM 2026-I
### Prof. Robert Elías Espinoza Domínguez

---

## 📑 Índice

1. [Semana 4: Modelo E-R Extendido (EER)](#semana-4-modelo-e-r-extendido-eer)
2. [Semana 5: Modelo Relacional](#semana-5-modelo-relacional)
3. [Tablas Comparativas](#tablas-comparativas)
4. [Errores Comunes y Conceptos que se Confunden](#errores-comunes-y-conceptos-que-se-confunden)
5. [Posibles Preguntas de Examen](#posibles-preguntas-de-examen)

---

## Semana 4: Modelo E-R Extendido (EER)

### 4.1 Conceptos de Generalización y Especialización

> [!IMPORTANT]
> Generalización y Especialización son los conceptos más importantes de esta semana. Son **procesos inversos**.

```mermaid
graph TB
    subgraph Especialización ["⬇️ Especialización (Top-Down)"]
        direction TB
        P1["PERSONA"] --> E1["ESTUDIANTE"]
        P1 --> PR1["PROFESOR"]
    end
    subgraph Generalización ["⬆️ Generalización (Bottom-Up)"]
        direction BT
        E2["ADMINISTRATIVO"] --> EMP["EMPLEADO"]
        T2["TÉCNICO"] --> EMP
    end
```

| Concepto | Dirección | Énfasis | Definición |
|----------|-----------|---------|-----------|
| **Especialización** | Descendente (Top-Down) | Diferencias | Proceso de definir un conjunto de subclases de un tipo de entidad (supertipo). Se centra en qué atributos/relaciones son **diferentes** |
| **Generalización** | Ascendente (Bottom-Up) | Similitudes | Proceso de suprimir las diferencias entre varios tipos de entidades, identificando sus atributos comunes y generalizándolos en un supertipo |

#### Relación Supertipo ↔ Subtipo
- El **supertipo** contiene los atributos comunes
- Los **subtipos** heredan TODOS los atributos del supertipo + tienen atributos propios
- Las relaciones del supertipo se aplican a los subtipos

**Ejemplo clave del curso:**

```mermaid
erDiagram
    EMPLEADO {
        string dni PK
        string nombre
        date fechaIngreso
    }
    ADMINISTRATIVO {
        string nivel
    }
    TECNICO {
        string nivel
    }
    PROYECTO {
        string codProyecto PK
        string nombre
    }
    EMPLEADO ||--o| ADMINISTRATIVO : "es un"
    EMPLEADO ||--o| TECNICO : "es un"
    TECNICO }|--|{ PROYECTO : "trabaja en"
```

> En este ejemplo, TÉCNICO hereda los atributos de EMPLEADO (dni, nombre, fechaIngreso) y tiene su atributo propio (nivel). Solo los técnicos trabajan en proyectos, no los administrativos.

### 4.2 Restricciones a las Generalizaciones

#### 4.2.1 Restricciones por Condición vs. por Usuario

| Tipo | Definición | Ejemplo |
|------|-----------|---------|
| **Definida por condición** | La pertenencia a un subtipo se evalúa por un atributo del supertipo | `tipo_estudiante = "graduado"` → pertenece a ESTUDIANTE_GRADUADO |
| **Definida por el usuario** | La asignación al subtipo la hace manualmente el usuario de la BD | Un profesor es asignado como "investigador" o "docente puro" caso por caso |

> [!TIP]
> Cuando todos los subtipos se evalúan por el mismo atributo, se dice que la generalización está **definida por el atributo**.

#### 4.2.2 Restricción de Disjunción vs. Solapamiento ⭐

| Restricción | Símbolo | Significado | Ejemplo |
|-------------|---------|-------------|---------|
| **Disjuntos** | **d** | Cada entidad pertenece a **máximo un** subtipo | Un estudiante es graduado O pregraduado, **nunca ambos** |
| **Solapados** | **o** | Una entidad puede pertenecer a **más de un** subtipo | Una persona puede ser empleado Y estudiante **al mismo tiempo** |

```mermaid
graph TD
    EST["ESTUDIANTE"]
    EST -->|"d (disjuntos)"| EG["EST_GRADUADO"]
    EST -->|"d (disjuntos)"| EP["EST_PREGRADUADO"]
    
    PER["PERSONA"]
    PER -->|"o (solapados)"| EMP["EMPLEADO"]
    PER -->|"o (solapados)"| EST2["ESTUDIANTE"]
```

#### 4.2.3 Restricción de Completitud ⭐

| Restricción | Significado | Ejemplo |
|-------------|-------------|---------|
| **Total** | Toda entidad del supertipo **DEBE** pertenecer a al menos un subtipo | Todo estudiante DEBE ser graduado o pregraduado |
| **Parcial** (predeterminada) | Una entidad del supertipo **puede no pertenecer** a ningún subtipo | No todo profesor debe ser investigador o docente |

> [!IMPORTANT]
> La **combinación más habitual en exámenes** es pedir que determines:
> 1. ¿Es disjunto o solapado?
> 2. ¿Es total o parcial?
> 
> Estas dos restricciones son **independientes** y se combinan.

**Combinaciones posibles:**

| Combinación | Significado |
|-------------|-------------|
| **Total + Disjunto** | Toda entidad pertenece a exactamente UN subtipo |
| **Total + Solapado** | Toda entidad pertenece a al menos un subtipo (puede estar en varios) |
| **Parcial + Disjunto** | Una entidad puede no pertenecer a ningún subtipo, pero si pertenece, es a solo uno |
| **Parcial + Solapado** | Una entidad puede no pertenecer a ninguno o pertenecer a varios |

### 4.3 Agregación ⭐

> [!IMPORTANT]
> La agregación es un concepto avanzado del modelo E-R que permite crear **relaciones entre relaciones**.

**Problema:** El modelo E-R básico no permite expresar relaciones entre relaciones.

**Solución:** La **agregación** trata una relación como una entidad de nivel superior, permitiendo que participe en otras relaciones.

**Ejemplo del curso:**
1. Existe la relación ternaria **trabaja_en** (empleado, sucursal, trabajo)
2. Se necesita registrar qué **director** es responsable de cada combinación (empleado, sucursal, trabajo)
3. Sin agregación → relación cuaternaria (ineficiente, redundante)
4. Con agregación → se trata **trabaja_en** como una entidad y se crea la relación binaria **dirige** entre `trabaja_en` y `director`

```mermaid
graph TB
    subgraph Agregación ["trabaja_en (vista como entidad)"]
        E["EMPLEADO"] --- R["trabaja_en"]
        S["SUCURSAL"] --- R
        T["TRABAJO"] --- R
    end
    R2["dirige"]
    Agregación --- R2
    D["DIRECTOR"] --- R2
```

**¿Por qué no combinar trabaja_en y dirige?** Porque puede haber combinaciones (empleado, sucursal, trabajo) que **no tengan director**, y combinarlas causaría pérdida de información.

---

## Semana 5: Modelo Relacional

### 5.1 Conceptos Fundamentales

> [!IMPORTANT]
> El modelo relacional fue propuesto por **Edgar Codd en 1970** y es la base de todos los DBMS relacionales actuales.

| Término Formal | Equivalente Informal | Definición |
|----------------|---------------------|-----------|
| **Relación** | Tabla | Conjunto de tuplas con el mismo esquema |
| **Tupla** | Fila / Registro | Una instancia específica de datos |
| **Atributo** | Columna / Campo | Propiedad que describe cada tupla |
| **Dominio** | Tipo de dato | Conjunto de valores válidos para un atributo |
| **Grado** | Número de columnas | Cantidad de atributos de una relación |
| **Cardinalidad** | Número de filas | Cantidad de tuplas en una relación |

### 5.2 Tipos de Claves ⭐

> [!IMPORTANT]
> La jerarquía de claves es FUNDAMENTAL. Memoriza este diagrama:

```mermaid
graph TD
    SK["SUPERCLAVE: Conjunto de atributos que identifica unívocamente cada tupla"]
    CK["CLAVE CANDIDATA: Superclave mínima (sin atributos redundantes)"]
    PK["CLAVE PRIMARIA: Clave candidata elegida como medio principal de identificación"]
    FK["CLAVE FORÁNEA: Atributo que es clave primaria en otra tabla"]
    SK --> CK
    CK --> PK
    FK -.-> PK
    style PK fill:#4ecdc4,color:#fff
    style FK fill:#ff6b6b,color:#fff
```

| Tipo de Clave | Definición | Ejemplo (tabla ESTUDIANTE con: código, dni, nombre, ciclo) |
|---------------|-----------|-------------------------------------------------------------|
| **Superclave** | Cualquier conjunto de atributos que identifica unívocamente cada tupla | {código}, {dni}, {código, nombre}, {código, dni, nombre, ciclo} |
| **Clave Candidata** | Superclave **mínima** (no se puede quitar ningún atributo) | {código}, {dni} |
| **Clave Primaria** | Clave candidata **elegida** por el diseñador | {código} (elegimos esta) |
| **Clave Foránea (FK)** | Atributo que es clave primaria en otra tabla (tabla referenciada) | cod_ep (referencia a ESCUELA) |

> [!WARNING]
> `{código, nombre}` es una superclave pero **NO** es clave candidata, porque `código` por sí solo ya es superclave. No es mínima.

**Propiedades de la Clave Primaria:**
1. **Unicidad** — identifica cada fila de manera única
2. **Minimalidad** — si es compuesta, ningún subconjunto debe ser clave también

> [!TIP]
> La clave primaria debe elegirse con cuidado: sus valores NO deben modificarse nunca (o muy rara vez). Ejemplo: el número de celular puede ser único pero **no debe ser clave primaria** porque puede cambiar.

### 5.3 Esquema de una Relación

**Notación matemática:**

```
R (A1, A2, A3, …, An)
```

Donde:
- `R` = nombre de la relación
- `A1, A2, …, An` = lista de atributos
- `dom(Ai)` = dominio del atributo Ai
- **Grado** = número de atributos (`n`)

**Ejemplo:**
```
CLIENTE (id, nombre, ruc, teléfono, dirección)

dom(id) = Conjunto de números de 5 dígitos
dom(nombre) = Conjunto de nombres de clientes  
dom(ruc) = Conjunto de números de 11 dígitos
```

### 5.4 Esquema de una Base de Datos Relacional

**Definición:** Conjunto de esquemas de relación + conjunto de restricciones.

```
PROFESOR (id, nombre, fechaIngreso)
CURSO (id, nombre, creditos)
FACULTAD (id, nombre, decano)
```

### 5.5 Restricciones del Modelo Relacional ⭐⭐

> [!IMPORTANT]
> Memoriza las 4 restricciones principales. Son MUY probables en el examen.

```mermaid
graph TD
    R["Restricciones del Modelo Relacional"]
    R --> RD["1. Restricciones de DOMINIO"]
    R --> RC["2. Restricciones de CLAVE"]
    R --> RIE["3. Integridad de ENTIDAD"]
    R --> RIR["4. Integridad REFERENCIAL"]
    R --> RDF["5. Dependencias Funcionales (normalización)"]
    style RIE fill:#ff6b6b,color:#fff
    style RIR fill:#ff6b6b,color:#fff
```

#### 1. Restricciones de Dominio
- Los valores deben ser **atómicos** (indivisibles)
- Se especifican por: rangos, datos enumerados, tipos de datos (INT, CHAR, DATE, etc.)

#### 2. Restricciones de Clave
- Todas las tuplas de una relación deben ser **distintas**
- Se definen mediante superclaves, claves candidatas y claves primarias

#### 3. Restricciones de Integridad de Entidad ⭐
> **Una clave primaria NUNCA puede tener valor NULO**

#### 4. Restricciones de Integridad Referencial ⭐
> **Toda clave foránea debe referirse a una tupla EXISTENTE en la tabla referenciada**

### 5.6 Ejemplos de Violaciones de Restricciones

| Operación | Restricción Violada | Razón |
|-----------|---------------------|-------|
| `INSERT (100, 'Soler', ...)` cuando ya existe codEm=100 | **Clave** | Ya existe otra tupla con el mismo valor de clave primaria |
| `INSERT (nulo, 'Soler', ...)` como clave primaria | **Integridad de Entidad** | La clave primaria no puede ser NULL |
| `INSERT (..., nDep=9)` cuando no existe departamento 9 | **Integridad Referencial** | La FK nDep=9 no tiene correspondencia en DEPARTAMENTO |

### 5.7 Diagrama de Esquema Relacional

Representación gráfica del esquema + dependencias de claves:

```mermaid
erDiagram
    SUCURSAL {
        string nombre_sucursal PK
        string ciudad_sucursal
        float activos
    }
    CUENTA {
        string numero_cuenta PK
        string nombre_sucursal FK
        float saldo
    }
    CLIENTE {
        string nombre_cliente PK
        string calle_cliente
        string ciudad_cliente
    }
    PRESTAMO {
        string numero_prestamo PK
        string nombre_sucursal FK
        float importe
    }
    PRESTATARIO {
        string nombre_cliente FK
        string numero_prestamo FK
    }
    IMPOSITOR {
        string nombre_cliente FK
        string numero_cuenta FK
    }
    SUCURSAL ||--o{ CUENTA : "tiene"
    SUCURSAL ||--o{ PRESTAMO : "otorga"
    CLIENTE ||--o{ PRESTATARIO : ""
    PRESTAMO ||--o{ PRESTATARIO : ""
    CLIENTE ||--o{ IMPOSITOR : ""
    CUENTA ||--o{ IMPOSITOR : ""
```

---

## Tablas Comparativas

### Especialización vs. Generalización

| Aspecto | Especialización | Generalización |
|---------|----------------|----------------|
| **Dirección** | Top-Down (descendente) | Bottom-Up (ascendente) |
| **Énfasis** | Diferencias entre subtipos | Similitudes entre entidades |
| **Proceso** | Partir de un supertipo y crear subtipos | Partir de varios tipos y unificar en supertipo |
| **Pregunta guía** | "¿Qué hace DIFERENTE a cada subtipo?" | "¿Qué tienen en COMÚN estas entidades?" |

### Restricciones de Generalización (Resumen)

| | **Disjunto (d)** | **Solapado (o)** |
|---|---|---|
| **Total** | Toda entidad pertenece a **exactamente 1** subtipo | Toda entidad pertenece a **al menos 1** subtipo (puede >1) |
| **Parcial** | Una entidad puede no pertenecer a ninguno; si pertenece, es a **solo 1** | Una entidad puede no pertenecer a ninguno o pertenecer a **varios** |

### Jerarquía de Claves

| Clave | ¿Identifica unívocamente? | ¿Es mínima? | ¿Se elige? | ¿Puede ser NULL? |
|-------|--------------------------|-------------|-----------|------------------|
| **Superclave** | ✅ | No necesariamente | No | — |
| **Clave Candidata** | ✅ | ✅ | No | Preferiblemente no |
| **Clave Primaria** | ✅ | ✅ | ✅ | ❌ NUNCA |
| **Clave Foránea** | No (en su tabla) | — | — | Puede ser NULL (participación parcial) |

---

## Errores Comunes y Conceptos que se Confunden

### ❌ Error 1: Confundir Especialización con Generalización
- **Especialización** = "Tengo EMPLEADO y creo subtipos TÉCNICO y ADMINISTRATIVO" (Top-Down)
- **Generalización** = "Tengo TÉCNICO y ADMINISTRATIVO y creo supertipo EMPLEADO" (Bottom-Up)

### ❌ Error 2: Creer que "disjunto" significa "participación parcial"
- **Disjunto/Solapado** → ¿Puede pertenecer a MÁS DE UN subtipo?
- **Total/Parcial** → ¿DEBE pertenecer a algún subtipo?
- Son restricciones **independientes** que se combinan.

### ❌ Error 3: Confundir superclave con clave candidata
- {código, nombre} puede ser superclave, pero si {código} ya identifica unívocamente, NO es clave candidata porque no es mínima.

### ❌ Error 4: Pensar que clave foránea nunca puede ser NULL
- Una FK **puede ser NULL** si la participación es parcial (ej: un empleado sin departamento asignado).
- Lo que NUNCA puede ser NULL es la **clave primaria**.

### ❌ Error 5: No entender la Agregación
- La agregación NO es simplemente una relación ternaria.
- Es un mecanismo para tratar una **relación completa** como si fuera una entidad, permitiendo que participe en **otra relación**.

### ❌ Error 6: Pensar que integridad referencial = que la FK exista en la tabla
- Es al revés: el **valor** de la FK debe corresponder a un valor existente de la clave primaria en la tabla referenciada.

---

## Preguntas de recuperación

1. **¿Qué problema resuelve** la agregación en el modelo E-R extendido? ¿Por qué no basta con crear una relación ternaria o cuaternaria para representar el mismo escenario?

2. **¿Cuál es la diferencia entre** las combinaciones total+disjunto y parcial+solapado? Diseña un ejemplo de cada una usando un dominio distinto al visto en clase.

3. **¿Qué ocurriría si** implementaras una generalización como total+disjunto pero en la realidad los datos permiten solapamiento? ¿Qué tipo de errores experimentarías al insertar datos?

4. **¿Cómo explicarías a un compañero** por qué `{código, nombre}` es superclave pero no clave candidata, si ambos juntos identifican unívocamente cada tupla?

5. **¿Cuándo se utiliza** la generalización (bottom-up) frente a la especialización (top-down)? ¿Qué pregunta guía te ayuda a decidir cuál usar al modelar un nuevo sistema?

6. **¿Qué relación tiene** la integridad referencial del modelo relacional con la forma en que se implementan los subtipos en SQL? ¿Por qué la PK del subtipo debe ser también FK al supertipo?

7. **¿Qué diferencia existe entre** la restricción de integridad de entidad y la restricción de integridad referencial? ¿Puede una misma operación INSERT violar ambas al mismo tiempo? Justifica con un ejemplo.

---

## Posibles Preguntas de Examen

### Preguntas Teóricas

1. **Explique la diferencia entre generalización y especialización. ¿Cuándo usaría cada una?**

2. **Defina y diferencie las restricciones de disjunción y solapamiento en una generalización. Dé un ejemplo de cada una.**

3. **¿Qué es la restricción de completitud? Explique la diferencia entre total y parcial.**

4. **Explique qué es la agregación en el modelo E-R extendido. ¿Cuándo es necesario usarla? Dé un ejemplo.**

5. **Defina los siguientes términos del modelo relacional: relación, tupla, atributo, dominio, grado y cardinalidad.**

6. **Explique la jerarquía de claves: superclave → clave candidata → clave primaria. ¿Cuál es la diferencia entre cada una?**

7. **Mencione y explique las 4 restricciones del modelo relacional. Dé un ejemplo de violación de cada una.**

8. **¿Cuál es la diferencia entre integridad de entidad e integridad referencial?**

### Preguntas Prácticas

9. **Dada la siguiente descripción, modele usando el modelo E-R extendido (EER):**
   > En una universidad, las personas pueden ser estudiantes o profesores (o ambos). Los estudiantes pueden ser de pregrado o posgrado (nunca ambos). Los profesores tienen un atributo "registro" adicional. Los estudiantes de posgrado tienen un atributo "línea de investigación".
   
   **Identifique:** supertipos, subtipos, restricción disjunción/solapamiento, restricción total/parcial.

10. **Dado el esquema relacional:**
    ```
    EMPLEADO (codEm, nombre, fechaNac, dirección, sexo, salario, codSuper, nDep)
    DEPARTAMENTO (numDep, nombre, codDir, fechaInicDir)
    PROYECTO (numProy, nombre, ubicación, nDepa)
    ```
    **Identifique:** todas las claves primarias, claves foráneas, y explique qué restricciones de integridad se deben cumplir.

11. **¿Cuáles de las siguientes operaciones violan alguna restricción? Explique cuál y por qué:**
    - a) INSERT INTO EMPLEADO VALUES (100, 'García', ...) — si codEm=100 ya existe
    - b) INSERT INTO EMPLEADO VALUES (NULL, 'López', ...)
    - c) INSERT INTO EMPLEADO VALUES (999, 'Ruiz', ..., nDep=99) — si no existe departamento 99
    - d) INSERT INTO EMPLEADO VALUES (888, 'Torres', ..., nDep=5) — departamento 5 existe

---

> [!NOTE]
> **Siguiente parte →** [Parte 3: Semanas 6–7](parte3_semanas_6_7.md) — DDL y DML en SQL (MySQL)
