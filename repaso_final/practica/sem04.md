# Práctica — Semana 04: Modelo E-R Extendido (EER)

---

## Ejercicio 1 · Concepto básico

**Enunciado:** Para cada escenario, determina si las restricciones de la generalización son: **(d) disjunta o (o) solapada**, y **total o parcial**.

a) PERSONA → HOMBRE, MUJER. Toda persona es hombre o mujer, nunca ambos.
b) EMPLEADO → DOCENTE, INVESTIGADOR. Un empleado puede ser ambos. No todo empleado es docente o investigador.
c) VEHICULO → AUTO, MOTO, CAMION. Un vehículo es exactamente uno de los tres.
d) PRODUCTO → ALIMENTO, BEBIDA. Algunos productos no son ni alimento ni bebida (ej. artículos de limpieza). Un producto nunca es ambos.

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

| Escenario | Disjunción | Completitud | Combinación |
|-----------|-----------|-------------|-------------|
| a) PERSONA → HOMBRE, MUJER | **d** (disjunta) — nunca ambos | **Total** — toda persona es uno u otro | Total + Disjunta: exactamente 1 subtipo |
| b) EMPLEADO → DOCENTE, INVESTIGADOR | **o** (solapada) — puede ser ambos | **Parcial** — puede no ser ninguno | Parcial + Solapada: 0 o varios subtipos |
| c) VEHICULO → AUTO, MOTO, CAMION | **d** (disjunta) — exactamente uno | **Total** — todo vehículo es uno de los tres | Total + Disjunta: exactamente 1 subtipo |
| d) PRODUCTO → ALIMENTO, BEBIDA | **d** (disjunta) — nunca ambos | **Parcial** — puede no ser ninguno | Parcial + Disjunta: 0 o 1 subtipo |

</details>

---

## Ejercicio 2 · Aplicación directa

**Enunciado:** Modela la siguiente jerarquía de generalización/especialización e indica los atributos de cada nivel:

> "En un hospital, existen PERSONAS con DNI y nombre. Las personas pueden ser PACIENTES o PERSONAL_MEDICO (o ambos, por ejemplo un médico que se atiende en el mismo hospital). Todo persona registrada debe ser al menos uno de los dos. Los PACIENTES tienen número de seguro y fecha de ingreso. El PERSONAL_MEDICO tiene registro profesional y especialidad. Además, el personal médico puede ser MEDICO o ENFERMERO (nunca ambos, y todo personal médico debe ser uno u otro). Los MEDICOS tienen consultorio. Los ENFERMEROS tienen turno."

Responde:
a) ¿Cuántas generalizaciones hay?
b) Para cada una, ¿cuáles son las restricciones?
c) Lista los atributos heredados de cada subtipo.

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**a) Hay 2 generalizaciones:**

1. PERSONA → PACIENTE, PERSONAL_MEDICO
2. PERSONAL_MEDICO → MEDICO, ENFERMERO

**b) Restricciones:**

| Generalización | Disjunción | Completitud |
|---------------|-----------|-------------|
| PERSONA → PACIENTE, PERSONAL_MEDICO | **o** (solapada) — puede ser ambos | **Total** — debe ser al menos uno |
| PERSONAL_MEDICO → MEDICO, ENFERMERO | **d** (disjunta) — nunca ambos | **Total** — debe ser uno u otro |

**c) Atributos heredados:**

| Entidad | Atributos propios | Atributos heredados |
|---------|-------------------|---------------------|
| PERSONA | #DNI, nombre | — |
| PACIENTE | num_seguro, fecha_ingreso | DNI, nombre (de PERSONA) |
| PERSONAL_MEDICO | registro_profesional, especialidad | DNI, nombre (de PERSONA) |
| MEDICO | consultorio | DNI, nombre (de PERSONA) + registro_profesional, especialidad (de PERSONAL_MEDICO) |
| ENFERMERO | turno | DNI, nombre (de PERSONA) + registro_profesional, especialidad (de PERSONAL_MEDICO) |

</details>

---

## Ejercicio 3 · Caso típico de examen

**Enunciado:** Explica con un ejemplo propio la diferencia entre especialización y generalización. Tu ejemplo debe:
- Incluir al menos un supertipo y dos subtipos
- Indicar claramente la dirección del proceso (top-down o bottom-up)
- Identificar atributos comunes y específicos

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**Ejemplo de especialización (top-down):**

Partimos de la entidad CUENTA_BANCARIA con atributos comunes: número_cuenta, saldo, fecha_apertura.

