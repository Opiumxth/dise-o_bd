# Semana 09 — Transformación E-R a Modelo Relacional

## Diseño de Bases de Datos · UNMSM 2026-I

---

# Objetivos

- Dominar el proceso sistemático de transformar un diagrama E-R a un esquema relacional.
- Aplicar las 7 reglas de transformación.
- Conocer la Notación Barker como alternativa al modelo E-R clásico.
- Transformar entidades fuertes, débiles, relaciones 1:1, 1:N, M:N, atributos multivaluados y generalizaciones.

---

# Conceptos clave

| Concepto | Definición |
|----------|------------|
| **Transformación** | Proceso de convertir un diagrama E-R en un conjunto de tablas relacionales |
| **Regla de mapeo** | Procedimiento específico para transformar cada tipo de componente E-R |
| **Notación Barker** | Notación alternativa para diagramas E-R usada por Oracle |

---

# Explicación detallada

## 1. El proceso de transformación

La transformación E-R → Relacional es un proceso **sistemático** de 7 pasos. Cada componente del diagrama E-R se transforma siguiendo una regla específica:

```mermaid
flowchart LR
    A["Diagrama E-R<br/>(Diseño conceptual)"] -->|"7 reglas de<br/>transformación"| B["Esquema Relacional<br/>(Diseño lógico)"]
    B -->|"CREATE TABLE"| C["SQL<br/>(Implementación)"]
```

## 2. Las 7 reglas de transformación ⭐⭐

### Regla 1: Entidad fuerte → Tabla

Cada entidad fuerte se convierte en una tabla. Sus atributos se convierten en columnas. El atributo clave se convierte en la PK.

```
EMPLEADO(#dni, *nombre, *fecha_ingreso, *salario)

→ CREATE TABLE Empleado (
      dni CHAR(8) PRIMARY KEY,
      nombre VARCHAR(50) NOT NULL,
      fecha_ingreso DATE,
      salario DECIMAL(10,2)
  );
```

### Regla 2: Entidad débil → Tabla con PK compuesta

La entidad débil se convierte en una tabla cuya PK es la combinación de: PK de la entidad propietaria + clave parcial (discriminante). La PK del propietario se incluye también como FK.

```
PRESTAMO(#numPrestamo) ═══ tiene ═══ PAGO(numPago, fechaPago, importe)

→ CREATE TABLE Pago (
      numPrestamo INT,
      numPago INT,
      fechaPago DATE,
      importe DECIMAL(10,2),
      PRIMARY KEY (numPrestamo, numPago),
      FOREIGN KEY (numPrestamo) REFERENCES Prestamo(numPrestamo)
          ON DELETE CASCADE
  );
```

### Regla 3: Relación 1:1 → FK en una de las dos tablas

La FK se coloca en **cualquiera** de las dos tablas, pero se **prefiere** la que tiene participación total (así la FK será NOT NULL).

```
EMPLEADO ──(0,1)── dirige ──(1,1)── DEPARTAMENTO

→ -- FK en DEPARTAMENTO (participación total)
  ALTER TABLE Departamento
      ADD COLUMN director CHAR(8) UNIQUE
      REFERENCES Empleado(dni);
  -- UNIQUE porque es 1:1
```

### Regla 4: Relación 1:N → FK en el lado "muchos" (N)

La FK se coloca en la tabla del lado N (el lado "muchos").

```
DEPARTAMENTO ──(1)── tiene ──(N)── EMPLEADO

→ ALTER TABLE Empleado
      ADD COLUMN num_dep INT NOT NULL
      REFERENCES Departamento(num_dep);
```

**Del Lab5:**
```sql
-- Profesor (1) --- dicta --- (N) Curso
-- FK 'docente' va en Curso (lado N)
CREATE TABLE Curso (
    id_curso INT PRIMARY KEY AUTO_INCREMENT,
    nombre_curso VARCHAR(100) NOT NULL,
    docente INT,  -- FK al lado "uno"
    FOREIGN KEY (docente) REFERENCES Profesor(id_profesor)
);
```

### Regla 5: Relación M:N → Tabla intermedia

Se crea una **nueva tabla** con dos FK (una por cada entidad participante). La PK de la nueva tabla es **compuesta** por ambas FK (más cualquier atributo que sea clave parcial si lo hay).

```
ALUMNO ──(M)── se_matricula ──(N)── CURSO
                atributos: fecha

→ CREATE TABLE Matricula (
      id_alumno INT,
      id_curso INT,
      fecha DATE,
      PRIMARY KEY (id_alumno, id_curso),
      FOREIGN KEY (id_alumno) REFERENCES Alumno(id_alumno),
      FOREIGN KEY (id_curso) REFERENCES Curso(id_curso)
  );
```

