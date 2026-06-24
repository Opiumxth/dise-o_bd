# Práctica — Semana 03: Modelo Entidad-Relación (E-R)

---

## Ejercicio 1 · Concepto básico

**Enunciado:** Clasifica cada uno de los siguientes como **entidad**, **atributo** o **relación**:

a) Empleado
b) Nombre del empleado
c) Trabaja_en
d) Departamento
e) Fecha de contratación
f) Dirige
g) Teléfonos (un empleado puede tener varios)

Además, para los atributos indica su tipo: simple, compuesto, multivaluado, derivado o clave.

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

| Elemento | Clasificación | Tipo de atributo |
|----------|--------------|-----------------|
| a) Empleado | **Entidad** | — |
| b) Nombre del empleado | **Atributo** | Simple |
| c) Trabaja_en | **Relación** | — |
| d) Departamento | **Entidad** | — |
| e) Fecha de contratación | **Atributo** | Simple |
| f) Dirige | **Relación** | — |
| g) Teléfonos | **Atributo** | **Multivaluado** (un empleado puede tener varios) |

**Regla práctica:**
- Si tiene atributos propios o relaciones → **entidad**
- Si describe una propiedad de una entidad → **atributo**
- Si conecta dos o más entidades → **relación**

</details>

---

## Ejercicio 2 · Aplicación directa

**Enunciado:** Para cada par de entidades y relación, determina la **cardinalidad** (1:1, 1:N o M:N) y la **participación** (total o parcial) de cada lado:

a) ESTUDIANTE *se_matricula_en* CURSO — Un estudiante puede matricularse en varios cursos. Un curso tiene varios estudiantes. Todo estudiante debe estar en al menos un curso. Un curso puede no tener estudiantes.

b) EMPLEADO *dirige* DEPARTAMENTO — Un departamento es dirigido por exactamente un empleado. No todo empleado dirige un departamento.

c) PACIENTE *tiene* HISTORIAL_CLINICO — Un paciente tiene exactamente un historial. Un historial pertenece a exactamente un paciente. Todo paciente tiene historial.

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**a) ESTUDIANTE se_matricula_en CURSO**
- Cardinalidad: **M:N** (muchos estudiantes, muchos cursos)
- ESTUDIANTE: Participación **total** (debe estar en al menos un curso)
- CURSO: Participación **parcial** (puede no tener estudiantes)
- Notación (mín, máx): ESTUDIANTE (1,N) — CURSO (0,N)

**b) EMPLEADO dirige DEPARTAMENTO**
- Cardinalidad: **1:1**
- EMPLEADO: Participación **parcial** (no todo empleado dirige)
- DEPARTAMENTO: Participación **total** (todo departamento tiene director)
- Notación: EMPLEADO (0,1) — DEPARTAMENTO (1,1)

**c) PACIENTE tiene HISTORIAL_CLINICO**
- Cardinalidad: **1:1**
- PACIENTE: Participación **total** (todo paciente tiene historial)
- HISTORIAL: Participación **total** (todo historial pertenece a un paciente)
- Notación: PACIENTE (1,1) — HISTORIAL (1,1)

</details>

---

## Ejercicio 3 · Caso típico de examen

**Enunciado:** Identifica si DEPENDIENTE es una **entidad fuerte** o **débil** en el siguiente escenario. Justifica tu respuesta e indica cómo se forma su clave primaria.

> "Cada empleado puede tener dependientes (cónyuge, hijos). Un dependiente se identifica por su nombre dentro del contexto de su empleado. Es decir, puede haber un dependiente 'María' del empleado E1 y otro 'María' del empleado E2. Si se elimina un empleado, se eliminan sus dependientes."

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

DEPENDIENTE es una **entidad débil** porque:

1. **No tiene clave propia**: El nombre "María" no es único globalmente — puede repetirse entre empleados diferentes.
2. **Depende existencialmente** de EMPLEADO: Si se elimina el empleado, se eliminan sus dependientes.
3. **Tiene clave parcial (discriminante)**: El nombre del dependiente solo identifica dentro del contexto de un empleado.

**Clave primaria de DEPENDIENTE:**
```
PK = cod_empleado (PK del propietario) + nombre_dependiente (clave parcial)
```

**Representación:**
- DEPENDIENTE se dibuja con **doble rectángulo**
- La relación se dibuja con **doble rombo**
- `nombre_dependiente` se subraya con **línea punteada** (clave parcial)
- La participación de DEPENDIENTE es **total** (doble línea)

