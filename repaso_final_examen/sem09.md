# Semana 09 — Transformación E-R a Modelo Relacional

## Repaso Express · Diseño de Bases de Datos

---

## 1. ¿Dónde estamos?

**Problema que resuelve:** hasta ahora tu diagrama E-R (semanas 03-04) solo existe en papel/diagrama. Un DBMS no entiende entidades ni rombos: entiende **tablas**. Esta semana aprendes el puente sistemático entre ambos mundos.

**Por qué aparece ahora:** ya dominas el modelo E-R (entidades, atributos, relaciones, generalización) y el modelo relacional (tablas, PK, FK, restricciones) por separado. La transformación es el **algoritmo** que conecta ambos.

**Conexión con lo anterior:** cada componente E-R tiene una regla de transformación específica. Si no identificaste bien si una entidad era débil, o si una relación era 1:N o M:N, ese error se hereda aquí — la transformación no "arregla" un mal diseño conceptual, solo lo traduce.

**Cómo prepara lo siguiente:** el esquema que produces aquí es la materia prima de la **Normalización** (sem 11, ¿está bien depurado?) y del **Modelado Físico** (sem 10, ¿cómo lo almaceno?). Un error de transformación (ej. FK en el lado equivocado) puede disfrazarse de "problema de normalización" más adelante — por eso siempre revisa primero si el error viene de aquí.

---

## 2. Conceptos fundamentales

La transformación es un **algoritmo de 7 reglas**, una por cada componente del E-R:

| # | Componente E-R | Regla | Detalle clave |
|---|-----------------|-------|----------------|
| 1 | Entidad fuerte | → Tabla con PK | Atributos → columnas |
| 2 | Entidad débil | → Tabla con PK **compuesta** | PK = PK del propietario + discriminante; FK con `ON DELETE CASCADE` |
| 3 | Relación 1:1 | → FK en cualquiera de las dos tablas | Preferir el lado con participación total (así la FK es `NOT NULL`); añadir `UNIQUE` |
| 4 | Relación 1:N | → FK en el lado **N** ("muchos") | La regla más evaluada. Nunca al revés |
| 5 | Relación M:N | → **Tabla intermedia** con PK compuesta | Contiene las dos FK + atributos propios de la relación |
| 6 | Atributo multivaluado | → Tabla separada con FK | Evita romper la 1FN con listas de valores |
| 7 | Generalización | → Supertipo + subtipos | PK del subtipo = FK al supertipo |

**La pregunta que resume todo:** *"¿del lado de quién caben varias referencias?"* — la FK siempre va donde puede repetirse (lado N), nunca donde debe ser único.

---

## 3. Diagrama conceptual

```mermaid
flowchart LR
    A["Diagrama E-R<br/>(conceptual)"] -->|"7 reglas"| B["Esquema Relacional<br/>(lógico)"]
    B -->|"verificar"| C["Normalización<br/>Sem 11"]
    B -->|"CREATE TABLE"| D["Modelado Físico<br/>Sem 10"]
```

```mermaid
graph TD
    R1["1:1"] -->|"FK + UNIQUE<br/>en participación total"| T1[Tabla A o B]
    R4["1:N"] -->|"FK en lado N"| T4[Tabla del lado N]
    R5["M:N"] -->|"tabla nueva"| T5["Tabla intermedia<br/>PK compuesta = 2 FK"]
    R7["Generalización"] -->|"PK=FK"| T7["Supertipo + Subtipos"]
```

---

## 4. Ejemplo completo (estilo proyecto: Cineplanet)

**Escenario:** una cadena de cines gestiona funciones (proyecciones). Cada `SALA` pertenece a una `SEDE`. Una `PELICULA` puede tener varios géneros (multivaluado). Cada `FUNCION` ocurre en una sala y proyecta una película. Un `CLIENTE` compra `ENTRADA`s; cada entrada corresponde a un asiento y una función.

**Razonamiento paso a paso:**

