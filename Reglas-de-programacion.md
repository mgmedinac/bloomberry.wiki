#Reglas de programación: 

##  Reglas para rutas
Toda ruta debe estar asociada a una vista (View).
No se permiten rutas huérfanas.

## Reglas para vistas
Toda vista debe extender de base.html.
No repetir código, usar include en templates cuando sea necesario.
La vista debe ser simple: la lógica va en models o en helpers.

##Reglas para modelos
Cada modelo debe tener un método __str__.
Usar makemigrations y migrate después de cada cambio.

## Reglas para controladores (views.py)
Una vista = una responsabilidad.
No meter lógica complicada en la vista → usar helpers.

## Reglas para helpers
Los helpers son funciones auxiliares que apoyan a las vistas.
Sirven para cálculos, validaciones o transformaciones de datos.
Deben ir en un archivo helpers.py dentro de la app.

 ##Reglas para templates
Todos los templates deben ser .html.
Seguir los colores definidos de Bloom Berry.
Usar bloques ({% block content %}) en lugar de repetir HTML.