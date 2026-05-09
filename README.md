# Navegación Flutter - Demo

Aplicación móvil desarrollada en Flutter que demuestra navegación entre pantallas con persistencia de datos por cuenta de usuario.

## Pantallas

| Pantalla | Descripción |
|---|---|
| **Login** | Ingreso con email y contraseña. Primera vez crea la cuenta automáticamente. |
| **Menú** | Pantalla principal con Drawer lateral de navegación. |
| **Registrar Producto** | Formulario de 5 campos para crear un producto (CREATE). |
| **Listado de Productos** | ListView con opciones de ver detalle, editar y eliminar (READ/UPDATE/DELETE). |
| **Perfil** | Muestra datos del usuario como Labels. Permite editar nombres, apellidos, fecha de nacimiento y correo. |
| **Logout** | Cierra sesión y regresa al Login via Navigator. |

## Características

- Navegación con `Navigator` (push, pushReplacement, pushAndRemoveUntil)
- Persistencia local con `shared_preferences`: los datos se mantienen al cerrar y reabrir la app
- Multi-cuenta: cada email tiene sus propios productos y perfil
- Validación de contraseña por cuenta en logins posteriores

## Tecnologías

- Flutter + Dart
- `shared_preferences: ^2.3.0`
- Material Design 3

## Estructura

Todo el código reside en un único archivo:

```
lib/
└── main.dart   ← modelos, estado global y todas las pantallas
```

## Cómo correr

```bash
flutter pub get
flutter run
```

## Autor

Juan Aguirre — TECSUP, Aplicaciones Móviles Multiplataforma, Semana 8
