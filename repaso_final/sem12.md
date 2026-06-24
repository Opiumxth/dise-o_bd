# Semana 12 — Integración y Repaso General

## Diseño de Bases de Datos · UNMSM 2026-I

---

# Objetivos

- Integrar todos los conocimientos del curso en una visión unificada.
- Dominar el flujo completo: requisitos → E-R → relacional → SQL → diseño físico → normalización.
- Ser capaz de resolver un problema de diseño de BD de principio a fin.
- Identificar conexiones entre los temas y aplicar criterios de decisión.
- Prepararse para el examen final con una perspectiva holística.

---

# Conceptos clave

| Concepto | Semana | Rol en el ciclo de diseño |
|----------|--------|---------------------------|
| **Dato vs. Información** | 01 | Punto de partida: entender qué se almacena |
| **DBMS y Arquitectura ANSI/SPARC** | 02 | Marco tecnológico y organizativo |
| **Modelo E-R** | 03 | Diseño conceptual: entidades, atributos, relaciones |
| **E-R Extendido (EER)** | 04 | Modelado avanzado: generalización, agregación |
| **Modelo Relacional** | 05 | Diseño lógico: tablas, claves, restricciones |
| **DDL** | 06 | Implementación de estructura en SQL |
| **DML** | 07 | Manipulación de datos en SQL |
| **Álgebra Relacional** | 08 | Fundamento teórico de las consultas |
| **Transformación E-R → Relacional** | 09 | Puente entre diseño conceptual y lógico |
| **Diseño Físico** | 10 | Optimización de almacenamiento e índices |
| **Normalización** | 11 | Calidad del diseño, eliminación de anomalías |

---

# Explicación detallada

## 1. El ciclo completo de diseño

Todo el curso sigue un flujo lógico que debes dominar de principio a fin:

```mermaid
flowchart TD
    A["📋 1. Análisis de requisitos<br/>(Sem 01-02)"] --> B["🎨 2. Diseño conceptual<br/>(Sem 03-04: Modelo E-R / EER)"]
    B --> C["📐 3. Transformación<br/>(Sem 09: E-R → Relacional)"]
    C --> D["🔑 4. Diseño lógico<br/>(Sem 05: Modelo Relacional)"]
    D --> E["✅ 5. Normalización<br/>(Sem 11: 1FN → 3FN)"]
    E --> F["🔧 6. Implementación SQL<br/>(Sem 06-07: DDL + DML)"]
    F --> G["💾 7. Diseño físico<br/>(Sem 10: Índices, almacenamiento)"]
    G --> H["🧮 8. Validación<br/>(Sem 08: Álgebra Relacional)"]
```

## 2. Decisiones clave en cada fase

### Fase 1: Análisis (¿Qué datos necesito?)

| Pregunta | Técnica |
|----------|---------|
| ¿Qué información requiere la organización? | Entrevistas, documentos, análisis de procesos |
| ¿Qué datos existen actualmente? | Inventario de fuentes de datos |
| ¿Qué problemas tiene el sistema actual? | Identificar redundancia, inconsistencia |

### Fase 2: Diseño Conceptual (¿Cómo se relacionan los datos?)

| Decisión | Criterio |
|----------|----------|
| ¿Es entidad o atributo? | Si tiene atributos propios y/o relaciones → entidad |
| ¿Es entidad fuerte o débil? | Si no tiene PK propia y depende de otra → débil |
| ¿Qué cardinalidad? | Analizar cuántas de A se asocian con cuántas de B |
| ¿Participación total o parcial? | ¿TODA entidad DEBE participar? |
| ¿Generalización/Especialización? | ¿Hay subtipos con atributos diferentes? |
| ¿Disjunto o solapado? | ¿Puede pertenecer a varios subtipos? |

### Fase 3: Transformación E-R → Relacional

