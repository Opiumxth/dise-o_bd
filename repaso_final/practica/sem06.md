# Práctica — Semana 06: SQL — DDL

---

## Ejercicio 1 · Concepto básico

**Enunciado:** Escribe la sentencia CREATE TABLE para la siguiente entidad, incluyendo TODAS las restricciones:

> PRODUCTO: id_producto (PK, autoincremental), nombre (obligatorio, único), precio (obligatorio, mayor a 0), stock (valor por defecto 0, no puede ser negativo), categoria (solo puede ser 'Electrónica', 'Ropa' o 'Alimentos').

```sql
-- Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

```sql
CREATE TABLE Producto (
    id_producto INT PRIMARY KEY AUTO_INCREMENT,
    nombre VARCHAR(100) NOT NULL UNIQUE,
    precio DECIMAL(10,2) NOT NULL CHECK (precio > 0),
    stock INT DEFAULT 0 CHECK (stock >= 0),
    categoria VARCHAR(20) CHECK (categoria IN ('Electrónica', 'Ropa', 'Alimentos'))
);
```

**Restricciones implementadas:**
- `PRIMARY KEY AUTO_INCREMENT` → integridad de entidad + generación automática
- `NOT NULL UNIQUE` → obligatorio y sin duplicados
- `CHECK (precio > 0)` → restricción de dominio
- `DEFAULT 0 CHECK (stock >= 0)` → valor por defecto + restricción de dominio
- `CHECK (categoria IN (...))` → restricción de dominio con valores enumerados

</details>

---

## Ejercicio 2 · Aplicación directa

**Enunciado:** Dado el siguiente escenario, escribe TODAS las sentencias CREATE TABLE en el **orden correcto** (las tablas padre antes que las hijas):

> - DEPARTAMENTO: codigo (PK), nombre (obligatorio, único), ciudad (solo 'Lima', 'Arequipa' o 'Trujillo')
> - EMPLEADO: dni (PK, CHAR 8), nombre (obligatorio), jefe (FK recursiva a sí mismo, puede ser NULL), salario (obligatorio, mayor a 0), cod_dep (FK a DEPARTAMENTO, obligatorio)

```sql
-- Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

```sql
-- 1. Tabla padre (sin dependencias)
CREATE TABLE Departamento (
    codigo INT PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL UNIQUE,
    ciudad VARCHAR(20) CHECK (ciudad IN ('Lima', 'Arequipa', 'Trujillo'))
);

-- 2. Tabla hija (depende de Departamento y de sí misma)
CREATE TABLE Empleado (
    dni CHAR(8) PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    jefe CHAR(8),
    salario DECIMAL(10,2) NOT NULL CHECK (salario > 0),
    cod_dep INT NOT NULL,
    CONSTRAINT fk_empleado_jefe
        FOREIGN KEY (jefe) REFERENCES Empleado(dni),
    CONSTRAINT fk_empleado_dep
        FOREIGN KEY (cod_dep) REFERENCES Departamento(codigo)
);
```

**Notas:**
- DEPARTAMENTO se crea primero porque EMPLEADO referencia a DEPARTAMENTO.
- La FK recursiva (`jefe` referencia a `Empleado.dni`) funciona porque la tabla ya existe al momento de definir la restricción.
- `jefe` puede ser NULL (no todo empleado tiene jefe — participación parcial).
- `cod_dep` es NOT NULL (todo empleado DEBE pertenecer a un departamento — participación total).

</details>

---

## Ejercicio 3 · Caso típico de examen

**Enunciado:** Implementa en SQL la siguiente jerarquía de generalización/especialización:

> CUENTA_BANCARIA(#numero_cuenta, *saldo, *fecha_apertura)
> Especialización: AHORRO, CORRIENTE — Disjunta, Total
> AHORRO tiene: tasa_interes (entre 0 y 100)
> CORRIENTE tiene: limite_sobregiro (mayor o igual a 0)

Cada subtipo debe garantizar el patrón "PK es también FK al supertipo".

```sql
-- Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

```sql
-- Supertipo
CREATE TABLE Cuenta_Bancaria (
    numero_cuenta VARCHAR(20) PRIMARY KEY,
    saldo DECIMAL(12,2) NOT NULL,
    fecha_apertura DATE NOT NULL
);

-- Subtipo 1: AHORRO
CREATE TABLE Ahorro (
    numero_cuenta VARCHAR(20) PRIMARY KEY,
    tasa_interes DECIMAL(5,2) CHECK (tasa_interes BETWEEN 0 AND 100),
    CONSTRAINT fk_ahorro_cuenta
        FOREIGN KEY (numero_cuenta) REFERENCES Cuenta_Bancaria(numero_cuenta)
        ON DELETE CASCADE ON UPDATE CASCADE
);

-- Subtipo 2: CORRIENTE
CREATE TABLE Corriente (
    numero_cuenta VARCHAR(20) PRIMARY KEY,
    limite_sobregiro DECIMAL(12,2) CHECK (limite_sobregiro >= 0),
    CONSTRAINT fk_corriente_cuenta
        FOREIGN KEY (numero_cuenta) REFERENCES Cuenta_Bancaria(numero_cuenta)
        ON DELETE CASCADE ON UPDATE CASCADE
);
```

**Patrón clave:** `numero_cuenta` en cada subtipo es PK (identifica la fila) **y** FK (referencia al supertipo). Esto garantiza que cada cuenta de ahorro o corriente está asociada a una cuenta bancaria base.

</details>

---

## Ejercicio 4 · Caso intermedio

**Enunciado:** Escribe las sentencias ALTER TABLE necesarias para:

a) Agregar una columna `email` (VARCHAR 100, obligatorio) a la tabla Empleado.
b) Agregar una restricción UNIQUE sobre el email recién creado.
c) Modificar la columna `ciudad` de Departamento para que sea VARCHAR(30) en vez de VARCHAR(20).
d) Agregar una restricción CHECK en Empleado para que el salario sea como máximo 50000.
e) Eliminar la columna `ciudad` de Departamento.

```sql
-- Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

```sql
-- a) Agregar columna email
ALTER TABLE Empleado ADD COLUMN email VARCHAR(100) NOT NULL;

-- b) UNIQUE sobre email
ALTER TABLE Empleado ADD CONSTRAINT uq_empleado_email UNIQUE(email);

-- c) Modificar tipo de ciudad
ALTER TABLE Departamento MODIFY COLUMN ciudad VARCHAR(30);

-- d) CHECK salario máximo
ALTER TABLE Empleado ADD CONSTRAINT chk_salario_max CHECK (salario <= 50000);

-- e) Eliminar columna ciudad
ALTER TABLE Departamento DROP COLUMN ciudad;
```

**Nota:** En MySQL, si la columna `ciudad` tenía un CHECK, al eliminarla el CHECK también se elimina. Si hubiera una FK referenciando esa columna, no se podría eliminar sin antes eliminar la FK.

</details>

---

## Ejercicio 5 · Caso integrador

**Enunciado:** A partir del siguiente diagrama E-R, escribe **todos** los CREATE TABLE con restricciones completas. Incluye ON DELETE/ON UPDATE donde sea apropiado.

```
CLIENTE(#dni CHAR(8), *nombre, *telefono)
AUTO(#placa VARCHAR(10), *marca, *modelo, *anio CHECK > 2000)

FACTURA(#numero CHAR(6), *fecha, dni FK→CLIENTE, placa FK→AUTO)
Restricción: Una factura es de un cliente XOR de un auto, nunca ambos.
FACTURA tiene DETALLE (entidad débil):
DETALLE(numero_linea [discriminante], *descripcion, *monto CHECK > 0)
```

```sql
-- Tu respuesta aquí
```

<details>
<summary><strong>Solución</strong></summary>

```sql
-- 1. Entidades fuertes (sin dependencias)
CREATE TABLE Cliente (
    dni CHAR(8) PRIMARY KEY,
    nombre VARCHAR(50) NOT NULL,
    telefono VARCHAR(20)
);

CREATE TABLE Auto (
    placa VARCHAR(10) PRIMARY KEY,
    marca VARCHAR(30) NOT NULL,
    modelo VARCHAR(30) NOT NULL,
    anio INT CHECK (anio > 2000)
);

-- 2. Factura (depende de Cliente y Auto, con CHECK XOR)
CREATE TABLE Factura (
    numero CHAR(6) PRIMARY KEY,
    fecha DATETIME NOT NULL,
    dni CHAR(8),
    placa VARCHAR(10),
    CONSTRAINT fk_factura_cliente
        FOREIGN KEY (dni) REFERENCES Cliente(dni)
        ON DELETE RESTRICT,
    CONSTRAINT fk_factura_auto
        FOREIGN KEY (placa) REFERENCES Auto(placa)
        ON DELETE RESTRICT,
    CONSTRAINT chk_xor_cliente_auto
        CHECK ((dni IS NULL AND placa IS NOT NULL)
            OR (dni IS NOT NULL AND placa IS NULL))
);

-- 3. Detalle (entidad débil de Factura)
CREATE TABLE Detalle (
    numero_factura CHAR(6),
    numero_linea INT,
    descripcion VARCHAR(200) NOT NULL,
    monto DECIMAL(10,2) CHECK (monto > 0),
    PRIMARY KEY (numero_factura, numero_linea),
    CONSTRAINT fk_detalle_factura
        FOREIGN KEY (numero_factura) REFERENCES Factura(numero)
        ON DELETE CASCADE
);
```

**Decisiones de diseño:**
- La restricción XOR se implementa con CHECK: exactamente uno de dni/placa es NOT NULL.
- DETALLE es entidad débil: PK compuesta = numero_factura + numero_linea.
- ON DELETE CASCADE en DETALLE: si se borra la factura, se borran sus detalles.
- ON DELETE RESTRICT en Factura→Cliente/Auto: no se puede borrar un cliente o auto que tenga facturas.

</details>
