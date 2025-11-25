1. Visión General

El backend de Connect está construido sobre Supabase y se sostiene en tres componentes principales:

1.1 Autenticación

Gestiona la identidad del usuario, inicio de sesión, registros y sesiones activas.

1.2 Base de Datos Relacional

Modelo estructurado en tablas totalmente integradas entre sí para representar hábitos, progreso, gamificación y actividad social.

1.3 Storage (Almacenamiento)

Se encarga del alojamiento seguro y eficiente de archivos multimedia como imágenes y videos.

2. Modelado de Datos (Tablas)

La estructura de datos sigue un enfoque relacional que conecta las acciones del usuario con hábitos, recompensas y contenido social.

2.1 Módulo de Usuarios (Identidad)
Tabla: profiles

Contiene la información pública del usuario.

Se crea automáticamente al registrarse mediante un trigger.

Actúa como el perfil visible dentro de la comunidad.

Campos principales:

Nombre de usuario

Foto de perfil (avatar)

Número de teléfono

2.2 Módulo de Hábitos (Core Loop)
Tabla: habits_catalog

Catálogo maestro de hábitos sugeridos.

Contenido estático administrado por el sistema.

Campos: título, descripción, categoría, icono y puntos otorgados.

Es de solo lectura para los usuarios.

Tabla: user_tasks

Representa las tareas activas del usuario.

Relaciona un usuario con un hábito específico.

Registra el estado (pendiente/completado).

Guarda la fecha de realización.

Permite conocer los hábitos actuales de cada usuario.

2.3 Módulo de Gamificación (Economía)
Tabla: badges_catalog

Catálogo de medallas disponibles para compra.

Incluye precio en puntos, rareza y estilo visual.

Define los objetos disponibles en la tienda.

Tabla: user_badges

Registro de medallas adquiridas por cada usuario.

Vincula usuario ↔ medalla.

Se utiliza para calcular puntos gastados.

Permite mostrar la colección personal.

2.4 Módulo Social (Contenido y Conexiones)
Tabla: reels

Almacena videos publicados por los usuarios.

Guarda la referencia al archivo de video en Storage.

Incluye la descripción y el ID del autor.

Servido públicamente.

Tabla: comments

Interacciones dentro de los videos.

Asocia un comentario con un usuario y un reel.

Base del sistema de comunicación asincrónica.

Tabla: follows

Mapa de relaciones entre usuarios.

Estructura:

follower_id (quién sigue)

following_id (a quién sigue)

Amistad = seguimiento mutuo (no existe tabla de “amigos”).

3. Almacenamiento Multimedia (Storage)

El sistema utiliza buckets (contenedores) configurados para lecturas públicas eficientes y escrituras seguras.

3.1 Bucket: avatars

Contiene fotos de perfil.

Lectura pública.

Solo el propietario puede subir o reemplazar su imagen.

3.2 Bucket: reels

Alojamiento de videos en formato .mp4.

Optimización para archivos grandes (hasta 100 MB).

Lectura pública, escritura solo para usuarios autenticados.

4. Seguridad y Automatización
4.1 Row Level Security (RLS)

Supabase implementa un modelo de seguridad basado en “cero confianza”.
Reglas principales:

Lectura Pública:
Catálogos (hábitos/medallas) y contenido social (reels/comentarios) son accesibles a todos.

Privacidad del Usuario:
Las tareas del módulo de hábitos son privadas para cada usuario.

Propiedad de Datos:
Cada usuario solo puede editar o eliminar elementos que le pertenecen:

Su perfil

Sus comentarios

Sus videos

Sus tareas

4.2 Automatización (Triggers)

El sistema utiliza triggers para asegurar integridad y consistencia.

Trigger: Creación automática de perfil

Cuando un usuario se registra en Supabase Auth:

Se detecta el nuevo registro.

Se crea automáticamente una fila correspondiente en la tabla profiles.

Garantiza que nunca exista un usuario sin perfil.