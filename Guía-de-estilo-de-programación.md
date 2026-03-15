# Guia de estilo de programacion

Esta guia define reglas manuales para proyecto del equipo.

## 1. Estructura y organizacion
- Mantener apps separadas por dominio (ejemplo: users, products, orders).
- Evitar mezclar logica de negocio en vistas; usar servicios o helpers.
- Mantener rutas por app y luego incluirlas en urls del proyecto.

## 2. Nombres
- Clases en PascalCase: ProductView, OrderService.
- Funciones y variables en snake_case: create_order, total_price.
- Archivos de templates en snake_case y con extension .html.

## 3. Formato del codigo
- Indentacion de 4 espacios.
- Maximo recomendado: 88 caracteres por linea.
- Una responsabilidad principal por funcion.
- Evitar funciones demasiado largas (ideal menor a 40 lineas).

## 4. Tipado y contratos
- Agregar type hints en funciones de servicio y utilidades.
- Definir docstrings en funciones no triviales.
- Validar entradas de usuario antes de procesar datos.

## 5. Base de datos y modelos
- Nombrar campos de forma explicita y semantica.
- Nunca borrar datos criticos sin estrategia de respaldo.
- Cada cambio de modelo debe generar migracion.

## 6. Pruebas
- Toda logica de negocio nueva debe incluir tests.
- Casos minimos: camino feliz, errores esperados y validaciones.

## 7. Flujo de trabajo
- Commits pequeños y enfocados.
- Pull request con descripcion de que cambia y por que.
- No aprobar cambios que violen esta guia.
