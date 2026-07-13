# Semana 13 — Seguridad en Bases de Datos

## Repaso Express · Diseño de Bases de Datos

> Nota: este tema **no está cubierto en `repaso_final`** (esa guía termina en un "repaso general" de 12 semanas). El contenido de este archivo se construyó directamente desde `sem13/teoria/T13-Seguridad...pdf`, complementado con sintaxis SQL estándar de control de acceso (DCL) que conecta con lo visto en la semana 06.

---

## 1. ¿Dónde estamos?

**Problema que resuelve:** ya tienes un esquema correcto (sem 09, 11) y eficiente (sem 10, 12). El último problema pendiente es: ¿quién puede ver o modificar estos datos, y cómo evitas accesos indebidos, pérdida o alteración de la información?

**Por qué aparece ahora:** la seguridad es la última capa porque protege **todo lo construido antes** — no tiene sentido asegurar una base de datos mal diseñada, pero tampoco tiene sentido dejar sin protección una base de datos bien diseñada.

**Conexión con lo anterior:** retoma el DCL (`GRANT`/`REVOKE`) mencionado brevemente en la semana 06 (junto a DDL y DML) y lo desarrolla en profundidad. También retoma las **vistas** (mecanismo ya usado en el proyecto para mostrar solo cierta información, ej. `VW_STOCK_BAJO`) como herramienta de seguridad, no solo de conveniencia.

**Cómo prepara lo siguiente:** es el cierre del curso — no hay una "semana 14" que dependa de esto, pero en el simulacro final se evalúa junto con todo lo demás como parte de un diseño integral.

---

## 2. Conceptos fundamentales

**Seguridad vs. Integridad — la distinción más preguntada:**

| | Seguridad | Integridad |
|---|-----------|-------------|
| Protege contra | Accesos **mal intencionados** o no autorizados | Pérdidas **accidentales** de consistencia |
| Pregunta que responde | ¿Este usuario está autorizado a hacer esto? | ¿Lo que el usuario intenta hacer es correcto? |
| Ejemplo | Un usuario sin permiso intenta leer sueldos | Un error de transacción deja un saldo negativo no permitido |
| Similitud | Ambas requieren que el DBMS conozca las restricciones y las supervise, expresadas en un lenguaje (DDL/constraints para integridad, DCL para seguridad) | |

**Los 5 niveles de seguridad (de la base hacia arriba):**

| Nivel | Qué protege | Ejemplo de medida |
|-------|-------------|---------------------|
| **Físico** | El hardware y las instalaciones | Discos espejo (RAID), vigilancia de sala de servidores |
| **Humano** | Robo/uso indebido de credenciales | Cambiar contraseñas frecuentemente, no usar cuentas "guest" |
| **Sistema Operativo** | Acceso a nivel de archivos del SO | Límite de intentos de login, restringir acceso directo a archivos de datos |
| **Red** | Comunicación entre sitios | Cifrado de mensajes, autenticación de sitios remotos |
| **DBMS** | Acceso a los datos mismos | Autenticación, autorización, vistas, encriptación |

**Los 3 mecanismos a nivel de DBMS (el foco principal del examen):**

1. **Autenticación:** confirmar que el usuario es quien dice ser. Basada en algo que **sabe** (contraseña), algo que **posee** (tarjeta), o algo que **es** (huella digital).
2. **Autorización (y vistas):** una vez autenticado, ¿qué puede hacer? Tipos: lectura, inserción, actualización, eliminación. Las **vistas** limitan qué porción de la BD ve cada usuario — ocultan columnas/filas sin necesidad de duplicar tablas.
3. **Encriptación:** ocultar datos confidenciales en tránsito (red) o en reposo (almacenados). Cifrado **simétrico** (misma clave para cifrar/descifrar) vs. **asimétrico**/clave pública (clave pública para cifrar, clave privada secreta para descifrar; ninguna se deduce de la otra).

---

## 3. Diagrama conceptual

```mermaid
flowchart TD
    U["Usuario solicita acceso"] --> AUT["1. Autenticación<br/>¿Es quien dice ser?"]
    AUT -->|"Sí"| AUZ["2. Autorización<br/>¿Qué puede hacer?"]
    AUT -->|"No"| REJ["Acceso denegado"]
    AUZ --> V["Vista / permiso<br/>limita qué ve y qué hace"]
    V --> ENC["3. Encriptación<br/>protege el dato en tránsito<br/>y en almacenamiento"]
```

```mermaid
graph LR
    N1["Físico"] --> N2["Humano"] --> N3["Sistema Operativo"] --> N4["Red"] --> N5["DBMS"]
    style N5 fill:#4ecdc4,color:#000
```

---

## 4. Ejemplo completo (implementación SQL — DCL)

**Escenario (Cineplanet):** el sistema tiene tres tipos de usuarios: el **cajero** (solo registra ventas y consulta inventario de su sede), el **gerente de sede** (además ve reportes financieros de su sede) y el **auditor central** (solo lectura de todo, sin poder modificar nada).

**Razonamiento:** en vez de dar acceso total a todos, se crean roles/usuarios con el **mínimo privilegio necesario** (principio de seguridad más importante).