Especializamos en:
- CUENTA_AHORRO: atributo propio → tasa_interes
- CUENTA_CORRIENTE: atributo propio → límite_sobregiro

Dirección: Top-Down ↓ — Partimos del supertipo y creamos subtipos enfocándonos en las **diferencias** (qué hace diferente a una cuenta de ahorro vs corriente).

**Ejemplo de generalización (bottom-up):**

Tenemos dos entidades: CAMION con atributos (placa, marca, capacidad_carga) y AUTO con atributos (placa, marca, num_pasajeros).

Generalizamos en VEHICULO con atributos comunes: placa, marca.

Dirección: Bottom-Up ↑ — Partimos de los subtipos y creamos un supertipo enfocándonos en las **similitudes** (ambos tienen placa y marca).

</details>

---

## Ejercicio 4 · Caso intermedio

**Enunciado:** ¿Cuándo se necesita **agregación** en el modelo E-R? Dado el siguiente escenario, modela con y sin agregación. Explica por qué la versión con agregación es mejor.

> "Los ESTUDIANTES realizan PRÁCTICAS en EMPRESAS. Cada combinación (estudiante, empresa) puede tener un SUPERVISOR asignado. No toda práctica tiene supervisor."

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**Sin agregación (relación cuaternaria):**

Se crearía una relación cuaternaria entre ESTUDIANTE, EMPRESA, SUPERVISOR y PRÁCTICA. Problema: si una práctica no tiene supervisor, habría que dejar el supervisor como NULL, o no se podría registrar la práctica sin supervisor. Además, habría redundancia.

**Con agregación:**

```
Paso 1: Crear la relación REALIZA_PRACTICA (ESTUDIANTE, EMPRESA)
        Atributos: fecha_inicio, fecha_fin

Paso 2: Tratar REALIZA_PRACTICA como una entidad (agregación)

Paso 3: Crear la relación SUPERVISA entre [REALIZA_PRACTICA] y SUPERVISOR
```

**¿Por qué es mejor la versión con agregación?**

1. Se pueden registrar prácticas **sin supervisor** (la relación SUPERVISA es independiente).
2. No hay redundancia: la información de la práctica se almacena una vez.
3. El modelo refleja mejor la realidad: primero existe la práctica, y opcionalmente se le asigna un supervisor.

Sin agregación, combinar todo en una relación obligaría a tener prácticas sin supervisor como filas incompletas o a perder información.

</details>

---

## Ejercicio 5 · Caso integrador

**Enunciado:** Dado el siguiente diagrama EER, escribe las sentencias CREATE TABLE para implementar la jerarquía completa en SQL (MySQL).

> ANIMAL(#id_animal, *nombre, *fecha_nacimiento)
> Especialización: DOMESTICO, SALVAJE — Disjunta, Total
> DOMESTICO tiene: nombre_dueno, vacunado (BOOLEAN)
> SALVAJE tiene: habitat, peligrosidad (1-5)

Debe cumplir:
- La PK de cada subtipo es también FK al supertipo
- Las restricciones de dominio deben implementarse con CHECK

**Espacio para resolver:**

```sql
-- Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

```sql
-- Supertipo
CREATE TABLE Animal (
    id_animal INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(50) NOT NULL,
    fecha_nacimiento DATE
);

-- Subtipo DOMESTICO: PK = FK al supertipo
CREATE TABLE Domestico (
    id_animal INT PRIMARY KEY,
    nombre_dueno VARCHAR(100),
    vacunado BOOLEAN DEFAULT FALSE,
    CONSTRAINT fk_domestico_animal
        FOREIGN KEY (id_animal) REFERENCES Animal(id_animal)
        ON DELETE CASCADE
);

-- Subtipo SALVAJE: PK = FK al supertipo
CREATE TABLE Salvaje (
    id_animal INT PRIMARY KEY,
    habitat VARCHAR(100),
    peligrosidad INT CHECK (peligrosidad BETWEEN 1 AND 5),
    CONSTRAINT fk_salvaje_animal
        FOREIGN KEY (id_animal) REFERENCES Animal(id_animal)
        ON DELETE CASCADE
);
```

**Notas:**
- La restricción "total + disjunta" significa que todo animal debe ser doméstico o salvaje (pero no ambos). Esto **no se puede garantizar completamente** solo con DDL en MySQL — requeriría triggers o lógica de aplicación.
- Lo que sí garantizamos: la PK del subtipo = FK al supertipo, y ON DELETE CASCADE asegura que al borrar un animal se borre su subtipo.

</details>
