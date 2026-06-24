# Semana 04 — Modelo E-R Extendido (EER)

## Diseño de Bases de Datos · UNMSM 2026-I

---

# Objetivos

- Comprender los conceptos de generalización y especialización como procesos inversos.
- Aplicar las restricciones de disjunción/solapamiento y completitud (total/parcial).
- Identificar las cuatro combinaciones posibles de restricciones.
- Entender la agregación como mecanismo para relacionar relaciones.
- Modelar jerarquías de supertipo/subtipo en diagramas E-R extendidos.

---

# Conceptos clave

| Concepto | Definición |
|----------|------------|
| **Especialización** | Proceso top-down de definir subclases a partir de un supertipo, enfocándose en las diferencias |
| **Generalización** | Proceso bottom-up de crear un supertipo a partir de varios tipos, enfocándose en las similitudes |
| **Supertipo** | Entidad que contiene los atributos comunes |
| **Subtipo** | Entidad que hereda atributos del supertipo y tiene atributos propios |
| **Disjunto (d)** | Cada entidad pertenece a máximo UN subtipo |
| **Solapado (o)** | Una entidad puede pertenecer a VARIOS subtipos simultáneamente |
| **Total** | Toda entidad del supertipo DEBE pertenecer a al menos un subtipo |
| **Parcial** | Una entidad del supertipo puede NO pertenecer a ningún subtipo |
| **Agregación** | Mecanismo para tratar una relación como si fuera una entidad |

---

# Explicación detallada

## 1. Generalización y Especialización

Son dos **procesos inversos** para modelar jerarquías de entidades:

```mermaid
graph TB
    subgraph "⬇️ Especialización (Top-Down)"
        direction TB
        P1["PERSONA"] --> E1["ESTUDIANTE"]
        P1 --> PR1["PROFESOR"]
    end
    subgraph "⬆️ Generalización (Bottom-Up)"
        direction BT
        E2["ADMINISTRATIVO"] --> EMP["EMPLEADO"]
        T2["TÉCNICO"] --> EMP
    end
```

| Concepto | Dirección | Énfasis | Pregunta guía |
|----------|-----------|---------|---------------|
| **Especialización** | Top-Down ↓ | Diferencias entre subtipos | "¿Qué hace DIFERENTE a cada subtipo?" |
| **Generalización** | Bottom-Up ↑ | Similitudes entre entidades | "¿Qué tienen en COMÚN estas entidades?" |

### Relación Supertipo ↔ Subtipo

- El **supertipo** contiene los **atributos comunes** a todos los subtipos
- Los **subtipos** **heredan TODOS** los atributos del supertipo + tienen atributos propios
- Las relaciones del supertipo se aplican automáticamente a los subtipos

