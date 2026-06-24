# Práctica — Semana 00: Presentación del Curso

---

## Ejercicio 1 · Concepto básico

**Enunciado:** Ordena las siguientes fases del ciclo de vida de una base de datos en la secuencia correcta. Justifica el orden.

- Implementación SQL
- Diseño conceptual
- Diseño físico
- Normalización
- Análisis de requisitos
- Diseño lógico

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

El orden correcto es:

1. **Análisis de requisitos** — Primero se entiende qué información necesita la organización.
2. **Diseño conceptual** — Se crea el modelo E-R a partir de los requisitos.
3. **Diseño lógico** — Se transforma el E-R a modelo relacional (tablas y claves).
4. **Normalización** — Se verifica que el diseño lógico no tenga redundancia.
5. **Implementación SQL** — Se escribe el código DDL/DML.
6. **Diseño físico** — Se optimiza el almacenamiento (índices, organización de archivos).

**¿Por qué este orden?** Cada fase produce un artefacto que es entrada de la siguiente. No puedes normalizar sin tener tablas, y no puedes crear tablas sin un modelo conceptual.

</details>

---

## Ejercicio 2 · Aplicación directa

**Enunciado:** Para cada herramienta/tecnología, indica en qué fase del ciclo de vida se utiliza:

| Herramienta | Fase |
|-------------|------|
| MySQL Workbench | |
| Lucidchart / Draw.io | |
| CREATE TABLE | |
| CREATE INDEX | |
| Diagrama E-R | |

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

| Herramienta | Fase |
|-------------|------|
| MySQL Workbench | Implementación SQL (DDL/DML) |
| Lucidchart / Draw.io | Diseño conceptual (diagramas E-R) |
| CREATE TABLE | Implementación SQL (DDL) |
| CREATE INDEX | Diseño físico (optimización) |
| Diagrama E-R | Diseño conceptual |

</details>

---

## Ejercicio 3 · Caso típico de examen

**Enunciado:** Explica con tus propias palabras por qué el diseño de una base de datos no empieza escribiendo sentencias SQL. ¿Qué problemas podrían surgir si un desarrollador se salta el diseño conceptual y lógico?

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

Saltar directamente a SQL sin un diseño conceptual y lógico previo produce:

1. **Redundancia**: sin un modelo E-R, es fácil duplicar datos en múltiples tablas sin darse cuenta.
2. **Anomalías**: las tablas mal diseñadas generan problemas al insertar, actualizar o eliminar datos.
3. **Falta de visión global**: sin un diagrama E-R, es difícil ver cómo se relacionan las entidades y se pierden relaciones importantes.
4. **Dificultad de mantenimiento**: cambiar un diseño ya implementado es mucho más costoso que corregir un diagrama.
5. **Inconsistencia**: sin restricciones planificadas (PK, FK, CHECK), los datos pueden volverse contradictorios.

El diseño conceptual (E-R) permite discutir el modelo con los usuarios del sistema sin necesidad de conocer SQL, y garantiza que la estructura sea correcta **antes** de escribir código.

</details>
