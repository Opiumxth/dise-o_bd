# 📚 Repaso Final — Diseño de Bases de Datos

## UNMSM 2026-I · Prof. Robert Elías Espinoza Domínguez

> Biblioteca de conocimiento permanente para el curso completo.
> Cada semana es autocontenida y puede estudiarse de forma independiente en 60-90 min.

---

## 🗺️ Mapa del Curso

```mermaid
graph LR
    subgraph "Unidad I: Fundamentos"
        S0["Sem 00<br/>Presentación"]
        S1["Sem 01<br/>Intro a BD"]
        S2["Sem 02<br/>Modelos y<br/>Arquitectura"]
    end
    subgraph "Unidad II: Modelado"
        S3["Sem 03<br/>Modelo E-R"]
        S4["Sem 04<br/>E-R Extendido"]
        S5["Sem 05<br/>Modelo<br/>Relacional"]
    end
    subgraph "Unidad III: SQL"
        S6["Sem 06<br/>DDL"]
        S7["Sem 07<br/>DML"]
        S8["Sem 08<br/>Álgebra<br/>Relacional"]
    end
    subgraph "Unidad IV: Diseño Avanzado"
        S9["Sem 09<br/>E-R → Relacional"]
        S10["Sem 10<br/>Modelado Físico"]
        S11["Sem 11<br/>Normalización"]
        S12["Sem 12<br/>Repaso e<br/>Integración"]
    end
    S0 --> S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8 --> S9 --> S10 --> S11 --> S12
```

---

## 📖 Guías Teóricas

| Semana | Tema | Archivo |
|--------|------|---------|
| 00 | Presentación del curso y sílabo | [sem00.md](sem00.md) |
| 01 | Introducción a Bases de Datos | [sem01.md](sem01.md) |
| 02 | Modelos de Datos y Arquitectura de BD | [sem02.md](sem02.md) |
| 03 | Modelo Entidad-Relación (E-R) | [sem03.md](sem03.md) |
| 04 | Modelo E-R Extendido (EER) | [sem04.md](sem04.md) |
| 05 | Modelo Relacional | [sem05.md](sem05.md) |
| 06 | SQL — DDL (Lenguaje de Definición de Datos) | [sem06.md](sem06.md) |
| 07 | SQL — DML (Lenguaje de Manipulación de Datos) | [sem07.md](sem07.md) |
| 08 | Álgebra Relacional | [sem08.md](sem08.md) |
| 09 | Transformación E-R a Modelo Relacional | [sem09.md](sem09.md) |
| 10 | Modelado de Datos Físico | [sem10.md](sem10.md) |
| 11 | Normalización | [sem11.md](sem11.md) |
| 12 | Integración y Repaso General | [sem12.md](sem12.md) |

---

## 📝 Práctica

| Semana | Tema | Archivo |
|--------|------|---------|
| 00 | Orientación y exploración | [practica/sem00.md](practica/sem00.md) |
| 01 | Conceptos fundamentales | [practica/sem01.md](practica/sem01.md) |
| 02 | Arquitectura y modelos | [practica/sem02.md](practica/sem02.md) |
| 03 | Diagramas E-R | [practica/sem03.md](practica/sem03.md) |
| 04 | E-R Extendido | [practica/sem04.md](practica/sem04.md) |
| 05 | Modelo relacional y claves | [practica/sem05.md](practica/sem05.md) |
| 06 | CREATE TABLE y restricciones | [practica/sem06.md](practica/sem06.md) |
| 07 | SELECT, JOIN, GROUP BY | [practica/sem07.md](practica/sem07.md) |
| 08 | Álgebra relacional | [practica/sem08.md](practica/sem08.md) |
| 09 | Transformación E-R → Relacional | [practica/sem09.md](practica/sem09.md) |
| 10 | Diseño físico | [practica/sem10.md](practica/sem10.md) |
| 11 | Normalización | [practica/sem11.md](practica/sem11.md) |
| 12 | Integración completa | [practica/sem12.md](practica/sem12.md) |

---

## 🔧 Material de Referencia

| Recurso | Descripción | Archivo |
|---------|-------------|---------|
| 📋 Cheatsheet | Referencia rápida: sintaxis, reglas, tablas comparativas | [cheatsheet.md](cheatsheet.md) |
| ⚠️ Errores frecuentes | Recopilación de errores comunes organizados por categoría | [errores_frecuentes.md](errores_frecuentes.md) |
| 📄 Simulacro final | Examen completo simulado con soluciones desarrolladas | [simulacro_final.md](simulacro_final.md) |

---

## 🎯 Cómo usar este material

### Sesión de estudio típica (60-90 min)

```
1. Teoría (25-30 min)
   └─ Leer la guía de la semana (semXX.md)
   └─ Responder las preguntas de recuperación activa

2. Práctica (25-30 min)
   └─ Resolver los ejercicios (practica/semXX.md)
   └─ Comparar con las soluciones

3. Revisión (10-15 min)
   └─ Revisar errores frecuentes de la semana
   └─ Completar la autoevaluación
   └─ Anotar qué conceptos revisar de nuevo
```

### Repaso rápido (15-20 min)

```
1. Leer el "Resumen de una página" al final de cada semana
2. Consultar el cheatsheet.md
3. Revisar errores_frecuentes.md
```

### Simulacro de examen (90-120 min)

```
1. Resolver simulacro_final.md sin apuntes
2. Revisar respuestas
3. Identificar temas débiles
4. Repasar esos temas con las guías correspondientes
```

---

> **Fuentes:** Material de clase (PDFs sem01-10), laboratorio Lab5-G6, monografía, guía de proyecto final, repasoParcial existente.
>
> *Material generado y curado para uso permanente durante toda la carrera.*
