# 🗺️ Panorama General — Recta Final del Curso (Sem 09-13)

## Diseño de Bases de Datos · UNMSM 2026-I · Repaso Express

> Este archivo responde una sola pregunta: **¿qué lugar ocupa cada tema dentro del proceso completo de diseñar una base de datos?**
> Léelo primero. Todo lo demás (sem09.md → sem13.md, cheatsheet, errores, simulacro) son detalles de las etapas que aquí se presentan.

---

## 1. La idea central del curso en una frase

> **Diseñar una base de datos es un proceso de traducción en cadena:** una realidad de negocio se traduce a un modelo conceptual (E-R), el modelo conceptual se traduce a tablas (Relacional), las tablas se verifican y corrigen (Normalización), las tablas se implementan físicamente (Modelado Físico), se optimizan para que respondan rápido (Optimización), y finalmente se protegen (Seguridad).

Cada eslabón **depende del anterior** y **condiciona al siguiente**. Un error en el diagrama E-R (semana 03-04) se propaga hasta el examen final si no se corrige. Por eso el examen no evalúa temas aislados: evalúa si puedes seguir la cadena completa sin romperla.

---

## 2. Diagrama Mermaid del flujo completo

```mermaid
flowchart TD
    subgraph FASE0["Fase 0 · Ya evaluado (contexto, no examen)"]
        A0["Requisitos del negocio<br/>(Sem 01-02)"] --> A1["Modelo E-R / EER<br/>(Sem 03-04)<br/>Entidades, atributos,<br/>relaciones, generalización"]
        A1 --> A2["Modelo Relacional<br/>(Sem 05)<br/>Tablas, claves,<br/>restricciones"]
    end

    subgraph FASE1["Fase 1 · Puente conceptual → lógico"]
        A2 --> B["🔷 Sem 09<br/>TRANSFORMACIÓN E-R → RELACIONAL<br/>7 reglas de mapeo"]
    end

    subgraph FASE2["Fase 2 · Calidad del diseño lógico"]
        B --> C["🔷 Sem 11<br/>NORMALIZACIÓN<br/>1FN → 2FN → 3FN → FNBC<br/>elimina anomalías"]
    end

    subgraph FASE3["Fase 3 · Implementación y almacenamiento"]
        C --> D["🔷 Sem 10<br/>MODELADO FÍSICO<br/>archivos, índices,<br/>estimación de espacio"]
    end

    subgraph FASE4["Fase 4 · Rendimiento en producción"]
        D --> E["🔷 Sem 12<br/>OPTIMIZACIÓN<br/>selectividad, EXPLAIN,<br/>desnormalización, escalado"]
    end

    subgraph FASE5["Fase 5 · Protección del sistema"]
        E --> F["🔷 Sem 13<br/>SEGURIDAD<br/>autenticación, autorización,<br/>vistas, encriptación"]
    end

    style B fill:#4ecdc4,color:#000
    style C fill:#4ecdc4,color:#000
    style D fill:#4ecdc4,color:#000
    style E fill:#4ecdc4,color:#000
    style F fill:#4ecdc4,color:#000
```

**Nota sobre el orden real vs. el orden lógico:** en el sílabo, la Normalización (sem 11) se dicta *después* del Modelado Físico (sem 10). Pero conceptualmente, la Normalización corrige el diseño **lógico** (tablas), mientras que el Modelado Físico decide **cómo almacenar** ese diseño ya (idealmente) correcto. En el diagrama de arriba se muestran en el orden lógico de dependencia porque así se entienden mejor las conexiones; en tus apuntes puedes estudiarlas en el orden del sílabo (09 → 10 → 11 → 12 → 13) sin problema, ya que son en gran parte independientes entre sí.

---

## 3. ¿Qué problema resuelve cada semana?

| Semana | Pregunta que responde | Entrada | Salida |
|--------|------------------------|---------|--------|
| **09 — Transformación** | ¿Cómo convierto mi diagrama E-R en tablas? | Diagrama E-R/EER | Esquema relacional (tablas, PK, FK) |
| **10 — Modelado Físico** | ¿Cómo almaceno estas tablas de forma eficiente? | Esquema relacional | Estructura de archivos + índices básicos |
| **11 — Normalización** | ¿Mi esquema de tablas es correcto o tiene redundancia/anomalías? | Esquema relacional (crudo) | Esquema relacional depurado (3FN) |
| **12 — Optimización** | ¿Cómo hago que las consultas sobre mi BD ya construida respondan rápido? | Esquema físico + patrones de consulta reales | Índices justificados, decisiones de desnormalización, estrategia de escalado |
| **13 — Seguridad** | ¿Cómo protejo la BD de accesos indebidos o pérdida de datos? | BD en producción | Usuarios, roles, permisos, vistas, cifrado |

