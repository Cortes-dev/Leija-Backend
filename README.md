# E-Commerce Backend

API REST para una plataforma de comercio electrónico, desarrollada con **Laravel 13**, **PHP** y **PostgreSQL**. Este proyecto se encarga de administrar la lógica de negocio, productos, inventario, clientes, pedidos, pagos y demás operaciones del comercio electrónico.

El backend funciona de manera independiente al frontend y proporciona los servicios necesarios mediante endpoints REST.

---

## 🚀 Tecnologías principales

| Tecnología | Uso |
|---|---|
| PHP 8.3+ | Lenguaje de programación |
| Laravel 13 | Framework backend |
| PostgreSQL | Base de datos relacional |
| Laravel Sanctum | Autenticación de API |
| Stripe | Procesamiento de pagos |
| Composer | Gestión de dependencias |
| Git / GitHub | Control de versiones |

## 🏗️ Arquitectura del proyecto

El sistema utiliza una arquitectura desacoplada:

- **Backend:** Laravel 13, encargado de la lógica de negocio y API REST.
- **Frontend:** React, encargado de la interfaz de usuario.
- **Base de datos:** PostgreSQL, encargado del almacenamiento de información.
- **Pagos:** Stripe, para procesar transacciones de forma segura.

El frontend se comunica con el backend mediante solicitudes HTTP utilizando JSON.

## 📦 Funcionalidades del sistema

### 1. Autenticación y usuarios
- Registro de usuarios.
- Inicio y cierre de sesión.
- Autenticación mediante Laravel Sanctum.
- Recuperación de contraseñas.
- Administración de perfiles.
- Roles y permisos (administrador y cliente).

### 2. Productos y categorías
- Registro, edición y eliminación de productos.
- Administración de categorías.
- Descripción y características de productos.
- Precios y descuentos.
- Imágenes de productos.
- Productos destacados.
- Control de disponibilidad.

### 3. Inventario
- Control de existencias.
- Actualización de inventario.
- Registro de movimientos de stock.
- Validación de disponibilidad antes de comprar.

### 4. Carrito de compras
- Agregar productos.
- Modificar cantidades.
- Eliminar productos.
- Consultar contenido del carrito.
- Calcular subtotal y total.

### 5. Pedidos
- Generación de pedidos.
- Historial de compras.
- Detalles de cada pedido.
- Estados de pedidos.
- Seguimiento de compras.
- Administración de pedidos desde el panel administrativo.

### 6. Sistema de pagos
Integración con **Stripe** para procesar pagos.

Funcionalidades contempladas:
- Procesamiento de pagos con tarjeta.
- Creación de sesiones de pago.
- Confirmación de pagos mediante Webhooks.
- Registro de transacciones.
- Estados de pago.
- Manejo de pagos rechazados.
- Validación de transacciones.

**Importante:** Los datos sensibles de las tarjetas no se almacenarán directamente en nuestra base de datos. El procesamiento se realizará mediante Stripe.

### 7. Envíos
- Registro de direcciones de envío.
- Administración de direcciones de clientes.
- Cálculo de costos de envío.
- Integración futura con proveedores de paquetería.
- Seguimiento de envíos.
- Estados de entrega.

### 8. Administración
- Gestión de usuarios.
- Gestión de productos y categorías.
- Control de inventario.
- Administración de pedidos.
- Consulta de pagos.
- Estadísticas generales de ventas.

---

## 🗄️ Base de datos

El proyecto utiliza PostgreSQL como sistema gestor de bases de datos.

Se contempla una estructura relacional con las siguientes entidades principales:

- users
- roles
- permissions
- products
- categories
- product_images
- inventory_movements
- carts
- cart_items
- addresses
- orders
- order_items
- payments
- shipments

Las relaciones se implementarán mediante migraciones de Laravel, utilizando claves primarias, claves foráneas, índices y restricciones para mantener la integridad de los datos.

## 🔐 Seguridad

Se contemplan las siguientes medidas:

- Autenticación mediante Laravel Sanctum.
- Validación de datos en solicitudes.
- Protección de rutas privadas.
- Autorización mediante roles y permisos.
- Protección contra solicitudes no autorizadas.
- Variables sensibles mediante archivo `.env`.
- Verificación de firmas de Webhooks de Stripe.
- Uso de HTTPS en producción.
- Protección contra asignación masiva indebida.