**Ejemplo:**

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
        string especialidad
    }
    PROYECTO {
        string codProyecto PK
        string nombre
    }
    EMPLEADO ||--o| ADMINISTRATIVO : "es un"
    EMPLEADO ||--o| TECNICO : "es un"
    TECNICO }|--|{ PROYECTO : "trabaja en"
```

- TÉCNICO hereda dni, nombre, fechaIngreso de EMPLEADO
- Solo los TÉCNICOS trabajan en proyectos (no los administrativos)
- La relación "trabaja en" es específica del subtipo TÉCNICO

## 2. Restricciones a las Generalizaciones ⭐

Hay **dos dimensiones independientes** de restricciones. Debes evaluarlas por separado:

### 2.1. Restricción por condición vs. por usuario

| Tipo | Definición | Ejemplo |
|------|------------|---------|
| **Definida por condición** | La pertenencia se evalúa automáticamente por un atributo | `tipo = "graduado"` → ESTUDIANTE_GRADUADO |
| **Definida por el usuario** | La asignación la hace manualmente el usuario de la BD | Un profesor es asignado como "investigador" caso por caso |

### 2.2. Restricción de Disjunción vs. Solapamiento ⭐

| Restricción | Símbolo | Significado | Ejemplo |
|-------------|---------|-------------|---------|
| **Disjuntos** | **d** | Cada entidad en **máximo 1** subtipo | Estudiante es graduado O pregraduado, **nunca ambos** |
| **Solapados** | **o** | Una entidad puede estar en **varios** subtipos | Una persona puede ser empleado Y estudiante **al mismo tiempo** |

### 2.3. Restricción de Completitud ⭐

| Restricción | Significado | Ejemplo |
|-------------|-------------|---------|
| **Total** | Toda entidad **DEBE** pertenecer a al menos un subtipo | Todo estudiante DEBE ser graduado o pregraduado |
| **Parcial** | Una entidad **puede no pertenecer** a ningún subtipo | No todo profesor debe ser investigador o docente |

### 2.4. Las cuatro combinaciones ⭐⭐

Estas dos restricciones son **independientes** y se combinan en 4 posibilidades:

| Combinación | Significado | Ejemplo |
|-------------|-------------|---------|
| **Total + Disjunto** | Toda entidad en **exactamente 1** subtipo | Todo vehículo es auto O moto O camión (y solo uno) |
| **Total + Solapado** | Toda entidad en **al menos 1** subtipo (puede estar en varios) | Toda persona es empleado y/o estudiante (debe ser algo) |
| **Parcial + Disjunto** | Puede no pertenecer a ninguno; si pertenece, es a **solo 1** | Un profesor puede ser investigador O docente O ninguno |
| **Parcial + Solapado** | Puede no pertenecer a ninguno o pertenecer a **varios** | Una persona puede no ser nada, o ser empleado y/o estudiante |

```mermaid
graph TD
    subgraph "Total + Disjunto"
        V["VEHÍCULO"] -->|"d, total"| A["AUTO"]
        V -->|"d, total"| M["MOTO"]
    end
    subgraph "Parcial + Solapado"
        P["PERSONA"] -->|"o, parcial"| EMP["EMPLEADO"]
        P -->|"o, parcial"| EST["ESTUDIANTE"]
    end
```

## 3. Agregación ⭐

### El problema

El modelo E-R básico no permite expresar **relaciones entre relaciones**. A veces necesitamos que una relación participe en otra relación.

### La solución

La **agregación** trata una relación (incluyendo sus entidades participantes) como una **entidad de nivel superior**, permitiendo que participe en otras relaciones.

### Ejemplo del curso

1. Existe la relación ternaria **trabaja_en** (empleado, sucursal, trabajo)
2. Se necesita registrar qué **director** es responsable de cada combinación
3. **Sin agregación** → relación cuaternaria (ineficiente, redundante)
4. **Con agregación** → se trata **trabaja_en** como una entidad y se crea la relación **dirige** entre `trabaja_en` y `director`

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

**¿Por qué no combinar trabaja_en y dirige en una sola relación?** Porque puede haber combinaciones (empleado, sucursal, trabajo) que **no tengan director asignado**, y combinarlas causaría pérdida de información.

### Cuándo usar agregación

Usa agregación cuando:
- Necesitas que una **relación participe en otra relación**
- Combinar ambas relaciones causaría **pérdida de información** o **redundancia**
- Una relación completa necesita ser tratada como una **unidad**

---

# Ejemplos

### Ejemplo 1: Sistema universitario con generalización

```
En una universidad, las PERSONAS pueden ser ESTUDIANTES o PROFESORES (o ambos).
Los ESTUDIANTES pueden ser de PREGRADO o POSGRADO (nunca ambos).
Los PROFESORES tienen un atributo "registro".
Los ESTUDIANTES de POSGRADO tienen "línea de investigación".
```

**Análisis:**
- PERSONA → ESTUDIANTE, PROFESOR: **Solapado** (puede ser ambos) + **Parcial** (puede ser personal administrativo, ni estudiante ni profesor)
- ESTUDIANTE → PREGRADO, POSGRADO: **Disjunto** (nunca ambos) + **Total** (todo estudiante debe ser uno u otro)

### Ejemplo 2: Especialización de mascotas

```
Las MASCOTAS pueden ser PERRO o GATO.
Un perro tiene atributo "raza_pura" (boolean).
Un gato tiene atributo "indoor" (boolean).
Una mascota solo puede ser perro o gato, y toda mascota debe ser uno u otro.
```

**Restricciones:**
- **Disjunta** (d): Una mascota es PERRO o GATO, nunca ambos
- **Total**: Toda mascota DEBE ser perro o gato
- Combinación: **Total + Disjunta** → toda mascota pertenece a exactamente 1 subtipo

### Ejemplo 3: Implementación de supertipo/subtipo en SQL (adelanto de sem06)

```sql
-- Supertipo
CREATE TABLE Persona (
    dni CHAR(8) PRIMARY KEY,
    nombre VARCHAR(20) NOT NULL
);

-- Subtipo 1: La PK es TAMBIÉN FK al supertipo
CREATE TABLE Estudiante (
    dni_est CHAR(8) PRIMARY KEY REFERENCES Persona(dni),
    promedio DECIMAL(4,2)
);

-- Subtipo 2
CREATE TABLE Profesor (
    dni_prof CHAR(8) PRIMARY KEY REFERENCES Persona(dni),
    registro VARCHAR(5)
);
```

**Patrón clave:** En los subtipos, la **clave primaria es también clave foránea** que referencia al supertipo.

---

# Aplicación en el proyecto

Si tu proyecto tiene entidades que comparten atributos pero tienen diferencias específicas, usa generalización/especialización:

- **Ejemplo:** Un sistema de gestión tiene USUARIOS que pueden ser ADMINISTRADORES o CLIENTES. Los administradores tienen "nivel_acceso"; los clientes tienen "dirección_envío".
- **Diseño:** USUARIO es el supertipo, ADMINISTRADOR y CLIENTE son los subtipos.

Pregúntate:
1. ¿Hay entidades que comparten atributos? → Generalización
2. ¿Una entidad tiene subgrupos con atributos diferentes? → Especialización
3. ¿Puede pertenecer a varios subtipos? → Solapado vs. Disjunto
4. ¿Debe pertenecer obligatoriamente a alguno? → Total vs. Parcial

---

# Casos típicos de examen

1. **Explique la diferencia entre generalización y especialización. ¿Cuándo usaría cada una?**

2. **Defina y diferencie las restricciones de disjunción y solapamiento. Dé un ejemplo de cada una.**

3. **¿Qué es la restricción de completitud? Explique la diferencia entre total y parcial.**

4. **Dada una descripción, determine si la generalización es disjunta o solapada, y total o parcial:**
   > En una empresa, los empleados pueden ser técnicos, administrativos o ambos. Todos los empleados deben pertenecer a al menos una categoría.

5. **Explique qué es la agregación. ¿Cuándo es necesario usarla?**

6. **Modele usando E-R extendido:** una empresa con empleados que pueden ser de planta o contratados (nunca ambos, y todo empleado es uno u otro). Los de planta tienen antigüedad; los contratados tienen fecha de fin de contrato.

---

# Errores frecuentes

| Error | Por qué es incorrecto | Corrección |
|-------|----------------------|------------|
| Confundir especialización con generalización | Son procesos inversos | Especialización = top-down (diferencias); Generalización = bottom-up (similitudes) |
| Creer que "disjunto" = "participación parcial" | Son restricciones **diferentes e independientes** | Disjunto/Solapado = ¿puede estar en varios?; Total/Parcial = ¿debe estar en alguno? |
| No entender la agregación | No es simplemente una relación ternaria | Es un mecanismo para tratar una **relación completa** como entidad |
| Olvidar que subtipos heredan TODO del supertipo | Un subtipo tiene sus atributos propios Y todos los del supertipo | La herencia es completa y automática |
| No analizar las dos restricciones por separado | Las 4 combinaciones son posibles | Siempre evalúa disjunto/solapado Y total/parcial independientemente |

---

# Preguntas de recuperación activa

1. **Explica con tus palabras** las cuatro combinaciones de restricciones (total+disjunto, total+solapado, parcial+disjunto, parcial+solapado). Inventa un ejemplo para cada una.

2. **¿Qué diferencia existe entre** herencia en el modelo E-R extendido y herencia en programación orientada a objetos? ¿Son iguales?

3. **¿Cómo resolverías** el modelado de un sistema donde necesitas registrar qué gerente supervisa qué combinación de empleado-proyecto? ¿Usarías agregación?

4. **¿Por qué ocurre** que no siempre es posible combinar dos relaciones en una sola? ¿Qué información se perdería?

5. **Dado un diagrama E-R con una generalización**, ¿cómo determinas si es disjunta o solapada mirando los datos?

---

# Autoevaluación

- [ ] ¿Puedo identificar cuándo usar generalización vs. especialización?
- [ ] ¿Puedo determinar las restricciones (d/o, total/parcial) a partir de un enunciado?
- [ ] ¿Sé explicar la agregación con un ejemplo propio?
- [ ] ¿Puedo dibujar un diagrama EER completo?
- [ ] ¿Qué conceptos sigo confundiendo?
- [ ] ¿Qué debo volver a revisar?

---

# Resumen de una página

El modelo E-R **Extendido (EER)** agrega dos mecanismos al modelo E-R básico: **generalización/especialización** y **agregación**.

**Especialización** (top-down) parte de un supertipo y crea subtipos enfocándose en las diferencias. **Generalización** (bottom-up) parte de varios tipos y crea un supertipo enfocándose en las similitudes. Los subtipos **heredan todos** los atributos del supertipo y agregan atributos propios.

Las restricciones se aplican en **dos dimensiones independientes**: (1) **Disjunción** — `d` = máximo 1 subtipo, `o` = puede estar en varios; (2) **Completitud** — total = DEBE pertenecer a alguno, parcial = puede no pertenecer. Las cuatro combinaciones son: total+disjunto (exactamente 1), total+solapado (al menos 1), parcial+disjunto (0 o 1), parcial+solapado (0 o varios).

La **agregación** permite tratar una relación como una entidad de nivel superior para que participe en otra relación. Se usa cuando combinar ambas relaciones causaría pérdida de información.

En la implementación SQL, los subtipos se crean como tablas cuya **PK es también FK** al supertipo, garantizando que cada subtipo esté vinculado a una entidad del supertipo.