**Idea clave:** 09 y 11 son sobre la **corrección** del diseño (¿está bien hecho?). 10 y 12 son sobre el **rendimiento** (¿responde rápido?). 13 es sobre la **protección** (¿está a salvo?). El examen puede pedirte que ubiques en qué categoría cae una decisión de diseño — es una pregunta típica de integración.

---

## 4. Las conexiones que el profesor más explota

```mermaid
graph LR
    ED["Entidad débil<br/>(Sem 03)"] -->|"Regla 2"| PKC["PK compuesta<br/>+ CASCADE<br/>(Sem 09)"]
    PKC -->|"¿tiene dep. parcial?"| N2["Verificar 2FN<br/>(Sem 11)"]

    MN["Relación M:N<br/>(Sem 03)"] -->|"Regla 5"| TI["Tabla intermedia<br/>PK compuesta<br/>(Sem 09)"]
    TI -->|"columnas usadas en JOIN"| IDX["Candidatas a índice<br/>(Sem 10/12)"]

    GEN["Generalización<br/>(Sem 04)"] -->|"Regla 7"| SUP["Supertipo + subtipos<br/>PK=FK<br/>(Sem 09)"]

    RED["Redundancia<br/>no controlada<br/>(Sem 01)"] -->|"se elimina con"| NORM["Normalización<br/>3FN<br/>(Sem 11)"]
    NORM -->|"a veces se revierte<br/>con evidencia"| DESNORM["Desnormalización<br/>con criterio<br/>(Sem 12)"]

    ESQUEMA["Esquema ya<br/>normalizado"] -->|"¿quién puede<br/>ver/editar qué?"| SEG["Autorización<br/>y vistas<br/>(Sem 13)"]
```

Estas cinco flechas son, en la práctica, **la mitad del examen**: entidad débil → PK compuesta, M:N → tabla intermedia, generalización → PK=FK, redundancia → normalización/desnormalización, y esquema → seguridad.

---

## 5. Regla 80/20 aplicada a esta recta final

Lo que **con altísima probabilidad** aparece en el examen (dominarlo cubre la mayoría del puntaje):

- Las 7 reglas de transformación E-R → Relacional (especialmente 1:N→FK en el lado N, y M:N→tabla intermedia).
- Normalizar una tabla paso a paso hasta 3FN, identificando dependencias parciales y transitivas.
- Cuándo crear un índice y de qué tipo (B-tree vs Hash), y saber leer/justificar con selectividad.
- Diferenciar normalizar vs. desnormalizar y saber justificar cada decisión.
- Niveles de seguridad, autenticación vs. autorización, y el rol de las vistas como mecanismo de seguridad.

Lo que aparece **con menor frecuencia** (repásalo, pero no le dediques horas):

- FNBC (rara vez se pide resolver, más para definir).
- Notación Barker (suele ser una pregunta corta de reconocimiento, no de diseño completo).
- Sharding/replicación/CAP (nivel conceptual, no se pide implementar).
- Cifrado de clave pública en detalle matemático (basta con la idea general simétrico vs. asimétrico).

---

## 6. Cómo estudiar este material en pocas horas

```
1. Lee este panorama (10 min) — ya lo hiciste.
2. Por cada semana (09→13), en este orden:
   a. Lee "¿Dónde estamos?" y el diagrama conceptual (5 min)
   b. Lee conceptos fundamentales + ejemplo completo (15 min)
   c. Responde de memoria las preguntas de recuperación, SIN mirar (5 min)
   d. Resuelve la mini práctica (10-15 min)
   e. Marca la autoevaluación (2 min)
   → Total por semana: ~40-45 min × 5 semanas ≈ 3.5 horas

3. Repasa cheatsheet_final.md (15 min) — la noche antes o la mañana del examen.
4. Lee errores_frecuentes.md una vez (10 min).
5. Resuelve simulacro_final.md a libro cerrado (60-90 min) el día antes.
```

Con esto cubres el flujo completo: **entender → conectar → recordar → resolver**, en ese orden de prioridad, tal como pide este repaso.
