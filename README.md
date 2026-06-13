# Navegacion - App Flutter con Drawer Navigation

Aplicacion Flutter desarrollada en TECSUP (5to ciclo - Aplicaciones Moviles Multiplataforma, Semana 8) que demuestra navegacion mediante Drawer y gestion de datos locales con `shared_preferences`.

## Funcionalidades

- **Login / Registro automatico**: ingresa con email y contrasena. Si el correo no existe, se crea la cuenta automaticamente.
- **Menu lateral (Drawer)**: navegacion principal con acceso rapido a todas las secciones.
- **Perfil de usuario**: visualizar y editar nombres, apellidos, fecha de nacimiento y correo electronico.
- **Registro de productos**: formulario para agregar productos con nombre, descripcion, precio, categoria y stock.
- **Listado de productos**: lista con tarjetas que permiten ver detalle, editar y eliminar cada producto.
- **Persistencia local**: todos los datos se guardan en el dispositivo usando `shared_preferences`.
- **Multi-cuenta**: cada email tiene sus propios productos y perfil independiente.

## Pantallas

| Pantalla | Descripcion |
|---|---|
| `LoginScreen` | Autenticacion o creacion de cuenta automatica |
| `MenuScreen` | Home con Drawer de navegacion y bienvenida |
| `ProfileScreen` | Ver y editar datos del perfil del usuario |
| `RegistrarProductoScreen` | Formulario de registro de producto (CREATE) |
| `ListadoProductosScreen` | Lista de productos con ver, editar y eliminar (READ/UPDATE/DELETE) |
| `DetalleProductoScreen` | Vista de solo lectura del producto |
| `EditarProductoScreen` | Formulario para editar un producto existente |

## Tecnologias

- **Flutter** 3.x / **Dart** 3.x
- **shared_preferences** `^2.3.0` - persistencia local en dispositivo
- **Material Design 3** - diseno visual moderno

## Estructura del proyecto

```
lib/
└── main.dart        # Modelos, estado global y todas las pantallas
```

## Instalacion y ejecucion

```bash
# Instalar dependencias
flutter pub get

# Ejecutar en el dispositivo/emulador conectado
flutter run

# Compilar APK de debug
flutter build apk --debug
```

## Requisitos

- Flutter SDK >= 3.x
- Dart SDK ^3.11.4
- Android Studio o VS Code con extension Flutter
- Dispositivo fisico o emulador Android/iOS

## Autor

Juan Aguirre - TECSUP, Aplicaciones Moviles Multiplataforma, Semana 8
