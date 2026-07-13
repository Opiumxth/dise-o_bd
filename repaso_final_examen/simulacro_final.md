# 📝 Simulacro Final Express — Sem 09-13

## Diseño de Bases de Datos · UNMSM 2026-I

**Duración sugerida:** 90 minutos · **Puntaje total:** 20 puntos
**Instrucciones:** resuelve todo sin consultar apuntes. Las respuestas NO están incluidas en este documento — corrige comparando con `sem09.md` a `sem13.md` y el `cheatsheet_final.md`.

---

# PARTE I — Teoría integrada (4 puntos)

## Pregunta 1 (1 pt)

Define y diferencia:
a) Dependencia funcional parcial y transitiva.
b) Seguridad e integridad.

## Pregunta 2 (1 pt)

¿En qué se diferencia un índice clustered de uno non-clustered? ¿Por qué solo puede existir un índice clustered por tabla?

## Pregunta 3 (1 pt)

Explica qué es la selectividad de un índice. Calcula la selectividad de una columna `estado_civil` (4 valores posibles) en una tabla de 20,000 filas, e indica si conviene indexarla.

## Pregunta 4 (1 pt)

Enumera los 5 niveles de seguridad de una base de datos e indica, para cada uno, un ejemplo concreto de amenaza.

---

# PARTE II — Modelado y Transformación (5 puntos)

## Pregunta 5 (5 pts)

Una cadena de gimnasios gestiona sus sedes de la siguiente forma:

> Cada **SEDE** tiene código único, nombre y dirección. Cada sede tiene varias **SALAS** (identificadas por un número que se repite entre sedes, ej. "Sala 1" existe en varias sedes) donde se dictan **CLASES**.
>
> Los **INSTRUCTORES** se identifican con un código único, nombre y una lista de especialidades (ej. "yoga", "spinning" — un instructor puede tener varias). Un instructor puede ser **FIJO** (con sueldo mensual) o **FREELANCE** (con tarifa por hora); nunca ambos, y todo instructor debe ser uno de los dos.
>
> Cada clase se identifica por código, tiene horario y cupo máximo, se dicta en una sala específica y es impartida por un instructor. Un instructor puede dictar varias clases, y una clase es dictada por exactamente un instructor.
>
> Los **SOCIOS** (código único, nombre, correo) se inscriben en clases, registrando la fecha de inscripción. Un socio puede inscribirse en varias clases, y una clase puede tener varios socios inscritos (hasta su cupo máximo).

Con este enunciado:

a) Identifica todas las entidades (fuertes y débiles), la generalización con sus restricciones, y todas las relaciones con su cardinalidad y participación.

b) Transforma el diagrama completo a esquema relacional (notación formal: nombre_tabla(PK, atributos, FK)).

c) Escribe las sentencias `CREATE TABLE` completas, incluyendo PK, FK, `CHECK`, `NOT NULL` y `ON DELETE`/`ON UPDATE` donde corresponda.

---

# PARTE III — Normalización (4 puntos)

## Pregunta 6 (4 pts)

La siguiente tabla registra las inscripciones a clases del gimnasio (previa a cualquier normalización):

```
INSCRIPCION_REPORTE(
    cod_socio, nombre_socio, correo_socio,
    cod_clase, nombre_clase, cod_instructor, nombre_instructor,
    cod_sede, nombre_sede,
    fecha_inscripcion
)
PK = (cod_socio, cod_clase)
```

Dependencias funcionales:
```
cod_socio → nombre_socio, correo_socio
cod_clase → nombre_clase, cod_instructor, nombre_instructor, cod_sede, nombre_sede
cod_instructor → nombre_instructor
cod_sede → nombre_sede
{cod_socio, cod_clase} → fecha_inscripcion
```

a) ¿En qué forma normal se encuentra actualmente? Justifica con las dependencias que la violan.

b) Normaliza paso a paso hasta 3FN, indicando qué dependencias se eliminan en cada paso.

c) Escribe el esquema final en notación formal (todas las tablas resultantes).

---

# PARTE IV — SQL: Índices, Optimización y Seguridad (5 puntos)

## Pregunta 7 (2 pts)

Sobre el esquema resultante de la Pregunta 5, la aplicación ejecuta con altísima frecuencia esta consulta:

```sql
SELECT c.nombre_clase, COUNT(i.cod_socio) AS inscritos
FROM Clase c
JOIN Inscripcion i ON c.cod_clase = i.cod_clase
WHERE c.cod_sede = 'S01' AND i.fecha_inscripcion BETWEEN '2026-07-01' AND '2026-07-31'
GROUP BY c.nombre_clase;
```

a) Propón el/los índice(s) que crearías, justificando tipo (simple/compuesto, B-tree) y las columnas elegidas según selectividad.

b) La siguiente variante de la consulta deja de usar cualquier índice sobre `nombre_socio`: `WHERE UPPER(nombre_socio) = 'ANA PEREZ'`. Explica por qué, y reescribe la consulta para que sí pueda aprovecharlo.

## Pregunta 8 (1.5 pts)

El equipo de desarrollo propone agregar una columna `nombre_sede_cache` en la tabla `Clase` para evitar el JOIN con `Sede` en los reportes más frecuentes.

a) ¿Cómo se llama esta técnica y en qué principio del curso se basa?
b) ¿Qué evidencia necesitarías antes de aprobar este cambio?
c) ¿Qué riesgo se acepta al aplicarlo y cómo lo mitigarías?

## Pregunta 9 (1.5 pts)

Diseña el esquema de permisos SQL (usuarios y `GRANT`/`REVOKE`) para dos roles del gimnasio:
- `recepcionista`: solo puede insertar y leer inscripciones, y leer clases (nunca modificar sueldos ni datos de instructores).
- `gerente_sede`: además puede leer un reporte agregado de inscripciones por sede, pero nunca debe ver el correo de los socios directamente.

Incluye al menos una **vista** que soporte la restricción del gerente.

---

# PARTE V — Modelado Físico y Almacenamiento (2 puntos)

## Pregunta 10 (2 pts)

La tabla `Inscripcion` del gimnasio recibe en promedio 15,000 filas nuevas al mes y se estima que estará activa 3 años antes de archivarse.

a) Estima el tamaño aproximado en MB que ocupará la tabla al final de los 3 años, asumiendo: `cod_socio INT (4 bytes)`, `cod_clase INT (4 bytes)`, `fecha_inscripcion DATE (3 bytes)`, overhead del motor ≈ 20 bytes por fila.

b) ¿Qué tipo de organización de archivo (heap, secuencial, hash, B-tree) recomendarías para esta tabla y por qué?

---

# Tabla de puntuación

| Pregunta | Tema(s) evaluado(s) | Semana(s) | Puntos |
|----------|----------------------|-----------|--------|
| 1 | Dependencias funcionales · Seguridad vs. integridad | 11, 13 | 1.0 |
| 2 | Índices clustered/non-clustered | 10 | 1.0 |
| 3 | Selectividad de índices | 12 | 1.0 |
| 4 | Niveles de seguridad | 13 | 1.0 |
| 5 | E-R completo · Transformación (débil, generalización, 1:N, M:N) · SQL DDL | 03-04 (contexto), 09 | 5.0 |
| 6 | Normalización hasta 3FN | 11 | 4.0 |
| 7 | Índices, selectividad, `EXPLAIN`, reescritura de consultas | 10, 12 | 2.0 |
| 8 | Desnormalización con criterio | 10, 12 | 1.5 |
| 9 | DCL (`GRANT`/`REVOKE`), vistas como seguridad | 13 | 1.5 |
| 10 | Estimación de espacio, organización de archivos | 10 | 2.0 |
| **Total** | | | **20.0** |

---

# Después del simulacro

1. Corrige cada pregunta usando el archivo semanal correspondiente (columna "Semana(s)" de la tabla anterior) — no busques la respuesta antes de intentarlo a fondo.
2. Si fallaste en la Parte II o III, repasa `sem09.md` y `sem11.md` — son las de mayor peso y las más recurrentes en el examen real.
3. Si fallaste en la Parte IV, repasa `cheatsheet_final.md` secciones 5 y 6 (Optimización y Seguridad) — es el contenido más nuevo y menos "automatizado" en tu memoria.
4. Revisa `errores_frecuentes.md` para confirmar que no repetiste ninguno de los errores catalogados.