1. **SEDE, SALA, PELICULA, CLIENTE** → entidades fuertes → Regla 1.
2. **SEDE (1) — tiene — SALA (N):** relación 1:N → Regla 4 → FK `id_sede` va en `SALA` (lado N).
3. **PELICULA — tiene — GENERO (multivaluado):** Regla 6 → tabla separada `PELICULA_GENERO(id_pelicula, id_genero)`.
4. **SALA (1) — proyecta — FUNCION (N)** y **PELICULA (1) — se_proyecta_en — FUNCION (N):** dos relaciones 1:N → Regla 4 → `FUNCION` recibe ambas FK (`id_sala`, `id_pelicula`).
5. **CLIENTE (M) — compra — ENTRADA — corresponde_a — FUNCION/ASIENTO (N):** aquí la venta es M:N entre cliente y función/asiento con atributos propios → Regla 5 → tabla `ENTRADA` con FK a cliente, función y asiento.

```sql
-- Regla 1: entidades fuertes
CREATE TABLE Sede (
    id_sede INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(100) NOT NULL
);

CREATE TABLE Pelicula (
    id_pelicula INT PRIMARY KEY AUTO_INCREMENT,
    titulo VARCHAR(150) NOT NULL
);

CREATE TABLE Cliente (
    documento_cliente VARCHAR(15) PRIMARY KEY,
    nombre_completo VARCHAR(150) NOT NULL
);

-- Regla 4: 1:N -> FK en el lado N (Sala pertenece a Sede)
CREATE TABLE Sala (
    id_sala INT PRIMARY KEY AUTO_INCREMENT,
    capacidad INT NOT NULL CHECK (capacidad > 0),
    id_sede INT NOT NULL,
    FOREIGN KEY (id_sede) REFERENCES Sede(id_sede)
);

-- Regla 6: atributo multivaluado (géneros de una película)
CREATE TABLE Pelicula_Genero (
    id_pelicula INT,
    genero VARCHAR(30),
    PRIMARY KEY (id_pelicula, genero),
    FOREIGN KEY (id_pelicula) REFERENCES Pelicula(id_pelicula) ON DELETE CASCADE
);

-- Regla 4 (x2): Funcion recibe FK de Sala y de Pelicula (ambas 1:N)
CREATE TABLE Funcion (
    codigo_funcion INT PRIMARY KEY AUTO_INCREMENT,
    fecha DATE NOT NULL,
    id_sala INT NOT NULL,
    id_pelicula INT NOT NULL,
    FOREIGN KEY (id_sala) REFERENCES Sala(id_sala),
    FOREIGN KEY (id_pelicula) REFERENCES Pelicula(id_pelicula)
);

-- Regla 5: M:N (Cliente-Funcion) con atributos propios -> tabla intermedia
CREATE TABLE Entrada (
    codigo_entrada BIGINT PRIMARY KEY AUTO_INCREMENT,
    documento_cliente VARCHAR(15) NULL,   -- NULL permitido: venta sin cliente registrado
    codigo_funcion INT NOT NULL,
    precio DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (documento_cliente) REFERENCES Cliente(documento_cliente) ON DELETE SET NULL,
    FOREIGN KEY (codigo_funcion) REFERENCES Funcion(codigo_funcion)
);
```

**Nota importante:** aunque `ENTRADA` conceptualmente "resuelve" una relación M:N, aquí tiene su propia PK simple (`codigo_entrada`) en vez de PK compuesta — es válido cuando conviene identificar cada venta individualmente (alta volumetría, referencias desde otras tablas). La regla 5 exige las dos FK, no necesariamente que la PK sea compuesta si hay una razón de diseño física para usar un identificador propio.

---

## 5. Casos típicos de examen

- **Diseña** el esquema relacional completo a partir de un diagrama E-R dado con al menos una entidad débil, una relación M:N y una generalización.
- **Corrige** un esquema donde la FK de una relación 1:N está en el lado incorrecto (lado 1 en vez del lado N).
- **Convierte** una generalización disjunta y total a tablas, indicando qué restricción se pierde si no se implementa correctamente.
- **Justifica** por qué una relación 1:1 requiere `UNIQUE` en la FK y qué pasaría si se omite.
- **Detecta el error:** dado un `CREATE TABLE` con una tabla intermedia sin PK compuesta para una relación M:N, explica qué problema de integridad provoca.
- **¿Qué ocurriría si...?** conviertes una relación M:N usando solo una FK en una de las dos tablas (sin tabla intermedia).

