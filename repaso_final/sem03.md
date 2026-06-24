# Semana 03 — Modelo Entidad-Relación (E-R)

## Diseño de Bases de Datos · UNMSM 2026-I

---

# Objetivos

- Comprender los tres componentes del modelo E-R: entidades, atributos y relaciones.
- Diferenciar entre entidad fuerte y entidad débil.
- Clasificar los tipos de atributos (simple, compuesto, multivaluado, derivado, clave).
- Aplicar restricciones de cardinalidad (1:1, 1:N, M:N) y participación (total, parcial).
- Entender las restricciones estructurales (mín, máx).
- Dibujar diagramas E-R completos a partir de un enunciado.

---

# Conceptos clave

| Concepto | Definición | Representación |
|----------|------------|----------------|
| **Entidad** | Objeto del mundo real con existencia independiente | Rectángulo |
| **Entidad fuerte** | Tiene atributo clave propio | Rectángulo simple |
| **Entidad débil** | Depende de otra entidad, no tiene clave propia | Doble rectángulo |
| **Atributo** | Propiedad que describe a una entidad | Óvalo |
| **Relación** | Asociación entre dos o más entidades | Rombo |
| **Cardinalidad** | Cuántas entidades participan en cada lado | 1:1, 1:N, M:N |
| **Participación** | Si es obligatorio participar en la relación | Total (═══) o Parcial (───) |

---

# Explicación detallada

## 1. Componentes del Modelo E-R

El modelo Entidad-Relación (propuesto por Peter Chen en 1975) es la herramienta principal para el **diseño conceptual** de una BD. Tiene tres componentes:

```mermaid
graph TD
    ER["Modelo E-R"] --> E["🟦 Entidades<br/>(Rectángulos)"]
    ER --> A["⭕ Atributos<br/>(Óvalos)"]
    ER --> R["🔷 Relaciones<br/>(Rombos)"]
    E --> EF["Entidad Fuerte"]
    E --> ED["Entidad Débil<br/>(Doble rectángulo)"]
    A --> AS["Simple"]
    A --> AC["Compuesto"]
    A --> AM["Multivaluado<br/>(Doble óvalo)"]
    A --> AD["Derivado<br/>(Óvalo punteado)"]
    A --> AK["Clave<br/>(Subrayado)"]
```

## 2. Entidades

Una entidad es un **objeto, concepto o "cosa"** del mundo real que tiene existencia independiente. Ejemplos: un empleado, un departamento, un producto, un curso.

| Tipo | Descripción | Representación | Ejemplo |
|------|-------------|----------------|---------|
| **Entidad fuerte** | Tiene PK propia, existe independientemente | Rectángulo simple | EMPLEADO, DEPARTAMENTO |
| **Entidad débil** | No tiene PK propia, depende de una entidad propietaria | Doble rectángulo | PAGO (depende de PRÉSTAMO) |

## 3. Atributos

Los atributos son las **propiedades** que describen a las entidades. Se representan con **óvalos** conectados a su entidad.

| Tipo | Descripción | Representación | Ejemplo |
|------|-------------|----------------|---------|
| **Simple** | No se puede dividir | Óvalo normal | `nombre`, `edad` |
| **Compuesto** | Se puede dividir en sub-atributos | Óvalo con sub-óvalos | `dirección` → (calle, ciudad, CP) |
| **Multivaluado** | Puede tener múltiples valores | **Doble óvalo** | `teléfonos` (puede tener varios) |
| **Derivado** | Se calcula a partir de otro atributo | **Óvalo punteado** | `edad` (calculada desde `fecha_nacimiento`) |
| **Clave** | Identifica unívocamente a cada entidad | **Subrayado** | `dni`, `código` |

> **Regla importante:** Un atributo clave se representa subrayando su nombre dentro del óvalo.

## 4. Relaciones (Conjuntos de Relaciones)

Una relación es una **asociación** entre dos o más entidades que representa un hecho del mundo real. Se representan con **rombos**.

### Grado de una relación

El grado es el número de tipos de entidades que participan:

| Grado | Nombre | Descripción | Ejemplo |
|-------|--------|-------------|---------|
| 2 | **Binaria** | La más común | EMPLEADO *trabaja_en* DEPARTAMENTO |
| 3 | **Ternaria** | Tres entidades | PROVEEDOR *suministra* PRODUCTO a PROYECTO |
| N | **N-aria** | N entidades | Rara vez se usa |

### Atributos de relación

Cuando un dato pertenece a la **asociación** y no a ninguna entidad por separado, se convierte en atributo de la relación:

- CLIENTE **compra** ARTÍCULO → la **fecha de compra** es atributo de la relación "compra"
- EMPLEADO **trabaja_en** PROYECTO → las **horas** son atributo de la relación

## 5. Roles

Cada entidad tiene un **rol** cuando participa en una relación. Normalmente no se escriben cuando son obvios. Son necesarios en **relaciones recursivas** (la misma entidad participa más de una vez):

```mermaid
erDiagram
    EMPLEADO ||--o| EMPLEADO : "supervisa / es supervisado por"
```

En este ejemplo, EMPLEADO participa dos veces con roles diferentes:
- Rol 1: **supervisor** (el que supervisa)
- Rol 2: **supervisado** (el que es supervisado)

## 6. Restricciones de Relación ⭐

### 6.1. Razón de Cardinalidad

La cardinalidad define **cuántas** entidades de un tipo se asocian con cuántas del otro:

| Cardinalidad | Significado | Ejemplo |
|--------------|-------------|---------|
| **1:1** | Máximo una de cada lado | Empleado **dirige** Departamento |
| **1:N** | Una de A se asocia con muchas de B | Vendedor **visita** Clientes |
| **M:N** | Muchas de cada lado | Alumno **se matricula en** Curso |

### 6.2. Restricción de Participación

La participación define si es **obligatorio** que una entidad participe en una relación:

| Tipo | Representación | Significado | Ejemplo |
|------|----------------|-------------|---------|
| **Total** | Doble línea ═══ | TODA entidad DEBE participar | Todo empleado **debe** pertenecer a un departamento |
| **Parcial** | Línea simple ─── | Algunas pueden NO participar | No todo empleado **dirige** un departamento |

### Combinando cardinalidad y participación

Estas dos restricciones son **independientes** y se combinan. Es fundamental saber leer las dos juntas:

**Ejemplo completo:**
- "Todo empleado debe pertenecer a un departamento" → Participación **total** de Empleado en "pertenece"
- "No todo empleado dirige un departamento" → Participación **parcial** de Empleado en "dirige"
- "Un departamento tiene muchos empleados" → Cardinalidad **1:N** (Departamento:Empleado)
- "Un departamento es dirigido por exactamente un empleado" → Cardinalidad **1:1** en "dirige"

## 7. Entidades Débiles ⭐

Las entidades débiles son uno de los temas más evaluados. Sus características son:

1. **No poseen atributo clave propio** — no pueden identificarse solos
2. **Dependen existencialmente** de la entidad **propietaria** (fuerte)
3. Tienen una **clave parcial** (discriminante) — subrayada con línea punteada
4. Su **clave primaria** = PK de la entidad propietaria + clave parcial
5. Siempre tienen **participación total** en la relación con su propietaria
6. La relación identificadora se representa con **doble rombo**

### Ejemplo clásico: PRÉSTAMO y PAGO

```mermaid
erDiagram
    PRESTAMO ||--|{ PAGO : "tiene"
    PRESTAMO {
        string numPrestamo PK
        float importe
        date fechPrestamo
    }
    PAGO {
        string numPago "Clave parcial (discriminante)"
        date fechaPago
        float importe
    }
```