| Componente E-R | Regla de transformación |
|----------------|------------------------|
| Entidad fuerte | Tabla con PK |
| Entidad débil | Tabla con PK compuesta (PK propietaria + discriminante) |
| Relación 1:1 | FK (UNIQUE) en tabla con participación total |
| Relación 1:N | FK en el lado N |
| Relación M:N | Tabla intermedia con PK compuesta |
| Atributo multivaluado | Tabla separada |
| Generalización | Supertipo + subtipos con PK=FK |

### Fase 4: Normalización (¿Mi diseño es correcto?)

| Paso | Verificación |
|------|-------------|
| 1FN | ¿Todos los valores son atómicos? |
| 2FN | ¿Hay dependencias parciales? (solo PK compuesta) |
| 3FN | ¿Hay dependencias transitivas? |
| FNBC | ¿Todo determinante es superclave? |

### Fase 5: Implementación SQL

| Elemento | Comandos SQL |
|----------|-------------|
| Crear estructura | CREATE TABLE con PK, FK, CHECK, UNIQUE, NOT NULL |
| Poblar datos | INSERT INTO |
| Consultar | SELECT con JOIN, GROUP BY, HAVING, subconsultas |
| Modificar | ALTER TABLE, UPDATE, DELETE |

### Fase 6: Diseño Físico (¿Cómo optimizo?)

| Decisión | Criterio |
|----------|----------|
| ¿Crear índice? | Columna frecuente en WHERE/JOIN, alta selectividad |
| ¿B-tree o hash? | Rangos → B-tree; exacto → hash |
| ¿Desnormalizar? | Solo con evidencia de problemas de rendimiento |

## 3. Conexiones entre temas que el examen puede explotar

```mermaid
graph LR
    A["Entidad débil<br/>(Sem 03)"] -->|"se transforma en"| B["PK compuesta<br/>(Sem 05, 09)"]
    B -->|"se implementa con"| C["CREATE TABLE<br/>PK + FK + CASCADE<br/>(Sem 06)"]
    
    D["Relación M:N<br/>(Sem 03)"] -->|"se transforma en"| E["Tabla intermedia<br/>(Sem 09)"]
    E -->|"se consulta con"| F["JOIN múltiple<br/>(Sem 07)"]
    F -->|"equivale a"| G["Join natural ⋈<br/>(Sem 08)"]
    
    H["Generalización<br/>(Sem 04)"] -->|"se implementa con"| I["PK = FK al supertipo<br/>(Sem 06, 09)"]
    
    J["Redundancia<br/>(Sem 01)"] -->|"se elimina con"| K["Normalización<br/>(Sem 11)"]
    K -->|"a veces se revierte con"| L["Desnormalización<br/>(Sem 10)"]
```

## 4. Patrones integrados del Lab5

El Lab5 (SistemaUniversidad y SistemaVentas) ilustra el ciclo completo:

```sql
-- DISEÑO CONCEPTUAL: Profesor (1) --- dicta --- (N) Curso
-- TRANSFORMACIÓN: FK 'docente' en Curso (lado N)
-- IMPLEMENTACIÓN DDL:
CREATE TABLE Curso (
    id_curso INT PRIMARY KEY AUTO_INCREMENT,
    nombre_curso VARCHAR(100) NOT NULL,
    creditos INT CHECK (creditos > 0),
    docente INT,
    CONSTRAINT fk_curso_profesor
        FOREIGN KEY (docente) REFERENCES Profesor(id_profesor)
        ON DELETE SET NULL ON UPDATE CASCADE
);

-- CONSULTA DML con JOIN + GROUP BY + HAVING:
SELECT p.nombre, p.apellido,
    COUNT(c.id_curso) AS cantidad_cursos,
    SUM(c.creditos) AS total_creditos
FROM Profesor p
JOIN Curso c ON p.id_profesor = c.docente
GROUP BY p.id_profesor, p.nombre, p.apellido;

-- ÁLGEBRA RELACIONAL equivalente:
-- π nombre, apellido, COUNT(id_curso), SUM(creditos)
--   (PROFESOR ⋈ (id_profesor=docente) CURSO)
--   GROUP BY id_profesor, nombre, apellido
```

