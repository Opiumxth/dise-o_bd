# Práctica — Semana 01: Introducción a Bases de Datos

---

## Ejercicio 1 · Concepto básico

**Enunciado:** Clasifica cada uno de los siguientes elementos como **dato** o **información**. Justifica tu respuesta.

a) `42`
b) "El alumno Juan Pérez obtuvo 42 puntos en el examen parcial de BD"
c) `2026-06-21`
d) "Hoy 21 de junio de 2026 la temperatura máxima en Lima fue de 22 °C"
e) `"rojo"`

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

| Elemento | Clasificación | Justificación |
|----------|--------------|---------------|
| a) `42` | **Dato** | Valor aislado sin contexto. ¿42 qué? ¿Puntos? ¿Edad? ¿Temperatura? |
| b) "El alumno Juan Pérez obtuvo 42 puntos…" | **Información** | Dato procesado con significado: se sabe quién, cuánto, en qué |
| c) `2026-06-21` | **Dato** | Es una fecha sin contexto. ¿Fecha de qué? |
| d) "Hoy 21 de junio…22 °C" | **Información** | Datos organizados con significado útil |
| e) `"rojo"` | **Dato** | Un valor aislado. ¿Rojo de qué? ¿Un auto, una alerta, un color favorito? |

**Clave:** El dato se convierte en información cuando tiene **contexto, destinatario y significado**.

</details>

---

## Ejercicio 2 · Aplicación directa

**Enunciado:** Un sistema de archivos de una empresa almacena los datos de clientes en tres archivos diferentes: uno para ventas, otro para facturación y otro para soporte. Identifica qué problemas puede causar esta situación y explica cómo una base de datos los resolvería.

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**Problemas del sistema de archivos:**

1. **Redundancia**: El nombre, dirección y teléfono del cliente se almacenan 3 veces (en ventas, facturación y soporte).
2. **Inconsistencia**: Si el cliente cambia de dirección y solo se actualiza en ventas, facturación y soporte tienen una dirección incorrecta.
3. **Integridad**: No hay reglas automáticas que impidan datos inválidos (ej. un RUC con letras).
4. **Aislamiento**: Cada archivo puede tener formato diferente, dificultando cruzar información.
5. **Concurrencia**: Si dos departamentos modifican el mismo archivo simultáneamente, pueden perderse cambios.

**Cómo lo resuelve una BD:**

- Una sola tabla CLIENTE con los datos centralizados (sin redundancia).
- Restricciones de integridad (PK, FK, CHECK) garantizan datos válidos.
- El DBMS gestiona el acceso concurrente sin conflictos.
- Todas las áreas consultan la misma fuente de verdad.

</details>

---

## Ejercicio 3 · Caso típico de examen

**Enunciado:** Explica la cadena causal **redundancia → inconsistencia → pérdida de integridad** usando un ejemplo diferente a los vistos en clase. El ejemplo debe involucrar al menos dos "tablas" (aunque estemos hablando de un sistema de archivos).

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**Ejemplo: Sistema de una universidad con archivos separados**

*Archivo de matrícula:*

| cod_alumno | nombre | carrera | curso |
|-----------|--------|---------|-------|
| A001 | María | Sistemas | BD |

*Archivo de biblioteca:*

| cod_alumno | nombre | carrera | libro_prestado |
|-----------|--------|---------|----------------|
| A001 | María | Ingeniería | "Fundamentos de BD" |

1. **Redundancia**: El nombre y la carrera de María se almacenan en ambos archivos.
2. **Inconsistencia**: En matrícula dice "Sistemas" pero en biblioteca dice "Ingeniería". ¿Cuál es la correcta? Quizás María cambió de carrera y solo se actualizó un archivo.
3. **Pérdida de integridad**: Ahora no sabemos con certeza en qué carrera está María. Cualquier reporte que use esta información puede dar resultados erróneos.

**Prevención**: Con una BD, la carrera se almacenaría **una sola vez** en la tabla ALUMNO, y ambos sistemas la consultarían desde ahí.

</details>

---

## Ejercicio 4 · Caso intermedio

**Enunciado:** Completa la siguiente tabla comparativa entre Sistema de Archivos y Base de Datos. Agrega al menos una ventaja y una desventaja de cada uno que no esté listada.

| Aspecto | Sistema de Archivos | Base de Datos |
|---------|-------------------|---------------|
| Redundancia | Alta | Controlada |
| Consistencia | ? | ? |
| Seguridad | ? | ? |
| Concurrencia | ? | ? |
| Costo de implementación | ? | ? |
| **Tu aspecto adicional** | ? | ? |

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

| Aspecto | Sistema de Archivos | Base de Datos |
|---------|-------------------|---------------|
| Redundancia | Alta (datos duplicados) | Controlada/Mínima |
| Consistencia | Difícil de mantener | Garantizada por el DBMS |
| Seguridad | Básica (nivel SO) | Granular (por usuario/rol/tabla) |
| Concurrencia | Problemática | Gestionada por el DBMS |
| Costo de implementación | Bajo (archivos simples) | Más alto (requiere DBMS, DBA) |
| **Recuperación ante fallos** | Manual/Compleja | Automática (backup/recovery) |
| **Independencia de datos** | No existe | Lógica y física |
| **Complejidad de consultas** | Requiere programación propia | SQL estandarizado |

**Ventaja de SA**: Simplicidad para aplicaciones muy pequeñas y aisladas.
**Desventaja de BD**: Requiere personal especializado (DBA) y tiene mayor costo inicial.

</details>

---

## Ejercicio 5 · Caso integrador

**Enunciado:** Una startup quiere construir una aplicación web para gestionar reservas de restaurantes. El CEO te dice: "Solo ponemos todo en una hoja de Excel compartida en Google Drive, ¿para qué necesitamos una base de datos?"

Redacta un argumento técnico de 5 puntos explicando por qué una BD sería mejor que la hoja de Excel, usando los conceptos de esta semana: redundancia, consistencia, integridad, concurrencia y seguridad.

**Espacio para resolver:**

```
Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

**Argumento para usar BD en lugar de Excel:**

1. **Redundancia**: En Excel, si un mismo restaurante aparece en varias reservas, sus datos (nombre, dirección, teléfono) se repiten fila tras fila. En una BD, la tabla RESTAURANTE almacena esos datos una sola vez y las reservas la referencian mediante una FK.

2. **Consistencia**: Si el restaurante cambia de dirección, en Excel hay que buscar y actualizar decenas de filas manualmente (y probablemente alguna quede desactualizada). En una BD, se actualiza **una sola fila** en la tabla RESTAURANTE.

3. **Integridad**: Excel permite escribir cualquier cosa en cualquier celda — una fecha inválida, un número negativo de comensales, una referencia a un restaurante inexistente. Una BD aplica restricciones automáticas (CHECK, FK, NOT NULL) que impiden datos inválidos.

4. **Concurrencia**: Si dos empleados editan la misma hoja de Excel simultáneamente, pueden sobrescribirse mutuamente. Una BD gestiona transacciones concurrentes sin pérdida de datos.

5. **Seguridad**: En Excel compartido, todos ven todo. Una BD permite definir permisos granulares: un mesero solo ve las reservas de su turno, el gerente ve todo, y los datos financieros solo los ve contabilidad.

</details>
