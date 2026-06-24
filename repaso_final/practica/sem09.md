# Práctica — Semana 09: Transformación E-R a Modelo Relacional

---

## Ejercicio 1 · Concepto básico

**Enunciado:** Indica qué regla de transformación se aplica a cada componente E-R:

| Componente E-R | ¿Qué regla aplica? | ¿Qué se genera? |
|----------------|--------------------|--------------------|
| Entidad fuerte CLIENTE | | |
| Entidad débil PAGO (de PRESTAMO) | | |
| Relación 1:1 (EMPLEADO dirige DEPARTAMENTO) | | |
| Relación 1:N (DEPARTAMENTO tiene EMPLEADO) | | |
| Relación M:N (ALUMNO se_matricula CURSO) | | |
| Atributo multivaluado teléfonos de CLIENTE | | |
| Generalización PERSONA → ESTUDIANTE, PROFESOR | | |

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

| Componente E-R | Regla | ¿Qué se genera? |
|----------------|-------|-------------------|
| Entidad fuerte CLIENTE | **Regla 1** | Tabla CLIENTE con PK |
| Entidad débil PAGO | **Regla 2** | Tabla PAGO con PK = PK_PRESTAMO + discriminante, FK a PRESTAMO |
| Relación 1:1 | **Regla 3** | FK (UNIQUE) en una tabla, preferiblemente la de participación total |
| Relación 1:N | **Regla 4** | FK en el lado N (muchos) — en EMPLEADO |
| Relación M:N | **Regla 5** | Tabla intermedia MATRICULA con PK compuesta de dos FKs |
| Atributo multivaluado | **Regla 6** | Tabla separada CLIENTE_TELEFONO con FK a CLIENTE |
| Generalización | **Regla 7** | Tabla PERSONA + tablas ESTUDIANTE y PROFESOR con PK=FK a PERSONA |

</details>

---

## Ejercicio 2 · Aplicación directa

**Enunciado:** Transforma el siguiente diagrama E-R a esquema relacional. Indica PK y FK de cada tabla.

```
MEDICO (#cod_medico, *nombre, *especialidad)
PACIENTE (#cod_paciente, *nombre, *fecha_nacimiento)
Relación: MEDICO ─── atiende (M:N) ─── PACIENTE
  Atributos de la relación: fecha_consulta, diagnostico
```

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**Aplicando las reglas:**

Regla 1 → Entidades fuertes:
```
MEDICO (cod_medico PK, nombre NOT NULL, especialidad)
PACIENTE (cod_paciente PK, nombre NOT NULL, fecha_nacimiento)
```

Regla 5 → Relación M:N con atributos:
```
CONSULTA (cod_medico FK→MEDICO, cod_paciente FK→PACIENTE,
          fecha_consulta, diagnostico,
          PK(cod_medico, cod_paciente, fecha_consulta))
```

**Nota:** Incluimos `fecha_consulta` en la PK porque un mismo médico puede atender al mismo paciente en fechas diferentes. Sin la fecha, solo podríamos registrar una consulta por par médico-paciente.

**SQL:**
```sql
CREATE TABLE Medico (
    cod_medico INT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    especialidad VARCHAR(100)
);

CREATE TABLE Paciente (
    cod_paciente INT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    fecha_nacimiento DATE
);

CREATE TABLE Consulta (
    cod_medico INT,
    cod_paciente INT,
    fecha_consulta DATE,
    diagnostico TEXT,
    PRIMARY KEY (cod_medico, cod_paciente, fecha_consulta),
    FOREIGN KEY (cod_medico) REFERENCES Medico(cod_medico),
    FOREIGN KEY (cod_paciente) REFERENCES Paciente(cod_paciente)
);
```

</details>

---

## Ejercicio 3 · Caso típico de examen

**Enunciado:** Transforma el siguiente E-R completo a esquema relacional y luego a SQL:

```
EMPRESA (#ruc, *razon_social, *direccion)
TRABAJADOR (#dni, *nombre, *salario)
DEPENDIENTE (nombre_dep [discriminante], *parentesco) — entidad débil de TRABAJADOR

Relaciones:
- EMPRESA ──(1)── contrata ──(N)── TRABAJADOR (participación total del trabajador)
- TRABAJADOR ══ tiene ══ DEPENDIENTE (1:N, participación total del dependiente)
```

**Espacio para resolver:**

```sql
-- Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**Esquema relacional:**
```
EMPRESA (ruc PK, razon_social NOT NULL, direccion)
TRABAJADOR (dni PK, nombre NOT NULL, salario, ruc FK→EMPRESA NOT NULL)
DEPENDIENTE (dni_trabajador FK→TRABAJADOR, nombre_dep, parentesco,
             PK(dni_trabajador, nombre_dep))
```

**SQL:**
```sql
CREATE TABLE Empresa (
    ruc CHAR(11) PRIMARY KEY,
    razon_social VARCHAR(100) NOT NULL,
    direccion VARCHAR(200)
);

CREATE TABLE Trabajador (
    dni CHAR(8) PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    salario DECIMAL(10,2),
    ruc CHAR(11) NOT NULL,
    CONSTRAINT fk_trabajador_empresa
        FOREIGN KEY (ruc) REFERENCES Empresa(ruc)
        ON DELETE RESTRICT
);