## 5. Checklist de preparación para el examen final

### Lo que seguro aparecerá

- [ ] Diagrama E-R a partir de un caso de negocio
- [ ] Transformar E-R completo a esquema relacional
- [ ] Escribir CREATE TABLE con todas las restricciones
- [ ] Consultas con JOIN + GROUP BY + HAVING
- [ ] Identificar y resolver violaciones de integridad
- [ ] Normalizar una tabla hasta 3FN

### Lo que probablemente aparecerá

- [ ] Generalización/Especialización con restricciones
- [ ] Expresiones de álgebra relacional
- [ ] Subconsultas
- [ ] Índices y justificación de diseño físico

### Lo que podría aparecer

- [ ] Notación Barker
- [ ] Desnormalización justificada
- [ ] FNBC
- [ ] División en álgebra relacional

---

# Ejemplos

### Ejemplo integrador: De requisitos a SQL

**Requisito:** "Una librería vende libros. Cada libro tiene uno o varios autores. Los clientes compran libros, registrando la fecha y la cantidad. Un autor puede escribir varios libros."

**Paso 1 — E-R:**
- Entidades: LIBRO, AUTOR, CLIENTE
- Relaciones: AUTOR *escribe* LIBRO (M:N), CLIENTE *compra* LIBRO (M:N, atributos: fecha, cantidad)

**Paso 2 — Transformación (Reglas 1 y 5):**
```
AUTOR (id_autor PK, nombre)
LIBRO (isbn PK, titulo, precio)
CLIENTE (id_cliente PK, nombre, email)
ESCRIBE (id_autor FK, isbn FK, PK(id_autor, isbn))
COMPRA (id_cliente FK, isbn FK, fecha, cantidad, PK(id_cliente, isbn, fecha))
```

**Paso 3 — Normalización:** Cada tabla ya está en 3FN ✅

**Paso 4 — SQL:**
```sql
CREATE TABLE Autor (
    id_autor INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(100) NOT NULL
);
CREATE TABLE Libro (
    isbn VARCHAR(13) PRIMARY KEY,
    titulo VARCHAR(200) NOT NULL,
    precio DECIMAL(8,2) CHECK (precio > 0)
);
CREATE TABLE Cliente (
    id_cliente INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE
);
CREATE TABLE Escribe (
    id_autor INT,
    isbn VARCHAR(13),
    PRIMARY KEY (id_autor, isbn),
    FOREIGN KEY (id_autor) REFERENCES Autor(id_autor),
    FOREIGN KEY (isbn) REFERENCES Libro(isbn)
);
CREATE TABLE Compra (
    id_cliente INT,
    isbn VARCHAR(13),
    fecha DATE,
    cantidad INT CHECK (cantidad > 0),
    PRIMARY KEY (id_cliente, isbn, fecha),
    FOREIGN KEY (id_cliente) REFERENCES Cliente(id_cliente),
    FOREIGN KEY (isbn) REFERENCES Libro(isbn)
);

-- Consulta: Libros más vendidos con nombre de autor
SELECT l.titulo, a.nombre AS autor, SUM(c.cantidad) AS total_vendido
FROM Libro l
JOIN Escribe e ON l.isbn = e.isbn
JOIN Autor a ON e.id_autor = a.id_autor
JOIN Compra c ON l.isbn = c.isbn
GROUP BY l.isbn, l.titulo, a.nombre
HAVING SUM(c.cantidad) > 5
ORDER BY total_vendido DESC;
```

---

# Aplicación en el proyecto

La presentación final del proyecto integra TODO:

1. **Diagrama E-R / EER** del sistema completo
2. **Esquema relacional** con todas las claves y restricciones
3. **Scripts SQL** de creación, inserción y consultas
4. **Justificación** de decisiones de diseño (ON DELETE, índices, normalización)

Prepara una narrativa que conecte cada fase con la siguiente, demostrando que entiendes el **porqué** detrás de cada decisión.

