# ⚠️ Errores Frecuentes — Diseño de Bases de Datos

## Catálogo consolidado de errores comunes, organizados por tema

---

## 1. Conceptos fundamentales (Sem 01-02)

| # | Error | Por qué es incorrecto | Cómo evitarlo |
|---|-------|----------------------|---------------|
| 1.1 | Confundir dato con información | "38" no es información; es un dato sin contexto | Pregúntate: ¿tiene significado por sí solo? Si no → es dato |
| 1.2 | Pensar que redundancia = backups | La redundancia es duplicación **innecesaria** dentro del diseño | Backups son copias de seguridad planificadas, no redundancia |
| 1.3 | Confundir DBMS con BD | MySQL es un DBMS (software); "Universidad" es una BD (datos) | DBMS = programa; BD = datos que gestiona el programa |
| 1.4 | Confundir esquema con instancia | El esquema es el diseño; la instancia son los datos en un momento dado | El esquema rara vez cambia; la instancia cambia constantemente |
| 1.5 | Confundir independencia lógica con física | Son dos tipos diferentes de inmunidad al cambio | Lógica: cambiar estructura sin afectar apps; Física: cambiar almacenamiento sin afectar estructura |
| 1.6 | Pensar que el nivel conceptual es el del usuario | El nivel del usuario es el **externo** (vistas) | Conceptual = toda la BD; Externo = vistas parciales |

---

## 2. Modelo E-R (Sem 03-04)

| # | Error | Por qué es incorrecto | Cómo evitarlo |
|---|-------|----------------------|---------------|
| 2.1 | Confundir entidad con relación | "Compra" es una relación, no una entidad | Entidades = "cosas"; Relaciones = "asociaciones" entre cosas |
| 2.2 | Creer que la entidad débil no tiene clave | Sí tiene — es la **clave parcial** (discriminante) | Su PK = PK del propietario + clave parcial |
| 2.3 | Confundir participación total con cardinalidad 1 | Total = "TODA entidad debe participar"; Cardinalidad = "cuántas participan" | Son conceptos independientes. Total puede ser 1:N o M:N |
| 2.4 | Poner atributos de relación en las entidades | La fecha de compra no es del cliente ni del producto | Si el dato pertenece a la **asociación** → es atributo de la relación |
| 2.5 | Olvidar que la entidad débil siempre tiene participación total | Si no tiene participación total, no es débil | Doble línea + doble rombo + doble rectángulo — siempre juntos |
| 2.6 | Confundir atributo multivaluado con compuesto | Multivaluado = múltiples valores; Compuesto = se subdivide | Teléfonos (multivaluado) ≠ Dirección→(calle, ciudad, CP) (compuesto) |
| 2.7 | Confundir especialización con generalización | Son procesos **inversos** | Especialización = top-down (diferencias); Generalización = bottom-up (similitudes) |
| 2.8 | Creer que "disjunto" = "parcial" | Son restricciones **diferentes e independientes** | Disjunto/Solapado = ¿puede estar en varios?; Total/Parcial = ¿debe estar en alguno? |
| 2.9 | No analizar las restricciones por separado | Las 4 combinaciones (d/o × total/parcial) son todas posibles | Evalúa disjunción y completitud como dos ejes independientes |

---

## 3. Modelo Relacional (Sem 05)

| # | Error | Por qué es incorrecto | Cómo evitarlo |
|---|-------|----------------------|---------------|
| 3.1 | Confundir superclave con clave candidata | {código, nombre} puede ser superclave pero no candidata | La candidata es la superclave **mínima** — no se puede quitar nada |
| 3.2 | Pensar que la FK nunca puede ser NULL | Sí puede, si la participación es parcial | Solo la **PK** nunca puede ser NULL (integridad de entidad) |
| 3.3 | Confundir integridad de entidad con referencial | Entidad = PK ≠ NULL; Referencial = FK → PK existente | Son dos restricciones diferentes sobre dos tipos de clave |
| 3.4 | Confundir grado con cardinalidad | Grado = columnas (fijo); Cardinalidad = filas (variable) | El grado es parte del esquema; la cardinalidad de la instancia |
| 3.5 | No identificar todas las claves candidatas | Si hay varias, debes listarlas todas | Usa UNIQUE para las candidatas que no elegiste como PK |

---

## 4. SQL DDL (Sem 06)

| # | Error | Por qué es incorrecto | Cómo evitarlo |
|---|-------|----------------------|---------------|
| 4.1 | Crear FK antes que la tabla referenciada | La tabla padre debe existir primero | Crea tablas en orden de dependencia: padres antes que hijos |
| 4.2 | No nombrar las restricciones | Sin nombre, es difícil identificar errores | Siempre usa `CONSTRAINT nombre_descriptivo` |
| 4.3 | Usar FLOAT para dinero | FLOAT tiene errores de precisión decimal | Usa `DECIMAL(p,s)` para valores monetarios |
| 4.4 | Olvidar NOT NULL en FK de participación total | Si la participación es total, la FK no puede ser NULL | Agrega NOT NULL cuando "toda entidad DEBE participar" |
| 4.5 | No especificar ON DELETE/ON UPDATE | Por defecto es RESTRICT, que puede causar problemas inesperados | Define explícitamente el comportamiento |
| 4.6 | PK compuesta con sintaxis de columna | `col1 INT PK, col2 INT PK` → error | Usa `PRIMARY KEY (col1, col2)` como restricción de tabla |
| 4.7 | Orden incorrecto al hacer DROP | No puedes DROP una tabla padre si tiene hijos | DROP en orden inverso: hijos antes que padres |

---

## 5. SQL DML (Sem 07)

