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

```mermaid
erDiagram
  User {
    UUID id PK
    Email email
    Hash password
    datetime date_joined
  }
  Perfil {
    UUID id PK
    OneToOne user FK
    str nombre
    str telefono
    str direccion
  }
  Carrito {
    UUID id PK
    Decimal precioTotal
  }
  ItemCarrito {
    int id PK
    int cantidad
    Decimal subtotal
  }
  Wishlist {
    UUID id PK
  }
  Producto {
    UUID id PK
    str nombre
    str descripcion
    Decimal precio
    int stock
    str marca
    str imagen
    bool activo
  }
  Pedido {
    UUID id PK
    datetime fecha
    Decimal total
    Enum estado
  }
  Pago {
    UUID id PK
    Decimal monto
    datetime fecha
    str transactionId
    Enum metodo
    Enum estado
  }
  Envio {
    UUID id PK
    str direccionEntrega
    Date fechaEntrega
    str numeroGuia
    Enum estado
  }
  DetallePedido {
    int id PK
    int cantidad
    Decimal precioUnitario
    Decimal subtotal
  }
  Resena {
    UUID id PK
    int calificacion
    str comentario
    datetime fecha
  }

  User ||--|| Perfil : tiene
  Perfil ||--|| Carrito : tiene
  Perfil ||--o{ Pedido : realiza
  Carrito ||--o{ ItemCarrito : contiene
  ItemCarrito }o--|| Producto : referencia
  Wishlist }o--o{ Producto : guarda
  Pedido ||--|| Pago : genera
  Pedido ||--|| Envio : tiene
  Pedido ||--o{ DetallePedido : contiene
  DetallePedido }o--|| Producto : referencia
  Resena }o--|| Producto : recibe
  Perfil ||--o{ Resena : escribe
```

Diagramas de flujo 

```mermaid
flowchart TD
    A([Usuario no registrado]):::gray --> B[Página de inicio]:::purple

    B --> C[Skin quiz\nRecomendación rutina]:::teal
    B --> D[Catálogo\nVer productos]:::teal
    B --> E[Tiendas\nBuscar boutique]:::teal

    D --> F[Detalle de producto\nImagen, precio, stock]:::teal
    F --> G[Carrito de compras\nSin login requerido]:::teal

    G --> H

    subgraph auth [" Requiere autenticación "]
        H[Proceder al pago\nSistema pide iniciar sesión]:::amber
    end

    H --> I[Checkout y pago\nDatos, método, confirmar]:::purple

    classDef gray  fill:#D3D1C7,stroke:#5F5E5A,color:#2C2C2A
    classDef purple fill:#EEEDFE,stroke:#534AB7,color:#26215C
    classDef teal  fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    classDef amber fill:#FAEEDA,stroke:#854F0B,color:#412402
```



```mermaid
flowchart TD
    A([Usuario registrado]):::gray --> B[Iniciar sesión\nEmail y contraseña]:::amber
    B --> C[Página de inicio\nAcceso completo]:::purple

    C --> D[Skin quiz\nRecomendación rutina]:::teal
    C --> E[Catálogo\nVer productos]:::teal
    C --> F[Tiendas\nBuscar boutique]:::teal

    E --> G[Detalle de producto\nImagen, precio, stock]:::teal
    G --> H[Carrito de compras\nAgregar o quitar items]:::teal
    H --> I[Checkout y pago\nDatos, método, confirmar]:::purple

    H --> J[Mi perfil\nDashboard personal]:::blue
    J --> K[Total gastado]:::blue
    J --> L[Historial de compras]:::blue
    J --> M[Estado del pedido]:::blue

    classDef gray   fill:#D3D1C7,stroke:#5F5E5A,color:#2C2C2A
    classDef amber  fill:#FAEEDA,stroke:#854F0B,color:#412402
    classDef purple fill:#EEEDFE,stroke:#534AB7,color:#26215C
    classDef teal   fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    classDef blue   fill:#E6F1FB,stroke:#185FA5,color:#042C53
```

```mermaid
flowchart TD
    A([Usuario registrado]):::gray --> B[Iniciar sesión\nEmail y contraseña]:::amber
    B --> C[Página de inicio\nAcceso completo]:::purple

    C --> D[Skin quiz\nRecomendación rutina]:::teal
    C --> E[Catálogo\nVer productos]:::teal
    C --> F[Tiendas\nBuscar boutique]:::teal

    E --> G[Detalle de producto\nImagen, precio, stock]:::teal
    G --> H[Carrito de compras\nAgregar o quitar items]:::teal
    H --> I[Checkout y pago\nDatos, método, confirmar]:::purple

    H --> J[Mi perfil\nDashboard personal]:::blue
    J --> K[Total gastado]:::blue
    J --> L[Historial de compras]:::blue
    J --> M[Estado del pedido]:::blue

    classDef gray   fill:#D3D1C7,stroke:#5F5E5A,color:#2C2C2A
    classDef amber  fill:#FAEEDA,stroke:#854F0B,color:#412402
    classDef purple fill:#EEEDFE,stroke:#534AB7,color:#26215C
    classDef teal   fill:#E1F5EE,stroke:#0F6E56,color:#04342C
    classDef blue   fill:#E6F1FB,stroke:#185FA5,color:#042C53
```

## 4. Diagrama de arquitectura 

<img width="1234" height="998" alt="Chocolate drawio" src="https://github.com/user-attachments/assets/4b7411d5-fa7a-4ae8-a24f-996112ad1602" />