---

## 6. Preguntas de recuperación

1. ¿Por qué la FK de una relación 1:N siempre va en el lado "muchos" y nunca en el lado "uno"?
2. ¿Qué diferencia hay entre transformar una entidad débil y transformar una relación identificadora?
3. ¿Cuándo aparece una tabla intermedia y qué dos elementos como mínimo debe contener su PK?
4. ¿Por qué en una relación 1:1 conviene poner la FK en el lado con participación total?
5. ¿Cómo se transforma un atributo compuesto y multivaluado a la vez (ej. "direcciones" con calle/ciudad/CP, y una persona puede tener varias)?
6. En una generalización, ¿por qué la PK del subtipo es también FK hacia el supertipo, y qué pasa si se le pone una PK independiente?
7. Dado un E-R con 3 entidades fuertes, 1 débil y una relación M:N, ¿cuántas tablas mínimo resultan? Justifica.

---

## 7. Mini práctica

1. Transforma: `PROVEEDOR(1) — suministra — (N) PRODUCTO`. Indica dónde va la FK y por qué.
2. Transforma la relación M:N `ALUMNO — se_matricula — CURSO` con atributo `nota`, e indica la PK de la tabla resultante.
3. Dada la entidad débil `DETALLE_FACTURA` (depende de `FACTURA`), escribe su `CREATE TABLE` completo con PK compuesta y `ON DELETE CASCADE`.
4. Una entidad `VEHICULO` se especializa en `AUTO` y `MOTO` (disjunta, total). Escribe las 3 tablas resultantes.
5. Identifica el error: `CREATE TABLE Matricula (id_alumno INT, id_curso INT, nota DECIMAL, PRIMARY KEY(id_alumno))` — ¿qué falta y por qué es grave?

---

## 8. Autoevaluación

- [ ] ¿Puedo enunciar las 7 reglas sin mirar la tabla?
- [ ] ¿Sé identificar en 5 segundos si una relación es 1:1, 1:N o M:N y dónde va la FK en cada caso?
- [ ] ¿Puedo transformar una entidad débil y una generalización sin dudar?
- [ ] ¿Puedo tomar un diagrama E-R completo y producir el `CREATE TABLE` de cada tabla?
- [ ] ¿Entiendo por qué un error aquí se propaga a la normalización y al diseño físico?

---

## 9. Resumen ejecutivo

La transformación E-R → Relacional sigue **7 reglas fijas**: (1) entidad fuerte → tabla con PK; (2) entidad débil → tabla con PK compuesta (PK propietaria + discriminante) y FK `CASCADE`; (3) relación 1:1 → FK + `UNIQUE` en el lado de participación total; (4) relación 1:N → FK en el lado **N**; (5) relación M:N → tabla intermedia con PK compuesta (dos FK); (6) atributo multivaluado → tabla separada con FK; (7) generalización → supertipo + subtipos donde la PK del subtipo es también FK al supertipo. Las reglas 4 y 5 son las más evaluadas: memoriza "FK donde caben varias referencias" y "M:N siempre necesita tabla nueva". Los atributos de la relación (ej. fecha, nota, cantidad) se colocan en la tabla intermedia o en la tabla que recibe la FK, nunca repartidos arbitrariamente. La Notación Barker es una forma visual alternativa (Oracle): usa `#` para PK, `*` para obligatorio, `○` para opcional, y "pata de gallo" para "muchos" — rara vez se pide diseñar en Barker, pero sí reconocerla. Todo error en esta fase (FK mal ubicada, tabla intermedia faltante, generalización mal transformada) se hereda directamente a la normalización y a la implementación física, por lo que conviene verificar aquí antes de avanzar.