---

# Casos típicos de examen

1. **Dado un caso de negocio completo, realice todas las fases:** diagrama E-R, transformación a relacional, normalización, implementación SQL y consultas.

2. **Identifique errores** en un esquema relacional dado (violaciones de integridad, problemas de normalización, FK mal ubicadas).

3. **Compare dos diseños alternativos** para el mismo problema y argumente cuál es mejor.

4. **Traduzca una consulta SQL compleja a álgebra relacional** (o viceversa).

5. **Dado un esquema no normalizado, normalice hasta 3FN** y escriba las sentencias CREATE TABLE resultantes.

---

# Errores frecuentes

| Error | Corrección |
|-------|------------|
| Diseñar directamente en SQL sin pasar por E-R | Siempre empezar con el modelo conceptual |
| No verificar normalización después de la transformación | Las reglas de transformación no garantizan 3FN automáticamente |
| Confundir diseño lógico con diseño físico | Lógico = tablas y claves; Físico = índices y almacenamiento |
| Olvidar los atributos de relación al transformar | Los atributos de relaciones M:N van en la tabla intermedia |
| No conectar las fases del diseño | Cada fase depende de la anterior; los errores se propagan |
| Crear índices sin considerar los patrones de consulta | Los índices deben responder a consultas reales y frecuentes |

---

# Preguntas de recuperación activa

1. **Explica con tus palabras** el flujo completo de diseño de una BD, desde los requisitos hasta la implementación física. ¿Cuáles son las fases y qué produce cada una?

2. **¿Qué diferencia existe entre** el papel del modelo E-R y el del modelo relacional en el proceso de diseño?

3. **¿Cómo resolverías** un problema donde el diseño normalizado produce consultas demasiado lentas? ¿Qué herramientas tienes?

4. **¿Por qué ocurre** que un diseño que funciona correctamente en el modelo E-R puede tener problemas de normalización al transformarlo a tablas?

5. **Si tuvieras que diseñar una BD para un nuevo sistema desde cero**, ¿cuáles serían tus primeros 5 pasos?

---

# Autoevaluación

- [ ] ¿Puedo resolver un problema de BD completo de principio a fin?
- [ ] ¿Domino las conexiones entre los temas (E-R → Relacional → SQL → Normalización)?
- [ ] ¿Puedo justificar cada decisión de diseño?
- [ ] ¿Sé traducir entre álgebra relacional y SQL?
- [ ] ¿Puedo identificar errores en un diseño ajeno?
- [ ] ¿Qué temas necesito repasar antes del examen?
- [ ] ¿Me siento preparado para el examen final?

---

# Resumen de una página

La **semana 12** integra todo el curso en un flujo unificado: (1) Análisis de requisitos → (2) Diseño conceptual con modelo E-R/EER → (3) Transformación a modelo relacional usando las 7 reglas → (4) Verificación mediante normalización (1FN→3FN) → (5) Implementación con DDL (CREATE TABLE, restricciones) y DML (INSERT, SELECT, JOIN, GROUP BY) → (6) Optimización con diseño físico (índices, organización de archivos) → (7) Validación con álgebra relacional.

Las **conexiones clave** entre temas son: la entidad débil se transforma en PK compuesta con CASCADE; la relación M:N genera tabla intermedia que se consulta con JOINs múltiples; la generalización se implementa con PK=FK al supertipo; la redundancia (sem01) se elimina con normalización (sem11) pero a veces se reintroduce con desnormalización (sem10).

Para el **examen final**, lo más probable es: diagrama E-R completo a partir de un caso, transformación a relacional, CREATE TABLE con todas las restricciones, consultas con JOIN+GROUP BY+HAVING, y normalización. Prepárate también para álgebra relacional, subconsultas, y justificación de decisiones de diseño.

La filosofía del curso es: **un buen diseño previene problemas**. No se trata de escribir SQL rápido, sino de diseñar correctamente desde el inicio para que la implementación sea natural y el mantenimiento sea sencillo.
