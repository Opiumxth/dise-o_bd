# ⚠️ Errores Frecuentes — Recta Final (Sem 09-13)

## Cómo detectarlos y evitarlos en el examen

---

## 1. Transformación E-R → Relacional (Sem 09)

| # | Error | Por qué es incorrecto | Cómo evitarlo |
|---|-------|------------------------|----------------|
| 9.1 | Poner la FK en el lado "uno" de una relación 1:N | La FK va en el lado **N** (muchos) | Pregúntate: ¿dónde caben múltiples referencias? Ahí va la FK |
| 9.2 | No crear tabla intermedia para una relación M:N | Con una sola FK no puedes representar M:N | Siempre tabla intermedia con PK compuesta (2 FK como mínimo) |
| 9.3 | Olvidar que la PK del subtipo es también FK al supertipo | Rompe la relación de generalización | `PK REFERENCES Supertipo(pk)` |
| 9.4 | No poner `UNIQUE` en la FK de una relación 1:1 | Sin `UNIQUE`, la relación podría convertirse en 1:N sin que la BD lo impida | FK + `UNIQUE` = máximo 1 referencia |
| 9.5 | Olvidar `ON DELETE CASCADE` en la FK de una entidad débil | Si se borra el propietario, la entidad débil queda huérfana | Siempre `CASCADE` en entidades débiles |
| 9.6 | Confundir entidad débil con "tabla que tiene FK" | Toda tabla con FK no es necesariamente débil | Débil = su **existencia** depende de otra y su PK **incluye** la del propietario |

---

## 2. Diseño Físico (Sem 10)

| # | Error | Por qué es incorrecto | Cómo evitarlo |
|---|-------|------------------------|----------------|
| 10.1 | Crear índices en todas las columnas | Cada índice tiene costo de mantenimiento en cada `INSERT`/`UPDATE`/`DELETE` | Solo indexar columnas frecuentes en `WHERE`/`JOIN` con alta selectividad |
| 10.2 | Usar índice hash para consultas con `BETWEEN`/rangos | Hash solo sirve para búsqueda exacta | Usa B-tree para rangos |
| 10.3 | Crear un índice en una tabla con pocas filas (<1000) | El Full Table Scan es más rápido que usar el índice | No indexar tablas pequeñas |
| 10.4 | Confundir diseño físico con diseño lógico | Físico = almacenamiento/índices; Lógico = tablas/claves | Pregúntate: ¿esto cambia CÓMO se guarda o QUÉ se guarda? |
| 10.5 | Desnormalizar "porque parece más rápido", sin medir | Introduce redundancia y riesgo de inconsistencia sin beneficio comprobado | Solo desnormaliza con evidencia real de un cuello de botella |

---

## 3. Normalización (Sem 11)

| # | Error | Por qué es incorrecto | Cómo evitarlo |
|---|-------|------------------------|----------------|
| 11.1 | Creer que 2FN aplica a tablas con PK simple | 2FN solo es relevante con PK **compuesta** | Con PK simple, la tabla ya está en 2FN automáticamente |
| 11.2 | Confundir dependencia parcial con transitiva | Parcial = depende de **parte** de la PK; Transitiva = depende **a través** de otro atributo no-clave | Parcial viola 2FN; Transitiva viola 3FN |
| 11.3 | Normalizar sin identificar primero todas las DF | Sin DF claras no se puede normalizar correctamente ni justificar cada paso | Lista TODAS las DF antes de empezar a descomponer |
| 11.4 | No verificar que la descomposición preserve la información | Una descomposición mal hecha puede impedir reconstruir la tabla original con JOIN | Verifica siempre que puedas reconstruir con JOIN sobre las claves |
| 11.5 | Pensar que "más normalización siempre es mejor" | La FNBC rara vez es necesaria; 3FN suele ser el objetivo práctico | Normaliza hasta 3FN salvo que el caso pida explícitamente FNBC |
| 11.6 | Almacenar atributos derivados (ej. `promedio`, `edad`) como columna | Se desincroniza si no se recalcula al actualizar los datos base | Calcula en tiempo de consulta (`SELECT` con expresión) salvo justificación de rendimiento |