</details>

---

## Ejercicio 4 · Caso intermedio

**Enunciado:** Dado el siguiente escenario, dibuja el diagrama E-R completo (puedes usar texto o papel). Identifica: entidades, atributos (con sus tipos), claves, relaciones, cardinalidades, participaciones y entidades débiles.

> "Una empresa de transporte tiene vehículos y conductores. Cada vehículo tiene placa (único), marca y modelo. Cada conductor tiene DNI (único), nombre y licencia. Un conductor puede manejar varios vehículos y un vehículo puede ser manejado por varios conductores. Se registra la fecha de cada asignación. Cada vehículo tiene registros de mantenimiento identificados por un número secuencial dentro de cada vehículo (puede haber mantenimiento #1 del vehículo A y mantenimiento #1 del vehículo B). Cada mantenimiento tiene fecha y costo."

**Espacio para resolver:**

```
Tu respuesta aquí (describe o dibuja)
```

<details>
<summary><strong>Solución</strong></summary>

**Entidades fuertes:**
- VEHICULO(#placa, *marca, *modelo)
- CONDUCTOR(#dni, *nombre, *licencia)

**Entidad débil:**
- MANTENIMIENTO(numero_secuencial [clave parcial], *fecha, *costo) — depende de VEHICULO

**Relaciones:**
- CONDUCTOR ─── maneja (M:N) ─── VEHICULO
  - Atributo de relación: fecha_asignacion
  - Participación: parcial en ambos lados (un vehículo puede no tener conductor asignado actualmente; un conductor puede no tener vehículo asignado)
- VEHICULO ═══ tiene_mantenimiento (1:N) ═══ MANTENIMIENTO
  - Participación total de MANTENIMIENTO (entidad débil)

**Claves:**
- VEHICULO: PK = placa
- CONDUCTOR: PK = dni
- MANTENIMIENTO: PK = placa (de VEHICULO) + numero_secuencial
- Tabla intermedia ASIGNACION: PK = (dni, placa, fecha_asignacion)

</details>

---

## Ejercicio 5 · Caso integrador

**Enunciado:** Lee las siguientes restricciones escritas en notación (mín, máx) e interpreta cada una en lenguaje natural:

```
EMPLEADO ──(1,1)── pertenece ──(4,N)── DEPARTAMENTO
DOCTOR ──(0,N)── atiende ──(1,3)── PACIENTE
ALUMNO ──(3,6)── se_matricula ──(10,40)── CURSO
```

Para cada una responde:
a) ¿La participación de cada entidad es total o parcial?
b) ¿Cuál es la cardinalidad máxima?
c) Describe la restricción en una oración completa.

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**1. EMPLEADO (1,1) — pertenece — (4,N) DEPARTAMENTO**

| Entidad | mín | máx | Participación | Interpretación |
|---------|-----|-----|--------------|----------------|
| EMPLEADO | 1 | 1 | **Total** (mín>0) | Cada empleado pertenece a exactamente 1 departamento |
| DEPARTAMENTO | 4 | N | **Total** (mín>0) | Cada departamento tiene al menos 4 empleados (sin máximo) |

Oración: "Todo empleado pertenece a exactamente un departamento, y todo departamento tiene al menos 4 empleados."

**2. DOCTOR (0,N) — atiende — (1,3) PACIENTE**

| Entidad | mín | máx | Participación |
|---------|-----|-----|--------------|
| DOCTOR | 0 | N | **Parcial** (mín=0) — Puede haber doctores que no atienden a nadie |
| PACIENTE | 1 | 3 | **Total** (mín>0) — Todo paciente es atendido por 1 a 3 doctores |

Oración: "Un doctor puede atender a ninguno o muchos pacientes. Todo paciente es atendido por al menos 1 y máximo 3 doctores."

**3. ALUMNO (3,6) — se_matricula — (10,40) CURSO**

| Entidad | mín | máx | Participación |
|---------|-----|-----|--------------|
| ALUMNO | 3 | 6 | **Total** (mín>0) — Todo alumno se matricula en 3 a 6 cursos |
| CURSO | 10 | 40 | **Total** (mín>0) — Todo curso tiene entre 10 y 40 alumnos |

Oración: "Todo alumno se matricula en entre 3 y 6 cursos. Todo curso tiene entre 10 y 40 alumnos matriculados."

</details>
