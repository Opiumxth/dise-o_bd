# Práctica — Semana 02: Modelos de Datos y Arquitectura de BD

---

## Ejercicio 1 · Concepto básico

**Enunciado:** Para cada descripción, identifica si se refiere al nivel **externo**, **conceptual** o **interno** de la arquitectura ANSI/SPARC.

| Descripción | Nivel |
|-------------|-------|
| a) El gerente de ventas solo ve los clientes de su zona | |
| b) La tabla EMPLEADO tiene 6 columnas y 3 restricciones FK | |
| c) Los registros de empleados se almacenan en un archivo indexado por B-tree | |
| d) El programador de la app web accede a una vista con nombre y correo del alumno | |
| e) El DBA decide crear un índice hash sobre la columna DNI | |

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

| Descripción | Nivel | Justificación |
|-------------|-------|---------------|
| a) Solo ve clientes de su zona | **Externo** | Es una vista parcial para un usuario específico |
| b) 6 columnas y 3 FK | **Conceptual** | Describe la estructura completa de la tabla |
| c) Archivo indexado por B-tree | **Interno** | Describe cómo se almacena físicamente |
| d) Vista con nombre y correo | **Externo** | Es una vista parcial para un usuario/app |
| e) Índice hash sobre DNI | **Interno** | Decisión de almacenamiento físico |

</details>

---

## Ejercicio 2 · Aplicación directa

**Enunciado:** Para cada situación, determina si se trata de **independencia lógica** o **independencia física**:

a) El DBA agrega una nueva columna `teléfono` a la tabla EMPLEADO. Las aplicaciones que no usan esa columna siguen funcionando sin cambios.

b) El DBA migra la BD de un servidor con discos HDD a uno con SSD. Ninguna tabla ni consulta cambia.

c) Se crea una vista para el departamento de RRHH que muestra solo nombre y salario. Luego se agrega la columna `fecha_nacimiento` a EMPLEADO. La vista de RRHH sigue igual.

d) Se cambia el índice de un B-tree a un hash sobre la columna DNI. Las consultas SQL no cambian.

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

| Situación | Tipo de independencia | Justificación |
|-----------|----------------------|---------------|
| a) Agregar columna sin afectar apps | **Lógica** | Cambio en estructura lógica (conceptual) que no afecta a las vistas externas |
| b) Migrar de HDD a SSD | **Física** | Cambio de almacenamiento (interno) que no afecta a la estructura lógica |
| c) Agregar columna sin afectar vista | **Lógica** | Cambio en nivel conceptual que no afecta al nivel externo |
| d) Cambiar tipo de índice | **Física** | Cambio en nivel interno que no afecta al nivel conceptual |

</details>

---

## Ejercicio 3 · Caso típico de examen

**Enunciado:** Dibuja de memoria el diagrama de la arquitectura ANSI/SPARC y responde:

a) ¿Cuántas vistas puede tener el nivel externo? ¿Y el conceptual? ¿Y el interno?
b) ¿Qué transformación proporciona la independencia lógica?
c) ¿Qué transformación proporciona la independencia física?
d) ¿Cuáles son las 3 características inherentes de esta arquitectura?

**Espacio para resolver:**

```
Tu respuesta aquí (dibuja el diagrama en papel y responde las preguntas)
```

<details>
<summary><strong>Solución</strong></summary>

```
┌─────────────────────────────┐
│     NIVEL EXTERNO           │
│  Vista 1  Vista 2  Vista N  │
└──────────┬──────────────────┘
           │ ← Independencia LÓGICA
┌──────────▼──────────────────┐
│     NIVEL CONCEPTUAL        │
│  (Toda la BD - una sola)    │
└──────────┬──────────────────┘
           │ ← Independencia FÍSICA
┌──────────▼──────────────────┐
│     NIVEL INTERNO           │
│  (Almacenamiento - uno solo)│
└─────────────────────────────┘
```

a) Externo: **múltiples** vistas. Conceptual: **una sola**. Interno: **una sola**.

b) La transformación **Externo ↔ Conceptual** proporciona independencia lógica.

c) La transformación **Conceptual ↔ Interno** proporciona independencia física.

d) Las 3 características inherentes:
   1. Separación entre programas de aplicación y datos
   2. Manejo de múltiples vistas por los usuarios
   3. Uso de un catálogo para almacenar el esquema (diccionario de datos)

</details>

---

## Ejercicio 4 · Caso intermedio

**Enunciado:** Un colega te dice: "MySQL es una base de datos." ¿Es correcta esa afirmación? Explica la diferencia entre **DBMS** y **base de datos**. Luego clasifica los siguientes como DBMS o BD:

a) PostgreSQL
b) La tabla `Alumnos` del sistema de matrícula
c) Oracle
d) La base de datos `Universidad` que creamos en el Lab5
e) SQLite

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**La afirmación es incorrecta** (o al menos imprecisa). MySQL es un **DBMS** (Sistema de Gestión de Base de Datos), es decir, el software que permite crear, gestionar y consultar bases de datos. Una **base de datos** es el conjunto de datos almacenados.

| Elemento | Clasificación | Justificación |
|----------|--------------|---------------|
| a) PostgreSQL | **DBMS** | Es un software que gestiona bases de datos |
| b) Tabla `Alumnos` | **Parte de una BD** | Es un componente de una base de datos específica |
| c) Oracle | **DBMS** | Software comercial de gestión de BD |
| d) BD `Universidad` | **Base de datos** | Es el conjunto de datos creado con `CREATE DATABASE Universidad` |
| e) SQLite | **DBMS** | Motor de BD embebido (software) |

**Analogía:** MySQL es como Microsoft Word (el programa); la base de datos `Universidad` es como el documento que escribes con Word.

</details>

---

## Ejercicio 5 · Caso integrador

**Enunciado:** Una empresa tiene el siguiente esquema de base de datos:

```
DEPARTAMENTO (num_dep, nombre, presupuesto)
EMPLEADO (cod_emp, nombre, salario, num_dep FK→DEPARTAMENTO)
PROYECTO (cod_proy, nombre, ubicacion, num_dep FK→DEPARTAMENTO)
```

Para cada escenario, indica qué tipo de independencia de datos se demuestra y en qué nivel de la arquitectura ANSI/SPARC ocurre el cambio:

a) Se crea una vista `vista_salarios` que muestra solo `nombre` y `salario` de EMPLEADO. Un gerente usa esa vista. Se agrega la columna `fecha_nacimiento` a EMPLEADO. La vista del gerente no cambia.

b) Se migra la tabla EMPLEADO a un tablespace con compresión de datos. Todas las consultas SQL siguen funcionando igual.

c) Se crea un índice compuesto sobre `(num_dep, nombre)` en EMPLEADO. Las consultas que filtran por departamento son más rápidas pero el SQL no cambia.

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

| Escenario | Independencia | Nivel del cambio | Explicación |
|-----------|--------------|------------------|-------------|
| a) Agregar columna sin afectar vista | **Lógica** | Conceptual → Externo | Se modifica el esquema conceptual (nueva columna) pero el esquema externo (vista) no se afecta |
| b) Migrar tablespace con compresión | **Física** | Interno | Se cambia el almacenamiento físico sin afectar la estructura lógica |
| c) Crear índice compuesto | **Física** | Interno | Se agrega una estructura de acceso (índice) sin cambiar tablas ni consultas |

**Nota:** En todos los casos, la independencia funciona porque la arquitectura ANSI/SPARC **aísla** cada nivel de los demás. Los cambios en un nivel no se propagan a los niveles adyacentes gracias a las transformaciones intermedias.

</details>