```sql
-- 1. AUTENTICACIÓN: crear los usuarios
CREATE USER 'cajero_s01'@'localhost' IDENTIFIED BY 'ClaveSegura#1';
CREATE USER 'gerente_s01'@'localhost' IDENTIFIED BY 'ClaveSegura#2';
CREATE USER 'auditor'@'localhost' IDENTIFIED BY 'ClaveSegura#3';

-- 2. AUTORIZACIÓN: privilegios mínimos según el rol

-- El cajero solo inserta ventas y lee inventario (nunca borra ni ve sueldos)
GRANT SELECT ON cineplanet_db.Inventario TO 'cajero_s01'@'localhost';
GRANT SELECT, INSERT ON cineplanet_db.Venta TO 'cajero_s01'@'localhost';
GRANT SELECT, INSERT ON cineplanet_db.Entrada TO 'cajero_s01'@'localhost';

-- El gerente además puede ver el reporte financiero (a través de una VISTA, no de la tabla completa)
GRANT SELECT ON cineplanet_db.VW_REPORTE_FINANCIERO_SEDE TO 'gerente_s01'@'localhost';

-- El auditor solo lee, nunca modifica, y ve todas las sedes
GRANT SELECT ON cineplanet_db.* TO 'auditor'@'localhost';

-- 3. VISTA como mecanismo de seguridad: oculta columnas sensibles (ej. datos de empleado)
CREATE VIEW VW_REPORTE_FINANCIERO_SEDE AS
SELECT v.id_sede, v.fecha, SUM(v.monto_total) AS total_dia
FROM Venta v
GROUP BY v.id_sede, v.fecha;
-- El gerente nunca ve la tabla Empleado ni el detalle de cada transacción individual del cliente.

-- Revocar un privilegio si el rol cambia
REVOKE INSERT ON cineplanet_db.Venta FROM 'cajero_s01'@'localhost';
```

**Conclusión del ejemplo:** la autorización real se implementa combinando `GRANT`/`REVOKE` (privilegios sobre tablas) con **vistas** (que limitan qué columnas/filas son visibles) — nunca dando acceso total "por comodidad".

---

## 5. Casos típicos de examen

- **Diferencia** seguridad de integridad con un ejemplo propio de cada una.
- **Diseña** un esquema de permisos (usuarios/roles) para un caso de negocio con al menos 2 tipos de usuario con distinto nivel de acceso.
- **Justifica** por qué una vista es también un mecanismo de seguridad y no solo de comodidad de consulta.
- **Explica** los 5 niveles de seguridad con un ejemplo de amenaza y de medida en cada uno.
- **Compara** cifrado simétrico vs. asimétrico: ¿en qué escenario usarías cada uno?
- **¿Qué ocurriría si...?** se otorga `GRANT ALL PRIVILEGES` a todos los usuarios de una aplicación por simplicidad.

---

## 6. Preguntas de recuperación

1. ¿Cuál es la diferencia entre seguridad e integridad? Da un ejemplo de cada una que no esté en este archivo.
2. ¿Cuáles son los 5 niveles de seguridad y qué protege cada uno?
3. ¿Qué diferencia hay entre autenticación y autorización?
4. ¿Por qué una vista puede usarse como mecanismo de seguridad?
5. ¿Qué tipos de autorización existen sobre una vista o tabla?
6. ¿Cuál es la diferencia entre cifrado simétrico y cifrado de clave pública (asimétrico)?
7. ¿Qué principio de seguridad se viola si se le da `GRANT ALL` a un usuario que solo necesita leer una tabla?

---

## 7. Mini práctica

1. Escribe las sentencias `GRANT` necesarias para un usuario `reportes` que solo debe poder hacer `SELECT` sobre las tablas `Venta` y `Entrada`, sin poder modificarlas.
2. Diseña una vista que oculte la columna `salario` de la tabla `Empleado`, exponiendo solo `nombre_completo`, `id_area` y `id_cargo`. Explica en una línea por qué esto protege la información sensible.
3. Clasifica cada amenaza en su nivel de seguridad correspondiente (físico, humano, SO, red, DBMS): (a) un empleado comparte su contraseña, (b) un incendio en la sala de servidores, (c) un atacante intercepta tráfico entre dos sedes, (d) un usuario de la BD accede a una tabla que no le corresponde.
4. Explica con un ejemplo por qué la integridad referencial (sem 05) y la seguridad son conceptos distintos, aunque ambos "protegen" la base de datos.

---

## 8. Autoevaluación

- [ ] ¿Puedo diferenciar seguridad de integridad sin confundirlas?
- [ ] ¿Puedo nombrar y explicar los 5 niveles de seguridad?
- [ ] ¿Sé diferenciar autenticación de autorización con ejemplos?
- [ ] ¿Puedo escribir sentencias `GRANT`/`REVOKE` básicas y diseñar una vista con fines de seguridad?
- [ ] ¿Entiendo la diferencia entre cifrado simétrico y asimétrico a nivel conceptual?

---

## 9. Resumen ejecutivo

La **seguridad** protege contra accesos mal intencionados o no autorizados (robo, alteración o destrucción de datos); la **integridad** protege contra pérdidas accidentales de consistencia (errores lógicos, fallos de transacción). Ambas requieren que el DBMS conozca las restricciones y las supervise, pero son conceptos distintos y no deben confundirse. La seguridad se organiza en 5 niveles: físico (hardware/instalaciones), humano (contraseñas, políticas de acceso), sistema operativo (login, acceso a archivos), red (cifrado y autenticación entre sitios) y DBMS (el nivel más evaluado). A nivel de DBMS, los 3 mecanismos centrales son: **autenticación** (confirmar identidad: algo que sabes, tienes o eres), **autorización** (definir qué puede hacer cada usuario: lectura/inserción/actualización/eliminación, implementada con `GRANT`/`REVOKE` y con **vistas** que ocultan columnas o filas sensibles) y **encriptación** (proteger datos en tránsito o en reposo, simétrica con una sola clave compartida o asimétrica con par de claves pública/privada). El principio rector es el de **mínimo privilegio**: cada usuario debe tener acceso solo a lo que necesita para su rol, nunca acceso total por comodidad. Las vistas, más allá de simplificar consultas, son una herramienta real de seguridad porque permiten exponer un subconjunto de datos sin duplicar tablas ni arriesgar información sensible.