### Regla 6: Atributo multivaluado → Tabla separada

Cada atributo multivaluado se convierte en una tabla separada con FK a la entidad original.

```
EMPLEADO tiene atributo multivaluado: teléfonos

→ CREATE TABLE Empleado_Telefono (
      dni_empleado CHAR(8),
      telefono VARCHAR(20),
      PRIMARY KEY (dni_empleado, telefono),
      FOREIGN KEY (dni_empleado) REFERENCES Empleado(dni)
  );
```

### Regla 7: Generalización/Especialización → Supertipo + Subtipos

El supertipo se convierte en una tabla. Cada subtipo se convierte en una tabla cuya **PK es también FK** al supertipo.

```
PERSONA → ESTUDIANTE, PROFESOR (solapado, parcial)

→ CREATE TABLE Persona (
      dni CHAR(8) PRIMARY KEY,
      nombre VARCHAR(50) NOT NULL
  );
  
  CREATE TABLE Estudiante (
      dni_est CHAR(8) PRIMARY KEY REFERENCES Persona(dni),
      promedio DECIMAL(4,2)
  );
  
  CREATE TABLE Profesor (
      dni_prof CHAR(8) PRIMARY KEY REFERENCES Persona(dni),
      registro VARCHAR(5)
  );
```

## 3. Resumen del proceso completo

```
1. Cada ENTIDAD FUERTE     → CREATE TABLE con PK
2. Cada ENTIDAD DÉBIL      → CREATE TABLE con PK = PK_propietaria + discriminante + FK
3. Cada RELACIÓN 1:1       → FK en cualquiera (preferir participación total) + UNIQUE
4. Cada RELACIÓN 1:N       → FK en el lado "muchos" (N)
5. Cada RELACIÓN M:N       → Tabla intermedia con dos FK (PK compuesta)
6. Cada ATRIBUTO MULTIVAL.  → Tabla separada con FK a la entidad
7. Cada GENERALIZACIÓN     → Supertipo + Subtipos con PK=FK al supertipo
```

## 4. Notación Barker

La Notación Barker (creada por Richard Barker para Oracle) es una alternativa visual al modelo E-R clásico de Chen:

