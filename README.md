# 🍺 C.Y.O Distribuciones - Sistema Web de Gestión de Inventario

## Descripción del Proyecto

C.Y.O Distribuciones es una empresa dedicada al almacenamiento y venta de cervezas, atendiendo pedidos de bares, restaurantes, tiendas y clientes particulares. Actualmente, la empresa gestiona sus inventarios de forma manual con Excel y utiliza un sistema POS (Etic Pos) para la facturación, mientras que el control de pagos y pedidos pendientes se realiza en cuaderno.

El nombre C.Y.O corresponde a las iniciales de tres hermanos, elegidos por uno de ellos como identidad de la empresa.

**Dirección:** Calle 68 Sur #77N-13 Bosa San Pablo

---

## Problemática

La distribuidora presenta desorganización en los procesos de ventas y atención al cliente, causando demoras y baja eficiencia. El manejo manual del inventario genera errores y dificultades en el control del stock y la administración de la información.

---

## Solución Propuesta

Desarrollo de un sistema web que automatice:
- Gestión de inventario y productos
- Procesos de ventas y pedidos
- Atención al cliente
- Control administrativo

---

## Objetivos

**Objetivo General**
Desarrollar un sistema web para gestionar ventas, inventario y clientes del negocio C.Y.O DISTRIBUCIONES, automatizando los procesos comerciales y logísticos mediante una plataforma segura y centralizada.

**Objetivos Específicos**
- Catálogo de productos: visualizar, agregar, editar y eliminar productos con nombre, precio, categoría y disponibilidad
- Perfil de usuario: registro, inicio de sesión y gestión de información personal
- Zona de administración: panel para administrar inventario, pedidos, clientes y funcionamiento general
- Sistema de pedidos: seleccionar productos, agregar al carrito y confirmar pedidos

---

---

## Tecnologías

| Componente | Tecnología |
|------------|------------|
| Frontend | HTML, CSS, JavaScript, React |
| Backend | Node.js |
| Base de Datos | MySQL |
| Sistema Operativo | Linux |
| Servidor | Apache |
| Cloud | Google Cloud |
| Control de Versiones | Git y GitHub |

---

## Alcance

**Incluye:**
- Registro e inicio de sesión de usuarios
- Filtro de identificación de mayoría de edad
- Catálogo de productos
- Perfil de cliente
- Zona administrativa
- Canales de comunicación

**No incluye:**
- Métodos de pago

---

## Levantamiento de Información

### Encuesta a Clientes (12 preguntas)

**Resultados principales:**
- 60% compra por cercanía al lugar
- 60% valora el precio como factor principal
- 60% prefiere realizar pedidos por aplicación móvil
- 40% compra todos los días
- 40% prefiere la marca Poker
- Las presentaciones más compradas: botella y six pack (40% cada una)

### Entrevista a Clientes Frecuentes

**Conclusiones:**
- Catálogo organizado por categorías (marcas, tamaños, tipo)
- Dos modalidades de entrega: recogida en punto físico y cálculo por zona
- Canal directo de comunicación (WhatsApp o Chatbot)
- Perfil de cliente con historial de compras
- Verificación de mayoría de edad
- Facturación automática en PDF
- Calificación del servicio post-compra

---

## Requerimientos

### Funcionales (34)
- Gestión completa de usuarios (registro, edición, eliminación, roles)
- Inicio de sesión seguro
- CRUD de productos y categorías
- Consulta de stock en tiempo real
- Registro de ventas con actualización automática de inventario
- Generación de reportes de ventas e inventario
- Identificación de productos con bajo stock
- Historial de ventas y movimientos
- Estadísticas de ventas e inventario

### No Funcionales
- Cifrado de contraseñas
- Registro de auditoría para cambios importantes
- Restricción de eliminaciones a usuarios con permisos
- Validación de datos en formularios
- Generación de facturas en PDF
- Actualización de stock en tiempo real sin inconsistencias

---

## Base de Datos

### Diagrama ER
[Ver diagrama en LucidChart](https://lucid.app/lucidchart/0c5b889a-d9bd-44b2-9be5-1f4d0e780430/edit?page=0_0&invitationId=inv_cae7cf39-9140-4a89-9a65-eca74367306f#)

### Tablas Principales
- **Cliente**: número_documento, nombre_completo, teléfono, dirección, correo
- **Pedido**: número_orden, fecha, número_documento (FK)
- **Producto**: código_producto, nombre, marca, tipo, contenido_ml, precio, cantidad_disponible
- **Proveedor**: Id_Proveedor, nombre_proveedor, teléfono, dirección, correo
- **Detalle_Pedido**: número_orden (FK), código_producto (FK), cantidad

---

## Estado del Proyecto

- ✅ Levantamiento de información
- ✅ Análisis de requerimientos
- ✅ Diseño de base de datos
- ✅ Mockups y prototipos
- ✅ Diagramas de casos de uso y BPMN
- ✅ Selección de plataforma tecnológica
- ⏳ Desarrollo del código fuente (En progreso)
- ⏳ Pruebas y despliegue (Próximamente)

---

**C.Y.O Distribuciones**
Calle 68 Sur #77N-13 Bosa San Pablo