- `numPago` **no es único** por sí solo (puede haber un pago #1 para el préstamo A y otro pago #1 para el préstamo B)
- La PK de PAGO = `numPrestamo` (de PRÉSTAMO) + `numPago`
- Si se elimina el préstamo, se eliminan todos sus pagos

## 8. Restricciones Estructurales (mín, máx)

Otra forma de expresar cardinalidad + participación usando un par **(mín, máx)**:

| Componente | Significado |
|------------|-------------|
| **mín = 0** | Participación **parcial** |
| **mín > 0** | Participación **total** |
| **máx** | Cardinalidad máxima permitida |

**Interpretación:** Para cada entidad `e` de `E`, `e` debe participar en **al menos mín** y **como máximo máx** relaciones de `R`.

| Notación | Participación | Cardinalidad máxima |
|----------|---------------|---------------------|
| **(0, 1)** | Parcial | Máximo 1 |
| **(1, 1)** | Total | Exactamente 1 |
| **(0, N)** | Parcial | Sin límite |
| **(1, N)** | Total | Al menos 1 |

---

# Ejemplos

### Ejemplo 1: Diagrama E-R de un sistema universitario

```mermaid
erDiagram
    PROFESOR ||--o{ CURSO : "dicta"
    CURSO ||--o{ MATRICULA : "tiene"
    ALUMNO ||--o{ MATRICULA : "se inscribe"
    
    PROFESOR {
        int id_profesor PK
        string nombre
        string apellido
        string especialidad
    }
    ALUMNO {
        int id_alumno PK
        string nombre
        string apellido
        string correo UK
        int creditos_disponibles
    }
    CURSO {
        int id_curso PK
        string nombre_curso
        int creditos
        int docente FK
    }
    MATRICULA {
        int id_matricula PK
        int estudiante FK
        int curso FK
        timestamp fecha_matricula
    }
```

**Lectura de las relaciones:**
- Un profesor dicta **varios** cursos (1:N), pero un curso es dictado por **un** profesor
- Un alumno se inscribe en **varios** cursos (M:N a través de MATRICULA)
- MATRICULA es la tabla intermedia que resuelve la relación M:N

### Ejemplo 2: Atributos de relación (del laboratorio)

En el Lab5 SistemaVentas, la relación entre VENTA y PRODUCTO tiene atributos propios:

```sql
-- LINEA_VENTA almacena datos que no pertenecen ni a VENTA ni a PRODUCTO:
CREATE TABLE Linea_Venta (
    id_linea INT PRIMARY KEY AUTO_INCREMENT,
    cantidad INT NOT NULL,          -- atributo de la relación
    precio_unitario DECIMAL(10,2),  -- atributo de la relación
    id_venta INT NOT NULL,          -- FK → Venta
    id_producto INT NOT NULL,       -- FK → Producto
    FOREIGN KEY (id_venta) REFERENCES Venta(id_venta),
    FOREIGN KEY (id_producto) REFERENCES Producto(id_producto)
);
```

La **cantidad** y el **precio_unitario** no son atributos del producto ni de la venta — son atributos de la **relación** entre ambos.

### Ejemplo 3: Restricciones estructurales (mín, máx)

```
EMPLEADO ──(1,1)── pertenece ──(0,N)── DEPARTAMENTO
```

**Lectura:**
- Cada EMPLEADO participa en (1,1) → participación total, exactamente 1 departamento
- Cada DEPARTAMENTO participa en (0,N) → participación parcial, puede tener 0 o muchos empleados

---

# Aplicación en el proyecto

En el primer entregable del proyecto, debes dibujar el diagrama E-R del sistema. Para hacerlo bien:

1. **Identifica las entidades** del dominio (¿qué "cosas" existen?)
2. **Define los atributos** de cada entidad (¿qué propiedades tienen?)
3. **Marca las claves** (¿qué identifica unívocamente a cada entidad?)
4. **Establece las relaciones** (¿cómo se asocian las entidades entre sí?)
5. **Define la cardinalidad** de cada relación (1:1, 1:N, M:N)
6. **Determina la participación** (¿es obligatorio o parcial?)
7. **Identifica entidades débiles** si las hay

Usa herramientas como Lucidchart o Draw.io para los diagramas formales.

---

# Casos típicos de examen

1. **Dado un escenario de negocio, dibuje el diagrama E-R completo** con entidades, atributos, claves, relaciones, cardinalidades y participaciones.

2. **Defina entidad fuerte y entidad débil. ¿Cómo se forma la clave primaria de una entidad débil?**

3. **Explique la diferencia entre participación total y parcial. Dé un ejemplo de cada una.**

4. **¿Qué son las restricciones estructurales (mín, máx)? Interprete las notaciones (0, N) y (1, 1).**

5. **Identifique entidades, atributos, relaciones y cardinalidades del sistema:**
   > Los socios pueden tomar libros prestados. Cada libro tiene uno o varios autores. Se registra la fecha de préstamo y devolución.

6. **¿Cuándo un dato debe ser atributo de una relación y no de una entidad?**

---

# Errores frecuentes

| Error | Por qué es incorrecto | Corrección |
|-------|----------------------|------------|
| Confundir entidad con relación | "Compra" no es una entidad, es una relación entre Cliente y Producto | Las entidades son "cosas"; las relaciones son "asociaciones" |
| Creer que la entidad débil "no tiene clave" | SÍ tiene clave, pero es **parcial** (discriminante) | Su PK = PK propietaria + clave parcial |
| Confundir participación total con cardinalidad 1 | Participación total = TODA entidad participa (puede ser 1:N o M:N) | Cardinalidad = CUÁNTAS entidades; participación = si es OBLIGATORIO |
| Poner atributos de relación en las entidades | La fecha de compra no es del cliente ni del producto | Es atributo de la relación "compra" |
| Olvidar que la entidad débil tiene participación total | Siempre — si no tiene participación total, no es débil | Doble línea + doble rombo + doble rectángulo |
| Confundir atributo multivaluado con atributo compuesto | Multivaluado = múltiples valores (ej. teléfonos); Compuesto = subdivide (ej. dirección) | Son conceptos diferentes que pueden coexistir |

---

# Preguntas de recuperación activa

1. **Explica con tus palabras** por qué PAGO es una entidad débil en el ejemplo de préstamos bancarios. ¿Cuál es su clave parcial y cómo se forma su PK completa?

2. **¿Qué diferencia existe entre** un atributo multivaluado y un atributo compuesto? Pon un ejemplo de cada uno.

3. **¿Cómo resolverías** el modelado de un sistema donde un empleado puede supervisar a otros empleados? ¿Qué tipo de relación usarías?

4. **¿Por qué ocurre** que a veces necesitamos atributos en las relaciones y no en las entidades? Inventa un ejemplo diferente al de "fecha de compra".

5. **Dado el siguiente escenario**, identifica entidades, atributos, relaciones, cardinalidades y participaciones:
   > Un hospital tiene doctores y pacientes. Cada paciente es atendido por al menos un doctor. Un doctor puede atender muchos pacientes. Se registra la fecha de cada consulta y el diagnóstico.

---

# Autoevaluación

- [ ] ¿Puedo dibujar un diagrama E-R completo a partir de un enunciado?
- [ ] ¿Sé identificar cuándo una entidad es débil?
- [ ] ¿Puedo leer y escribir restricciones (mín, máx) correctamente?
- [ ] ¿Distingo entre participación total y parcial?
- [ ] ¿Sé cuándo un atributo va en la relación y no en la entidad?
- [ ] ¿Qué conceptos sigo confundiendo?
- [ ] ¿Qué debo volver a revisar?

---

# Resumen de una página

El **Modelo Entidad-Relación** (Peter Chen, 1975) es la herramienta principal para el diseño conceptual de BD. Tiene tres componentes: **entidades** (rectángulos), **atributos** (óvalos) y **relaciones** (rombos).

Las **entidades fuertes** tienen PK propia; las **entidades débiles** dependen de una entidad propietaria y su PK = PK propietaria + clave parcial (discriminante). Las entidades débiles siempre tienen participación total.

Los **atributos** pueden ser: simples, compuestos (subdividen), multivaluados (doble óvalo, múltiples valores), derivados (óvalo punteado, calculados) o clave (subrayados, identifican unívocamente).

Las **relaciones** tienen grado (binaria, ternaria, n-aria) y pueden tener atributos propios cuando el dato pertenece a la asociación y no a las entidades.

Las restricciones más importantes son: **cardinalidad** (1:1, 1:N, M:N — cuántas entidades participan) y **participación** (total ═══ = obligatorio; parcial ─── = opcional). Estas se combinan de forma independiente.

Las **restricciones estructurales** (mín, máx) unifican ambos conceptos: mín=0 → parcial, mín>0 → total, máx define la cardinalidad máxima. Notaciones comunes: (0,1), (1,1), (0,N), (1,N).