| Elemento | Chen | Barker |
|----------|------|--------|
| Entidad | Rectángulo | Rectángulo con esquinas redondeadas |
| Atributo | Óvalo | Línea dentro del rectángulo |
| Relación | Rombo | Línea entre entidades |
| Obligatorio | Doble línea | Línea sólida |
| Opcional | Línea simple | Línea punteada |
| Uno | 1 | Sin marca (o una línea vertical) |
| Muchos | N/M | Pata de gallo (crow's foot) |
| Clave | Subrayado | # antes del atributo |
| Obligatorio | * | * antes del atributo |
| Opcional | ○ | ○ antes del atributo |

**Convenciones de Barker:**
- Los nombres de entidades van en **singular y mayúsculas**
- Las relaciones se leen en **ambas direcciones** como frases
- `#` = clave primaria
- `*` = obligatorio (NOT NULL)
- `○` = opcional (puede ser NULL)

---

# Ejemplos

### Ejemplo completo: Clínica veterinaria

**Diagrama E-R:**
- DUEÑO(#dni, *nombre, *teléfono)
- MASCOTA(#codMascota, *nombre, *especie, *raza)
- VETERINARIO(#codVet, *nombre, *especialidad)
- VACUNA(*nombreVacuna, *fechaVacuna) — entidad débil de MASCOTA
- DUEÑO ═══ tiene (1:N) ─── MASCOTA
- VETERINARIO ─── atiende (M:N) ─── MASCOTA (atributos: fecha, diagnóstico)
- MASCOTA ═══ registra (1:N) ═══ VACUNA

**Transformación paso a paso:**

```sql
-- Regla 1: Entidades fuertes
CREATE TABLE Dueno (
    dni CHAR(8) PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    telefono VARCHAR(20)
);

CREATE TABLE Veterinario (
    codVet INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(50) NOT NULL,
    especialidad VARCHAR(100)
);

-- Regla 4: Relación 1:N (Dueño-Mascota) → FK en Mascota
CREATE TABLE Mascota (
    codMascota INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(50) NOT NULL,
    especie VARCHAR(30),
    raza VARCHAR(50),
    dni_dueno CHAR(8) NOT NULL,  -- FK, participación total
    FOREIGN KEY (dni_dueno) REFERENCES Dueno(dni) ON DELETE RESTRICT
);

-- Regla 2: Entidad débil (Vacuna)
CREATE TABLE Vacuna (
    codMascota INT NOT NULL,
    nombreVacuna VARCHAR(50) NOT NULL,
    fechaVacuna DATE NOT NULL,
    PRIMARY KEY (codMascota, nombreVacuna, fechaVacuna),
    FOREIGN KEY (codMascota) REFERENCES Mascota(codMascota) ON DELETE CASCADE
);

-- Regla 5: Relación M:N (Veterinario-Mascota = Consulta)
CREATE TABLE Consulta (
    codVet INT,
    codMascota INT,
    fecha DATE,
    diagnostico TEXT,
    PRIMARY KEY (codVet, codMascota, fecha),
    FOREIGN KEY (codVet) REFERENCES Veterinario(codVet),
    FOREIGN KEY (codMascota) REFERENCES Mascota(codMascota)
);
```

---

# Aplicación en el proyecto

El segundo entregable del proyecto requiere exactamente este proceso:

1. Toma tu diagrama E-R del primer entregable
2. Aplica las 7 reglas de transformación
3. Genera el esquema relacional
4. Escribe los scripts SQL (CREATE TABLE)

Verifica que cada regla fue aplicada correctamente checando:
- ¿Todas las entidades fuertes tienen su tabla?
- ¿Las relaciones M:N tienen tabla intermedia?
- ¿Las FK están en el lado correcto?
- ¿Las entidades débiles tienen PK compuesta?

---

# Casos típicos de examen

1. **Dado un diagrama E-R, transforme a esquema relacional indicando PK, FK y restricciones.**

2. **¿Dónde se coloca la FK en una relación 1:N? ¿Y en una 1:1?**

3. **¿Cómo se transforma una relación M:N?**

4. **¿Cómo se transforma un atributo multivaluado?**

5. **¿Cómo se implementa una generalización en tablas?**

---

# Errores frecuentes

| Error | Corrección |
|-------|------------|
| Poner la FK en el lado "uno" de una relación 1:N | La FK va en el lado **"muchos"** (N) |
| No crear tabla intermedia para relaciones M:N | Siempre necesitas una tabla intermedia con PK compuesta |
| Olvidar que la PK del subtipo es también FK | `PK REFERENCES Supertipo(pk)` |
| No poner UNIQUE en FK de relaciones 1:1 | Sin UNIQUE, la relación podría ser 1:N |
| Olvidar los atributos de relación en la tabla intermedia | Los atributos de la relación van en la tabla intermedia o en la tabla que tiene la FK |
| No usar ON DELETE CASCADE para entidades débiles | La entidad débil debe eliminarse si se elimina la propietaria |

---

# Preguntas de recuperación activa

1. **Explica con tus palabras** el proceso completo de transformar una relación M:N con atributos a una tabla relacional.

2. **¿Qué diferencia existe entre** la transformación de una relación 1:1 y una 1:N?

3. **¿Cómo resolverías** la transformación de un atributo compuesto multivaluado (ej. direcciones con calle, ciudad, CP)?

4. **¿Por qué ocurre** que en una relación 1:1, es preferible poner la FK en la entidad con participación total?

5. **Dado un diagrama E-R con 3 entidades fuertes, 1 débil, relaciones 1:N y M:N**, ¿cuántas tablas tendrás al final? Justifica.

---

# Autoevaluación

- [ ] ¿Puedo aplicar las 7 reglas de transformación sin dudar?
- [ ] ¿Sé dónde colocar la FK en cada tipo de relación?
- [ ] ¿Puedo transformar un diagrama E-R completo a SQL?
- [ ] ¿Conozco la Notación Barker y sus diferencias con Chen?
- [ ] ¿Qué conceptos sigo confundiendo?
- [ ] ¿Qué debo volver a revisar?

---

# Resumen de una página

La **transformación E-R → Relacional** sigue 7 reglas sistemáticas:

1. **Entidad fuerte** → Tabla con PK
2. **Entidad débil** → Tabla con PK compuesta (PK propietaria + discriminante) y FK con CASCADE
3. **Relación 1:1** → FK en cualquier tabla (preferir participación total) + UNIQUE
4. **Relación 1:N** → FK en el lado N (muchos)
5. **Relación M:N** → Tabla intermedia con PK compuesta de dos FKs
6. **Atributo multivaluado** → Tabla separada con FK
7. **Generalización** → Supertipo como tabla + subtipos con PK = FK al supertipo

Las reglas más evaluadas en examen son la 4 (1:N → FK en lado N) y la 5 (M:N → tabla intermedia).

La **Notación Barker** es una alternativa visual a Chen: usa rectángulos redondeados, pata de gallo (crow's foot) para "muchos", línea sólida para obligatorio, punteada para opcional. Los atributos se marcan con `#` (clave), `*` (obligatorio) y `○` (opcional).
