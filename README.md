# Sistema de Inventario con Oracle

Proyecto académico desarrollado utilizando **Oracle SQL Developer**, enfocado en la gestión de inventario mediante el uso de **tablas relacionales, restricciones de integridad, triggers y control de existencias**.

El sistema simula el funcionamiento básico de un inventario en una bodega, permitiendo registrar **ingresos de productos, salidas de mercadería, reversiones de despacho y control de existencias**. La lógica principal se implementa directamente en la base de datos mediante triggers que actualizan automáticamente las cantidades disponibles.

Este proyecto fue desarrollado como práctica académica para reforzar conceptos relacionados con **modelado de bases de datos, integridad referencial y automatización de procesos dentro del motor de base de datos**.

---

# Objetivo del Proyecto

Implementar un sistema básico de control de inventario que permita:

- Registrar bodegas.
- Controlar el ingreso de productos.
- Registrar salidas de productos.
- Gestionar existencias disponibles por bodega.
- Permitir reversiones de despacho de mercadería.
- Validar disponibilidad de productos.
- Generar registros de auditoría mediante tablas de bitácora.

El objetivo principal es aplicar **buenas prácticas de diseño de bases de datos** y **automatización de procesos dentro del motor de base de datos**.

---

# Estructura General del Sistema

El sistema está compuesto por varias tablas relacionadas que permiten representar las operaciones principales del inventario.

## Tablas principales

- `bodegas`
- `productos`
- `existencias`
- `ingreso_productos`
- `detalle_ingreso`
- `salida_productos`
- `detalle_salida`
- `reversiones_despacho`

Estas tablas permiten registrar las operaciones principales de movimiento de inventario dentro del sistema.

---

# Tablas de Bitácora

Para llevar un control de auditoría sobre los cambios en el inventario se implementaron tablas de registro o bitácoras.

Las tablas utilizadas para este propósito son:

- `existencias_bitacora`
- `ingreso_productos_bitacora`
- `salida_productos_bitacora`

Estas tablas permiten almacenar información histórica sobre cambios realizados en el sistema, como modificaciones en cantidades de productos o movimientos registrados.

---

# Automatización mediante Triggers

El sistema utiliza **triggers en Oracle** para automatizar la actualización de existencias cuando ocurren operaciones de ingreso, salida o reversión de productos.

Los triggers permiten:

### Incrementar existencias
Cuando se registra un **ingreso de productos**, el sistema aumenta automáticamente la cantidad disponible del producto en la bodega correspondiente.

### Disminuir existencias
Cuando se registra una **salida de productos**, el sistema reduce automáticamente la cantidad disponible del inventario.

### Reversión de despacho
En caso de una **reversión de salida**, el sistema restablece las existencias previamente descontadas.

Esto permite mantener la **consistencia del inventario sin depender de lógica externa en aplicaciones**.

---

# Flujo Básico del Inventario

El sistema sigue el siguiente flujo de operaciones:

1. Se registra una **bodega**.
2. Se registran **existencias iniciales de productos**.
3. Se registran **ingresos de productos** a la bodega.
4. Se registran **salidas de productos**.
5. El sistema **actualiza automáticamente las existencias mediante triggers**.
6. Si es necesario, se puede registrar una **reversión de despacho**.

---

# Tecnologías Utilizadas

- **Oracle Database**
- **Oracle SQL Developer**
- **SQL**
- **Triggers**
- **Constraints**
- **Integridad referencial**

---

# Propósito Académico

Este proyecto fue desarrollado como ejercicio académico para fortalecer conocimientos en:

- Diseño de bases de datos relacionales
- Integridad referencial
- Automatización con triggers
- Gestión de inventarios a nivel de base de datos
- Buenas prácticas en modelado de datos


---

# Autor

**Pablo Jacob**  
Estudiante de **Ingeniería en Sistemas de Información y Ciencias de la Computación**.