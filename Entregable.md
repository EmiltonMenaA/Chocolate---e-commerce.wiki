#  Entregable

---

##  Logo del Equipo



<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/3b8bcc27-dfd0-4dbb-8216-1eac416919fc" />


---



## 2. Modelo verbal definitivo 

#  Chocolate — E-commerce de Skincare

**Chocolate** es una plataforma de comercio electrónico especializada en productos de
cuidado de la piel (*skincare*). Conecta a clientes que buscan productos de belleza con
tiendas vendedoras a través de una interfaz moderna, flujos de compra guiados y un panel
de gestión exclusivo para vendedores. Está construida como una aplicación full stack con
frontend en React + TypeScript y un backend en Django REST Framework, comunicados
mediante una API REST con autenticación JWT y desplegables con Docker.

---

## Descripción general del proyecto

| Aspecto | Descripción |
|---|---|
| **¿En qué consiste?** | Plataforma web de e-commerce enfocada en skincare que permite a clientes descubrir y comprar productos, y a tiendas gestionar su catálogo desde un panel dedicado. Incluye autenticación por roles (cliente, tienda, admin), carrito de compras persistente, flujo completo de checkout, historial de pedidos, un skin quiz de recomendación personalizada y un localizador de boutiques físicas. |
| **Alcance — qué incluye** |  Registro e inicio de sesión separado para clientes y tiendas ·  Catálogo público de productos con filtros por categoría y marca ·  Detalle de producto con imagen y stock ·  Carrito de compras con cálculo de subtotales ·  Flujo de checkout y método de pago ·  Dashboard del cliente con historial de pedidos reales ·  Panel de vendedor con CRUD completo de productos ·  Subida de imágenes de producto ·  Skin quiz de recomendación ·  Localizador de boutiques (Find Boutique) ·  Infraestructura Docker Compose lista para desarrollo |
| **Alcance — qué NO incluye** |  Pasarela de pagos real integrada (el flujo es simulado) ·  Módulo de reseñas y calificaciones de productos ·  Sistema de logística y seguimiento de envíos ·  Notificaciones por correo electrónico ·  App móvil nativa |
| **Actores involucrados** | **Cliente:** explora el catálogo, agrega al carrito, realiza pedidos y consulta su historial desde su dashboard personal. **Tienda (vendedor):** gestiona su propio inventario de productos (crear, editar, activar/desactivar, eliminar) desde un panel exclusivo con sidebar. **Administrador:** acceso total al sistema, puede gestionar productos de cualquier tienda. **Sistema:** API REST en Django, base de datos PostgreSQL 16, autenticación JWT, almacenamiento de imágenes en backend. |
| **Beneficio de la propuesta** | Chocolate centraliza la oferta de skincare en un solo marketplace especializado, eliminando la fragmentación de canales de venta. Para el cliente, ofrece una experiencia de compra guiada con recomendaciones personalizadas (skin quiz) y trazabilidad de pedidos. Para la tienda, elimina la barrera técnica de tener una tienda en línea propia al proveer un panel de gestión listo para usar. El valor diferencial está en la especialización en skincare, la separación clara de roles y una arquitectura moderna escalable. |
---


## 3. Diagrama de clases y diagrama de flujo 

<img width="7028" height="5533" alt="beauty" src="https://github.com/user-attachments/assets/d59422a5-8fd8-4768-9188-065755a61a69" />


## 4. Diagrama de arquitectura 