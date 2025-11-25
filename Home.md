Connect App – Wiki de Historias de Usuario (Actualizado)
Descripción General
Connect es una aplicación móvil enfocada en la creación de hábitos saludables, gamificación del bienestar y conexión social a través de video. El usuario mejora su vida completando tareas diarias, gana puntos para adquirir medallas y conecta con amigos mediante Reels y Chats.

Categorías de Historias
[Autenticación y Perfil](https://www.google.com/search?q=%231-autenticaci%C3%B3n-y-perfil)

[Gestión de Hábitos (ToDo)](https://www.google.com/search?q=%232-gesti%C3%B3n-de-h%C3%A1bitos-todo)

[Gamificación y Economía (Shop)](https://www.google.com/search?q=%233-gamificaci%C3%B3n-y-econom%C3%ADa-shop)

[Social y Reels](https://www.google.com/search?q=%234-social-y-reels)

[Comunicación (Chat y IA)](https://www.google.com/search?q=%235-comunicaci%C3%B3n-chat-y-ia)

[Geolocalización (Mapa)](https://www.google.com/search?q=%236-geolocalizaci%C3%B3n-mapa)

1. Autenticación y Perfil
HU-001 – Registro e Inicio de Sesión Como nuevo usuario, quiero crear una cuenta usando mi correo y contraseña para guardar mi progreso en la nube.

Criterios de aceptación:

Registro con Email, Contraseña y Número de Teléfono.

Inicio de sesión seguro mediante Supabase Auth.

Redirección automática a la pantalla de bienvenida si no hay sesión activa.

HU-002 – Gestión de Perfil y Avatar Como usuario, quiero editar mi foto de perfil y nombre de usuario para que mis amigos me reconozcan.

Criterios de aceptación:

Opción para tomar una foto (Cámara) o subirla desde la Galería.

Edición de nombre de usuario y teléfono.

Visualización de estadísticas personales (Puntos disponibles, Hábitos completados hoy).

2. Gestión de Hábitos (ToDo)
HU-010 – Selección de Hábitos (Habit Store) Como usuario, quiero explorar un catálogo de hábitos saludables (Salud, Estudio, Mentalidad) para agregarlos a mi lista diaria.

Criterios de aceptación:

Visualización de tarjetas de hábitos recomendados ("Seed").

Filtrado de hábitos que ya tengo agregados para no duplicar.

Botón "Add" que mueve el hábito a mi lista personal "My Habits".

HU-011 – Gestión Diaria de Hábitos Como usuario, quiero marcar hábitos como completados o eliminarlos si ya no me interesan.

Criterios de aceptación:

Completar: Mueve la tarea al historial y otorga los puntos correspondientes.

Eliminar (Drop): Elimina la tarea de mi lista y la devuelve al catálogo de recomendaciones.

Barra de Progreso: Visualización dinámica que se llena al completar 3 hábitos diarios (meta).

3. Gamificación y Economía (Shop)
HU-020 – Economía de Puntos Como usuario, quiero acumular puntos al completar tareas y gastarlos en recompensas para sentir progreso.

Criterios de aceptación:

Cálculo de Puntos Disponibles = (Total Ganado - Total Gastado).

Visualización clara del saldo en el Perfil y en la Tienda.

HU-021 – Tienda de Medallas (Badges) Como usuario, quiero usar mis puntos para comprar medallas exclusivas que decoren mi perfil.

Criterios de aceptación:

Catálogo de medallas con precios y rarezas (Común, Rara, Épica, Legendaria).

Validación de saldo insuficiente antes de comprar.

Las medallas compradas aparecen en la sección "My Collection" del perfil.

4. Social y Reels
HU-030 – Feed de Reels Como usuario, quiero ver un feed de videos verticales subidos por la comunidad para entretenerme y motivarme.

Criterios de aceptación:

Scroll vertical infinito de videos.

Reproducción automática con opción de Play/Pause al tocar.

Botón de Mute/Unmute.

HU-031 – Creación de Contenido Como usuario, quiero subir mis propios videos para compartir mis logros.

Criterios de aceptación:

Opción para grabar video (Cámara) o seleccionar de Galería.

Modal de "Nueva Publicación" para añadir una descripción antes de subir.

Carga del video al Storage y actualización del feed en tiempo real.

HU-032 – Sistema de Amistad (Follow Mutuo) Como usuario, quiero seguir a otros y gestionar mis solicitudes de amistad para conectar con gente.

Criterios de aceptación:

Botón "Follow" en los Reels.

Solicitudes: Ver lista de usuarios que me siguen pero yo no sigo.

Amigos: Se considera "Amigo" solo si ambos usuarios se siguen mutuamente.

Opción para aceptar solicitudes o eliminar amigos.

HU-033 – Ver Perfil de Amigo Como usuario, quiero visitar el perfil de otra persona para ver sus logros y si tenemos amigos en común.

Criterios de aceptación:

Visualización de sus medallas y estadísticas.

Contador de "Amigos en común" (Mutual Friends).

5. Comunicación (Chat y IA)
HU-040 – Chat con Amigos (Próximamente) Como usuario, quiero chatear en tiempo real solo con las personas que son mis amigos confirmados.

Criterios de aceptación:

Lista de chats activos.

Restricción: Solo se puede iniciar chat si existe seguimiento mutuo.

Envío de mensajes de texto.

HU-041 – Asistente de IA (Chatbot) Como usuario, quiero conversar con un asistente de IA para recibir consejos sobre hábitos y bienestar.

Criterios de aceptación:

Interfaz de chat dedicada.

Respuestas generadas basadas en contexto de bienestar.

Acceso rápido desde el Home.

6. Geolocalización (Mapa)
HU-050 – Mapa de Amigos (Próximamente) Como usuario, quiero ver la ubicación de mis amigos en un mapa para saber quién está cerca.

Criterios de aceptación:

Mapa interactivo (Google Maps / Mapbox).

Marcadores con la foto de perfil de los amigos.

Opción de privacidad para ocultar mi ubicación.