---

## 4. Optimización (Sem 12)

| # | Error | Por qué es incorrecto | Cómo evitarlo |
|---|-------|------------------------|----------------|
| 12.1 | Indexar una columna de baja selectividad (ej. sexo, booleanos) | El índice apenas reduce el conjunto de filas a revisar | Calcula selectividad antes de indexar; prioriza columnas con muchos valores distintos |
| 12.2 | Esperar que un índice se use con `WHERE UPPER(col) = ...` o `WHERE col LIKE '%texto'` | Funciones sobre la columna o comodines al inicio impiden el uso del índice | Evita funciones sobre columnas indexadas en el filtro; reescribe la consulta o usa índices funcionales si el motor lo soporta |
| 12.3 | Desnormalizar sin documentar el riesgo aceptado | Nadie recuerda por qué existe la redundancia ni cómo mantenerla sincronizada | Documenta cada desnormalización: qué se ganó, qué riesgo se aceptó, cómo se sincroniza |
| 12.4 | Confundir particionado con sharding | Particionado divide dentro de un servidor; sharding reparte entre servidores distintos | Particionado = 1 servidor, varias piezas; Sharding = varios servidores |
| 12.5 | Optimizar "a ojo" sin medir antes/después | No hay forma de saber si el cambio realmente ayudó | Usa `EXPLAIN` y métricas reales antes y después de cada cambio |

---

## 5. Seguridad (Sem 13)

| # | Error | Por qué es incorrecto | Cómo evitarlo |
|---|-------|------------------------|----------------|
| 13.1 | Confundir seguridad con integridad | Seguridad = accesos no autorizados/mal intencionados; Integridad = pérdida accidental de consistencia | Pregúntate: ¿el problema es "quién puede hacerlo" (seguridad) o "esto es correcto" (integridad)? |
| 13.2 | Dar `GRANT ALL PRIVILEGES` a todos los usuarios "por simplicidad" | Viola el principio de mínimo privilegio; cualquier cuenta comprometida compromete toda la BD | Otorga solo los permisos estrictamente necesarios para el rol |
| 13.3 | Pensar que una vista es solo un atajo de consulta | Las vistas también son un mecanismo de **seguridad**: ocultan columnas/filas sensibles sin duplicar tablas | Diseña vistas pensando en qué debe/no debe ver cada tipo de usuario |
| 13.4 | Confundir autenticación con autorización | Autenticación = confirmar identidad; Autorización = definir qué puede hacer una vez autenticado | Son dos pasos secuenciales y distintos: primero identidad, luego permisos |
| 13.5 | Creer que cifrar los datos resuelve todos los problemas de seguridad | La encriptación protege el dato en tránsito/reposo, pero no sustituye autenticación ni autorización | La seguridad es de niveles (físico, humano, SO, red, DBMS) — cifrar es solo una medida dentro del nivel DBMS |

---

## 6. Errores de integración (afectan a todo el flujo 09-13)

| # | Error | Cómo evitarlo |
|---|-------|-----------------|
| I.1 | No conectar las fases del diseño (transformar → normalizar → almacenar → optimizar → asegurar) | Cada fase depende de la anterior; un error en la transformación se disfraza de "problema de normalización" más adelante |
| I.2 | Diseñar índices o seguridad antes de tener el esquema normalizado | El orden lógico importa: primero corrección (09, 11), luego rendimiento (10, 12), luego protección (13) |
| I.3 | No justificar las decisiones de diseño en el examen | El profesor evalúa el razonamiento, no solo el resultado final — siempre explica el "por qué" |
| I.4 | Tratar cada semana como un compartimento aislado | El examen mezcla temas: una pregunta de transformación puede pedir también que justifiques un índice o un permiso sobre la tabla resultante |