CREATE TABLE Dependiente (
    dni_trabajador CHAR(8),
    nombre_dep VARCHAR(50),
    parentesco VARCHAR(30),
    PRIMARY KEY (dni_trabajador, nombre_dep),
    CONSTRAINT fk_dependiente_trabajador
        FOREIGN KEY (dni_trabajador) REFERENCES Trabajador(dni)
        ON DELETE CASCADE
);
```

**Decisiones aplicadas:**
- **Regla 4** (1:N): FK `ruc` en TRABAJADOR (lado N), con NOT NULL porque la participación es total.
- **Regla 2** (entidad débil): PK de DEPENDIENTE = `dni_trabajador` + `nombre_dep`. ON DELETE CASCADE porque si se borra el trabajador, se borran sus dependientes.

</details>

---

## Ejercicio 4 · Caso intermedio

**Enunciado:** ¿Dónde se coloca la FK en cada tipo de relación? Completa la tabla y justifica:

| Tipo de relación | ¿Dónde va la FK? | ¿Necesita UNIQUE? | ¿Se crea tabla nueva? |
|------------------|-------------------|--------------------|-----------------------|
| 1:1 | | | |
| 1:N | | | |
| M:N | | | |
| Entidad débil | | | |

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

| Tipo de relación | ¿Dónde va la FK? | ¿Necesita UNIQUE? | ¿Se crea tabla nueva? |
|------------------|-------------------|--------------------|-----------------------|
| **1:1** | En cualquiera de las dos tablas (preferir la de participación total) | **Sí** (para garantizar que sea 1:1 y no 1:N) | No |
| **1:N** | En el lado **N** (muchos) | No | No |
| **M:N** | En la **tabla intermedia** (tiene dos FKs) | No | **Sí** (tabla intermedia) |
| **Entidad débil** | En la tabla de la entidad débil (FK + parte de PK) | No | No (pero su PK es compuesta) |

**Justificaciones:**
- **1:1 + UNIQUE**: Sin UNIQUE, la FK permitiría múltiples referencias, convirtiendo la relación en 1:N.
- **1:N en lado N**: Si la FK estuviera en el lado "uno", necesitaríamos múltiples columnas (uno por cada relación), lo cual es imposible con un número variable.
- **M:N tabla nueva**: No hay forma de representar "muchos a muchos" con una sola FK; se necesita una tabla que combine ambas PKs.

</details>

---

## Ejercicio 5 · Caso integrador

**Enunciado:** Transforma el siguiente diagrama E-R completo (incluye generalización y atributo multivaluado) a esquema relacional y SQL:

```
VEHICULO (#placa, *marca, *modelo)
  Atributo multivaluado: colores (un vehículo puede tener varios colores)
  Especialización: TAXI, PARTICULAR — Disjunta, Parcial
    TAXI: num_licencia, zona
    PARTICULAR: nombre_propietario

CHOFER (#dni, *nombre)
Relación: CHOFER ─── conduce (M:N) ─── VEHICULO
  Atributos: fecha_asignacion
```

**Espacio para resolver:**

```sql
-- Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

```sql
-- Regla 1: Entidad fuerte VEHICULO
CREATE TABLE Vehiculo (
    placa VARCHAR(10) PRIMARY KEY,
    marca VARCHAR(30) NOT NULL,
    modelo VARCHAR(30) NOT NULL
);

-- Regla 6: Atributo multivaluado → tabla separada
CREATE TABLE Vehiculo_Color (
    placa VARCHAR(10),
    color VARCHAR(20),
    PRIMARY KEY (placa, color),
    FOREIGN KEY (placa) REFERENCES Vehiculo(placa) ON DELETE CASCADE
);

-- Regla 7: Generalización → subtipos con PK=FK
CREATE TABLE Taxi (
    placa VARCHAR(10) PRIMARY KEY,
    num_licencia VARCHAR(20),
    zona VARCHAR(50),
    FOREIGN KEY (placa) REFERENCES Vehiculo(placa) ON DELETE CASCADE
);

CREATE TABLE Particular (
    placa VARCHAR(10) PRIMARY KEY,
    nombre_propietario VARCHAR(100),
    FOREIGN KEY (placa) REFERENCES Vehiculo(placa) ON DELETE CASCADE
);

-- Regla 1: Entidad fuerte CHOFER
CREATE TABLE Chofer (
    dni CHAR(8) PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL
);

-- Regla 5: Relación M:N → tabla intermedia
CREATE TABLE Conduce (
    dni CHAR(8),
    placa VARCHAR(10),
    fecha_asignacion DATE,
    PRIMARY KEY (dni, placa, fecha_asignacion),
    FOREIGN KEY (dni) REFERENCES Chofer(dni),
    FOREIGN KEY (placa) REFERENCES Vehiculo(placa)
);
```

**Reglas aplicadas:**
- Regla 1: VEHICULO y CHOFER → tablas con PK
- Regla 5: M:N → tabla CONDUCE con PK compuesta
- Regla 6: Atributo multivaluado `colores` → tabla VEHICULO_COLOR
- Regla 7: Generalización → TAXI y PARTICULAR con PK=FK a VEHICULO
- "Parcial" significa que un vehículo puede no ser ni taxi ni particular (ej. vehículo de carga)

**Total: 6 tablas generadas.**

</details>
