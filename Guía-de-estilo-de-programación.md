#  Guía de Estilo de Programación

Esta guía define las convenciones y buenas prácticas que todo el equipo debe
seguir en el proyecto **Chocolate**.

---

## 1. Estructura y Organización

- Mantener apps separadas por dominio: `users`, `products`, `orders`, `cart`.
- Evitar mezclar lógica de negocio en las vistas; usar servicios o helpers.
- Las rutas se definen por app y se incluyen en el `urls.py` principal.
```python
# urls.py principal
from django.urls import path, include

urlpatterns = [
    path('api/products/', include('products.urls')),
    path('api/orders/',   include('orders.urls')),
    path('api/users/',    include('users.urls')),
]
```

---

## 2. Convenciones de Nombres

| Tipo | Convención | Ejemplo |
|---|---|---|
| Clases | `PascalCase` | `ProductView`, `OrderService` |
| Funciones y variables | `snake_case` | `create_order`, `total_price` |
| Archivos de templates | `snake_case.html` | `product_detail.html` |
| Componentes React | `PascalCase.jsx` | `ProductCard.jsx` |
| Variables JS/React | `camelCase` | `cartItems`, `totalPrice` |

---

## 3. Formato del Código

- **Indentación:** 4 espacios (Python) / 2 espacios (JS/JSX).
- **Longitud máxima de línea:** 88 caracteres.
- **Una responsabilidad por función** — ideal menos de 40 líneas.
- Usar `black` para formatear Python automáticamente.
- Usar `prettier` para formatear JS/JSX automáticamente.


```

---

## 4. Tipado y Contratos

- Agregar **type hints** en funciones de servicio y utilidades.
- Definir **docstrings** en funciones no triviales.
- Validar entradas del usuario antes de procesar datos.


---

## 5. Base de Datos y Modelos

- Nombrar campos de forma explícita y semántica.
- Nunca eliminar datos críticos sin estrategia de respaldo.
- Todo cambio de modelo debe generar su migración correspondiente.
```bash
# Después de modificar un modelo, siempre ejecutar:
python manage.py makemigrations
python manage.py migrate
```

---

## 6. Pruebas

- Toda lógica de negocio nueva debe incluir tests.
- Casos mínimos por función: camino feliz, errores esperados y validaciones.

---

## 7. Flujo de Trabajo con Git

- Commits pequeños y enfocados en un solo cambio.
- Mensaje de commit en español, claro y descriptivo.
- Pull request con descripción de qué cambia y por qué.
- No aprobar cambios que violen esta guía.
```bash

#  Ejemplos de commits correctos
git commit -m "Agrega modelo de Carrito con relación a Usuario"
git commit -m "Corrige validación de stock en vista de pedidos"

#  Incorrecto
git commit -m "fix"git commit -m "cambios"
```