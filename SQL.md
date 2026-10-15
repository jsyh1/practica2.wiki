
-- ================================================================
-- SISTEMA: examen2_soto
-- Script completo de creacion de base de datos
-- Motor: MySQL 8.0.16 o posterior
--
-- Incluye:
--   1. Creacion de la base de datos.
--   2. Creacion de las tablas.
--   3. Relaciones y claves foraneas.
--   4. Herencia JOINED para Tarjeta, Debito y Credito.
--   5. Estados de tarjeta para HU-01.
--   6. Restricciones de integridad.
--   7. Datos de prueba.
--
-- IMPORTANTE:
--   Este script esta pensado para una instalacion nueva.
--   No elimina tablas existentes ni borra datos anteriores.
--   Si ya existen tablas, revisa su estructura antes de ejecutarlo.
-- ================================================================


-- ================================================================
-- 1. CREACION DE LA BASE DE DATOS
-- ================================================================

CREATE DATABASE IF NOT EXISTS examen2_soto
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

USE examen2_soto;


-- ================================================================
-- 2. TABLA: titular
-- Almacena la informacion de los titulares de las tarjetas.
-- ================================================================

CREATE TABLE IF NOT EXISTS titular (
    id      VARCHAR(50)  NOT NULL,
    nombre  VARCHAR(100) NOT NULL,

    CONSTRAINT pk_titular
        PRIMARY KEY (id)

) ENGINE = InnoDB;


-- ================================================================
-- 3. TABLA: tarjeta
-- Clase base de la jerarquia de tarjetas.
-- Contiene los atributos comunes a Debito y Credito.
--
-- Estados permitidos:
--   ACTIVA     -> puede utilizarse.
--   BLOQUEADA  -> temporalmente no puede utilizarse.
--   CANCELADA  -> no puede utilizarse definitivamente.
-- ================================================================

CREATE TABLE IF NOT EXISTS tarjeta (
    numero      VARCHAR(20) NOT NULL,
    fecha_exp   VARCHAR(10) NOT NULL,
    estado      VARCHAR(10) NOT NULL DEFAULT 'ACTIVA',
    titular_id  VARCHAR(50) NOT NULL,

    CONSTRAINT pk_tarjeta
        PRIMARY KEY (numero),

    CONSTRAINT chk_tarjeta_estado
        CHECK (estado IN ('ACTIVA', 'BLOQUEADA', 'CANCELADA')),

    CONSTRAINT fk_tarjeta_titular
        FOREIGN KEY (titular_id)
        REFERENCES titular (id)
        ON UPDATE CASCADE
        ON DELETE RESTRICT

) ENGINE = InnoDB;


-- ================================================================
-- 4. TABLA: tarjeta_debito
-- Almacena el atributo propio de Debito: saldo.
--
-- numero es simultaneamente:
--   - Clave primaria de tarjeta_debito.
--   - Clave foranea hacia tarjeta.numero.
-- ================================================================

CREATE TABLE IF NOT EXISTS tarjeta_debito (
    numero  VARCHAR(20) NOT NULL,
    saldo   DOUBLE NOT NULL DEFAULT 0.0,

    CONSTRAINT pk_tarjeta_debito
        PRIMARY KEY (numero),

    CONSTRAINT fk_debito_tarjeta
        FOREIGN KEY (numero)
        REFERENCES tarjeta (numero)
        ON UPDATE CASCADE
        ON DELETE CASCADE

) ENGINE = InnoDB;


-- ================================================================
-- 5. TABLA: tarjeta_credito
-- Almacena el atributo propio de Credito: limite.
--
-- numero es simultaneamente:
--   - Clave primaria de tarjeta_credito.
--   - Clave foranea hacia tarjeta.numero.
-- ================================================================

CREATE TABLE IF NOT EXISTS tarjeta_credito (
    numero  VARCHAR(20) NOT NULL,
    limite  DOUBLE NOT NULL DEFAULT 0.0,

    CONSTRAINT pk_tarjeta_credito
        PRIMARY KEY (numero),

    CONSTRAINT fk_credito_tarjeta
        FOREIGN KEY (numero)
        REFERENCES tarjeta (numero)
        ON UPDATE CASCADE
        ON DELETE CASCADE

) ENGINE = InnoDB;


-- ================================================================
-- 6. DATOS DE PRUEBA: TITULARES
-- ================================================================

INSERT INTO titular (id, nombre) VALUES
    ('T001', 'Juan Soto'),
    ('T002', 'Maria Lopez')
ON DUPLICATE KEY UPDATE
    nombre = VALUES(nombre);


-- ================================================================
-- 7. DATOS DE PRUEBA: TARJETAS
-- ================================================================

INSERT INTO tarjeta (numero, fecha_exp, estado, titular_id) VALUES
    ('4111111111111111', '12/2027', 'ACTIVA',    'T001'),
    ('5500005555555559', '06/2028', 'ACTIVA',    'T001'),
    ('4000056655665556', '09/2025', 'BLOQUEADA', 'T002'),
    ('5105105105105100', '03/2027', 'CANCELADA', 'T002')
ON DUPLICATE KEY UPDATE
    fecha_exp  = VALUES(fecha_exp),
    estado     = VALUES(estado),
    titular_id = VALUES(titular_id);


-- ================================================================
-- 8. DATOS DE PRUEBA: TARJETAS DE DEBITO
-- ================================================================

INSERT INTO tarjeta_debito (numero, saldo) VALUES
    ('4111111111111111', 1500000.00),
    ('4000056655665556', 800000.00)
ON DUPLICATE KEY UPDATE
    saldo = VALUES(saldo);


-- ================================================================
-- 9. DATOS DE PRUEBA: TARJETAS DE CREDITO
-- ================================================================

INSERT INTO tarjeta_credito (numero, limite) VALUES
    ('5500005555555559', 5000000.00),
    ('5105105105105100', 2000000.00)
ON DUPLICATE KEY UPDATE
    limite = VALUES(limite);


-- ================================================================
-- 10. VERIFICACION DE LA INSTALACION
-- ================================================================

-- Consultar titulares y tarjetas con su estado.
SELECT
    t.numero,
    t.fecha_exp,
    t.estado,
    ti.id AS titular_id,
    ti.nombre AS titular
FROM tarjeta t
INNER JOIN titular ti
    ON t.titular_id = ti.id
ORDER BY t.numero;


-- Consultar tarjetas de debito.
SELECT
    t.numero,
    t.estado,
    d.saldo,
    ti.nombre AS titular
FROM tarjeta t
INNER JOIN tarjeta_debito d
    ON t.numero = d.numero
INNER JOIN titular ti
    ON t.titular_id = ti.id;


-- Consultar tarjetas de credito.
SELECT
    t.numero,
    t.estado,
    c.limite,
    ti.nombre AS titular
FROM tarjeta t
INNER JOIN tarjeta_credito c
    ON t.numero = c.numero
INNER JOIN titular ti
    ON t.titular_id = ti.id;


-- ================================================================
-- FIN DEL SCRIPT
-- ================================================================