| # | Error | Por qué es incorrecto | Cómo evitarlo |
|---|-------|----------------------|---------------|
| 5.1 | WHERE con funciones de grupo | WHERE filtra ANTES de agrupar | Usa **HAVING** para filtrar con COUNT, SUM, AVG, etc. |
| 5.2 | Columnas faltantes en GROUP BY | Toda columna en SELECT (no agregada) debe estar en GROUP BY | Revisa que cada columna no-función esté cubierta |
| 5.3 | Confundir INNER JOIN con LEFT JOIN | INNER = solo coincidencias; LEFT = todo de la izquierda | Si necesitas "todos los de una tabla" usa LEFT/RIGHT |
| 5.4 | Orden incorrecto de cláusulas | SQL tiene un orden fijo | SELECT→FROM→WHERE→GROUP BY→HAVING→ORDER BY |
| 5.5 | `COUNT(*)` vs `COUNT(col)` | `COUNT(*)` cuenta todo; `COUNT(col)` ignora NULLs | Elige conscientemente según tu necesidad |
| 5.6 | UPDATE/DELETE sin WHERE | Modifica o elimina TODAS las filas | Siempre incluye WHERE (a menos que sea intencional) |
| 5.7 | No usar alias en JOINs múltiples | Columnas ambiguas causan error | `FROM Tabla t` → `t.columna` |

---

## 6. Álgebra Relacional (Sem 08)

| # | Error | Por qué es incorrecto | Cómo evitarlo |
|---|-------|----------------------|---------------|
| 6.1 | Confundir selección (σ) con proyección (π) | σ filtra **filas**; π selecciona **columnas** | σ = WHERE; π = SELECT DISTINCT |
| 6.2 | Olvidar compatibilidad en unión | R ∪ S requiere mismo grado y dominios | Verifica esquemas antes de unir |
| 6.3 | Creer que la diferencia es conmutativa | R − S ≠ S − R | La diferencia conserva lo de la primera que no está en la segunda |
| 6.4 | Confundir × con ⋈ | × combina TODO con TODO; ⋈ solo coincidencias | × = producto cartesiano (n×m filas); ⋈ = join (solo matches) |

---

## 7. Transformación E-R → Relacional (Sem 09)

| # | Error | Por qué es incorrecto | Cómo evitarlo |
|---|-------|----------------------|---------------|
| 7.1 | FK en el lado "uno" de 1:N | La FK va en el lado **N** (muchos) | Piensa: ¿dónde caben múltiples referencias? En el lado muchos |
| 7.2 | No crear tabla intermedia para M:N | No hay forma de expresar M:N con una sola FK | Siempre tabla intermedia con PK compuesta |
| 7.3 | Olvidar que PK del subtipo es FK | En generalización, PK subtipo = FK al supertipo | `PK REFERENCES Supertipo(pk)` |
| 7.4 | No poner UNIQUE en FK de 1:1 | Sin UNIQUE, la relación podría convertirse en 1:N | FK + UNIQUE = máximo 1 referencia |
| 7.5 | Olvidar ON DELETE CASCADE en entidades débiles | Si muere el propietario, muere la débil | Siempre CASCADE en la FK de entidad débil |

---

## 8. Diseño Físico (Sem 10)

| # | Error | Por qué es incorrecto | Cómo evitarlo |
|---|-------|----------------------|---------------|
| 8.1 | Crear índices en todas las columnas | Los índices tienen costo de mantenimiento (INSERT/UPDATE/DELETE más lentos) | Solo indexar columnas frecuentes en WHERE/JOIN con alta selectividad |
| 8.2 | Usar índice hash para BETWEEN | Hash solo sirve para búsqueda **exacta** | Usa B-tree para rangos (BETWEEN, <, >) |
| 8.3 | Desnormalizar sin justificación | Introduces redundancia y riesgo de inconsistencia | Solo con evidencia de problemas de rendimiento |
| 8.4 | Índice en tabla con pocas filas | Full Table Scan es más rápido que usar un índice | Si la tabla tiene < 1000 filas, probablemente no necesita índice |

---

## 9. Normalización (Sem 11)

| # | Error | Por qué es incorrecto | Cómo evitarlo |
|---|-------|----------------------|---------------|
| 9.1 | Creer que 2FN aplica a PK simple | 2FN solo es relevante con PK **compuesta** | Con PK simple, automáticamente estás en 2FN |
| 9.2 | Confundir dep. parcial con transitiva | Parcial: depende de **parte** de la PK; Transitiva: depende a través de otro **no-clave** | Parcial viola 2FN; Transitiva viola 3FN |
| 9.3 | Normalizar sin identificar las DF primero | Sin DF claras, no puedes normalizar correctamente | Siempre lista TODAS las DF antes de empezar |
| 9.4 | No verificar que la descomposición preserve info | La descomposición podría perder datos si se hace mal | Verifica que puedes reconstruir con JOINs |
| 9.5 | Pensar que más normalización siempre es mejor | FNBC puede causar pérdida de DF; 3FN suele ser suficiente | 3FN es el objetivo práctico mínimo |

---

## 10. Errores generales del proceso de diseño

| # | Error | Cómo evitarlo |
|---|-------|---------------|
| 10.1 | Saltar directamente a SQL sin E-R | Siempre empezar con el modelo conceptual |
| 10.2 | No verificar normalización después de transformar | Las reglas de transformación no garantizan 3FN |
| 10.3 | Confundir diseño lógico con diseño físico | Lógico = tablas y claves; Físico = índices y almacenamiento |
| 10.4 | No conectar las fases del diseño | Cada fase depende de la anterior; los errores se propagan |
| 10.5 | No documentar las decisiones de diseño | Justifica cada ON DELETE, cada índice, cada desnormalización |
