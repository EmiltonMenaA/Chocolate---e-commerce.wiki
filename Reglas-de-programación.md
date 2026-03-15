# Reglas de programacion

Reglas esenciales para nuestro projecto. Estas reglas son obligatorias.

## Reglas para rutas
- Toda ruta debe estar asociada a una vista.
- No crear rutas sin nombre cuando se reutilizan en templates.
- Agrupar rutas por app y luego incluirlas en la configuracion principal.

## Reglas para vistas (controllers)
- Toda vista debe tener una sola responsabilidad principal.
- Toda respuesta de API debe tener codigo HTTP y formato consistente.

## Reglas para modelos
- Todo modelo debe tener __str__ legible.
- Los campos obligatorios deben validarse en modelo o formulario.
- Todo cambio de modelo debe ir con su migracion correspondiente.

## Reglas para templates
- Todas las plantillas deben ser archivos .html.
- Toda vista HTML debe extender un base.html comun.
- No duplicar bloques de layout entre plantillas.

## Reglas para formularios y validacion
- Ningun dato de entrada se usa sin validacion.
- Mensajes de error deben ser claros para usuario final.

## Reglas para seguridad
- No exponer claves, tokens ni credenciales en repositorio.
- Mantener DEBUG=False en produccion.
- Proteger endpoints sensibles con autenticacion y permisos.

## Reglas para pruebas
- Ningun feature de backend se da por terminado sin pruebas basicas.

## Regla de cumplimiento del equipo
Si un integrante envia un push que no cumple esta pagina o la guia de estilo, se debe rechazar el cambio y remitir al autor 

