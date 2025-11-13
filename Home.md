# Connect App – Wiki de Historias de Usuario

## Descripción General

Este documento recopila las **historias de usuario** identificadas a partir del concepto general del proyecto **Connect**, una aplicación móvil que combina bienestar, desarrollo personal y conexión social gamificada.

El propósito de este repositorio es servir como base para la planificación ágil (Scrum/Kanban), priorización del backlog y diseño de experiencias centradas en el usuario (UX).

---

## Roles Principales

- **Usuario**: Persona que usa la app para mejorar su bienestar, productividad y conexión social.  
- **Administrador / Moderador**: Supervisa la comunidad, contenidos y eventos.  
- **Asistente IA**: Entidad inteligente que ofrece recomendaciones personalizadas.  
- **Creador de Contenido**: Publica reels o materiales motivacionales y educativos.

---

## Categorías de Historias

1. [Perfil y Avatar](#perfil-y-avatar)  
2. [Gamificación y Progreso](#gamificación-y-progreso)  
3. [Mapa Interactivo y Eventos](#mapa-interactivo-y-eventos)  
4. [Asistente de IA Personal](#asistente-de-ia-personal)  
5. [Módulo Social y Comunidad](#módulo-social-y-comunidad)  
6. [Reels Motivacionales y Feed IA](#reels-motivacionales-y-feed-ia)  
7. [Crecimiento Profesional](#crecimiento-profesional)  
8. [Administración y Moderación](#administración-y-moderación)

---

## 1. Perfil y Avatar

**HU-001 – Crear perfil de usuario**  
*Como nuevo usuario, quiero crear un perfil con mis datos básicos y mis metas personales para recibir recomendaciones personalizadas.*

**Criterios de aceptación**
- El usuario puede ingresar nombre, edad, género y objetivos.
- La app solicita permisos de geolocalización y notificaciones.
- Se guarda la información en la base de datos del usuario.

---

**HU-002 – Personalizar avatar**  
*Como usuario, quiero personalizar mi avatar para que refleje mi estilo y progreso dentro del juego.*

**Criterios de aceptación**
- El usuario tiene acceso a un menú de personalización.
- Puede elegir ropa, accesorios y aspecto físico del avatar.
- Los cambios se reflejan en el mapa 3D y en su perfil.

---

## 2. Gamificación y Progreso

**HU-010 – Ganar puntos por hábitos saludables**  
*Como usuario, quiero recibir puntos por realizar acciones positivas (ejercicio, descanso, alimentación) para subir de nivel.*

**Criterios de aceptación**
- Cada acción completada otorga puntos según categoría.
- El sistema muestra una barra de progreso y nivel actual.
- Los puntos acumulados se reflejan en logros e insignias.

---

**HU-011 – Evolución del avatar**  
*Como usuario, quiero que mi avatar evolucione visualmente al alcanzar metas para sentir motivación y reconocimiento.*

**Criterios de aceptación**
- Al subir de nivel, el avatar cambia de apariencia o equipo.
- Se desbloquean animaciones o efectos visuales.
- El sistema muestra un resumen del logro alcanzado.

---

## 3. Mapa Interactivo y Eventos

**HU-020 – Ver mapa 3D con entorno real**  
*Como usuario, quiero visualizar mi entorno en un mapa 3D con eventos y otros jugadores para explorar y conectar.*

**Criterios de aceptación**
- El mapa usa geolocalización para mostrar la posición actual.
- Se representan eventos, puntos de interés y otros usuarios.
- El usuario puede acercar o alejar el mapa y acceder a la ficha de un evento.

---

**HU-021 – Unirse a eventos locales**  
*Como usuario, quiero poder unirme a eventos o actividades cercanas para ganar recompensas y conocer nuevas personas.*

**Criterios de aceptación**
- El usuario puede ver lista de eventos cercanos filtrada por intereses.
- Puede registrarse con un clic y recibir recordatorios.
- Al asistir, se otorgan puntos de experiencia o insignias.

---

## 4. Asistente de IA Personal

**HU-030 – Recomendaciones inteligentes de rutina**  
*Como usuario, quiero que la IA me sugiera horarios y actividades según mis hábitos, sueño y ejercicios.*

**Criterios de aceptación**
- La IA analiza datos del usuario (registro de actividades).
- Envía notificaciones con sugerencias personalizadas.
- Ajusta las recomendaciones en tiempo real según comportamiento.

---

**HU-031 – Recomendaciones de bienestar y pausas**  
*Como usuario trabajador, quiero recibir recordatorios de pausas activas y desconexión para mejorar mi productividad y salud.*

**Criterios de aceptación**
- La IA notifica cada cierto tiempo pausas y actividades breves.
- Los recordatorios se adaptan al calendario del usuario.
- El usuario puede configurar frecuencia e intensidad.

---

## 5. Módulo Social y Comunidad

**HU-040 – Publicar estado o logros**  
*Como usuario, quiero compartir mis logros o pensamientos con la comunidad para motivar a otros.*

**Criterios de aceptación**
- Se permite texto, imagen o video breve.
- Otros usuarios pueden reaccionar o comentar.
- Los posts se muestran en un feed ordenado por relevancia.

---

**HU-041 – Chat directo entre usuarios**  
*Como usuario, quiero enviar mensajes a otros para compartir experiencias y crear conexiones.*

**Criterios de aceptación**
- Existe chat 1 a 1 y por grupos.
- Se muestra el estado de conexión (en línea / desconectado).
- Los mensajes se sincronizan en tiempo real.

---

## 6. Reels Motivacionales y Feed IA

**HU-050 – Ver reels personalizados**  
*Como usuario, quiero recibir reels de motivación y aprendizaje según mi estado de ánimo o metas actuales.*

**Criterios de aceptación**
- La IA selecciona reels según categorías de interés.
- Cada reel tiene botón de “me gusta” y opción de guardar.
- Ver o reaccionar a un reel otorga puntos.

---

**HU-051 – Crear y subir reels**  
*Como creador de contenido, quiero subir videos motivacionales para inspirar a otros y ganar visibilidad.*

**Criterios de aceptación**
- Se pueden subir videos cortos con descripción y etiquetas.
- Los videos pasan revisión antes de publicarse.
- El usuario puede ver estadísticas de vistas e interacción.

---

## 7. Crecimiento Profesional

**HU-060 – Conectar con oportunidades laborales**  
*Como usuario avanzado, quiero acceder a oportunidades laborales relacionadas con mi progreso y habilidades.*

**Criterios de aceptación**
- El sistema muestra ofertas o colaboraciones según el perfil.
- Las empresas pueden ver logros e insignias verificadas.
- Se puede postular directamente desde la app.

---

**HU-061 – Validar habilidades por logros**  
*Como usuario, quiero que mis logros y niveles representen habilidades certificables para mostrar en mi perfil profesional.*

**Criterios de aceptación**
- Cada insignia corresponde a una competencia (liderazgo, constancia, fitness, etc.).
- Se muestra en el perfil público.
- Puede descargarse un certificado o insignia digital.

---

## 8. Administración y Moderación

**HU-070 – Moderar contenido de la comunidad**  
*Como administrador, quiero revisar y aprobar publicaciones o reels para mantener un entorno saludable.*

**Criterios de aceptación**
- Los moderadores reciben alertas de contenido reportado.
- Pueden aprobar, ocultar o eliminar publicaciones.
- Se registra el historial de acciones de moderación.

---

## Priorización (MoSCoW)

| Prioridad | Descripción | Ejemplos |
|------------|--------------|-----------|
| **Must Have** | Funcionalidades críticas para MVP | HU-001, HU-010, HU-020, HU-030 |
| **Should Have** | Aumentan valor del producto | HU-011, HU-021, HU-040, HU-050 |
| **Could Have** | Mejoran la experiencia pero no son esenciales | HU-041, HU-031, HU-061 |
| **Won’t Have (por ahora)** | Postergadas a futuras versiones | HU-060, HU-070 |

---

## Próximos Pasos

- [ ] Definir **MVP funcional** con historias Must Have.  
- [ ] Crear **épicas** para agrupar historias por módulo.  
- [ ] Asignar **estimaciones (story points)** y dependencias.  
- [ ] Vincular historias a **mockups / prototipos UX**.  
- [ ] Preparar tablero de trabajo (Trello).

---

**Connect App**  
> “Conéctate contigo mismo, con los demás y con tu propósito.  
> Connect transforma tu crecimiento personal en una aventura compartida.”
