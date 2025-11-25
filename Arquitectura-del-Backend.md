(Supabase)
1. Visión General
El backend de Connect opera sobre Supabase, utilizando tres pilares fundamentales:

Autenticación: Gestión de identidad de usuarios.

Base de Datos Relacional: Almacenamiento de toda la información de negocio.

Storage (Almacenamiento): Alojamiento de archivos multimedia (imágenes y videos).

2. Modelado de Datos (Tablas)
El sistema está diseñado bajo un esquema relacional que conecta la actividad del usuario con elementos de gamificación y contenido social.

👤 Módulo de Usuarios (Identidad)
Tabla profiles (Perfiles Públicos):

Actúa como el "espejo público" de la cuenta de usuario.

Se genera automáticamente cuando un usuario se registra.

Almacena datos visibles para la comunidad: Nombre de usuario, Foto de perfil (Avatar) y Número de teléfono.

✅ Módulo de Hábitos (Core Loop)
Tabla habits_catalog (Catálogo Maestro):

Es la "biblioteca" de hábitos sugeridos por la IA.

Contiene la información estática: Título, Descripción, Categoría (Salud, Estudio, etc.), Icono y Puntos que otorga.

Es de solo lectura para los usuarios.

Tabla user_tasks (Tareas Activas):

Representa la relación entre un Usuario y un Hábito.

Rastrea el estado de la tarea (Pendiente o Completada) y la fecha en que se realizó.

Permite saber qué hábitos está trabajando cada usuario individualmente.

🏆 Módulo de Gamificación (Economía)
Tabla badges_catalog (Tienda de Medallas):

Inventario de premios disponibles para comprar.

Define el precio en puntos, la rareza (Común, Épica, Legendaria) y el color visual.

Tabla user_badges (Inventario del Usuario):

Registro de compras. Vincula a un Usuario con una Medalla.

Sirve para calcular los puntos gastados y mostrar la colección en el perfil.

🎥 Módulo Social (Contenido y Conexiones)
Tabla reels (Videos):

Contenido generado por el usuario.

Almacena la referencia al archivo de video, la descripción y el autor.

Tabla comments (Interacciones):

Vincula un Usuario con un Reel.

Permite la comunicación asíncrona en los videos.

Tabla follows (Grafo Social):

Define las relaciones entre usuarios.

Estructura: "Seguidor" (Quién sigue) -> "Seguido" (A quién siguen).

Lógica de Amistad: El sistema no tiene una tabla de "Amigos". La amistad se calcula verificando si existe un seguimiento mutuo (bidireccional) en esta tabla.

3. Almacenamiento Multimedia (Storage)
El sistema utiliza "Buckets" (contenedores) públicos para servir contenido multimedia de manera eficiente.

📸 Bucket avatars
Uso: Almacena las fotos de perfil de los usuarios.

Política: Cualquiera puede ver las fotos, pero solo el dueño de la cuenta puede subir o reemplazar su propia foto.

🎬 Bucket reels
Uso: Almacena los archivos de video (.mp4) subidos al feed.

Configuración: Optimizado para archivos de mayor tamaño (hasta 100MB).

Política: Lectura pública global. Escritura restringida a usuarios autenticados.

4. Seguridad y Automatización
Row Level Security (RLS)
El sistema aplica un modelo de seguridad de "Cero Confianza" a nivel de base de datos:

Lectura Pública: Tablas como catálogos (hábitos/medallas) y contenido (reels/comentarios) son legibles por todos.

Privacidad de Usuario: Las tareas pendientes de un usuario son privadas.

Propiedad de Datos: Un usuario solo puede editar o borrar registros que le pertenezcan (sus propios comentarios, sus propios videos, su propio perfil).

Automatización (Triggers)
Creación de Perfil: Existe un disparador automático que, al momento de registrarse un nuevo usuario en el sistema de Autenticación, crea inmediatamente su fila correspondiente en la tabla profiles, garantizando que nunca exista un usuario sin perfil asociado.