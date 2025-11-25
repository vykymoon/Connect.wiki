# 1. Visión General

El backend de **Connect** está construido sobre **Supabase**, compuesto por:

- **Autenticación:** Manejo de identidad de usuarios.
- **Base de Datos Relacional:** Almacenamiento estructurado del negocio.
- **Storage:** Alojamiento de imágenes y videos.

---

# 2. Modelado de Datos (Tablas)

El sistema sigue un diseño relacional que une hábitos, gamificación y contenido social.

---

## 2.1 Módulo de Usuarios (Identidad)

### **Tabla: `profiles` (Perfiles Públicos)**
- Perfil visible de cada usuario.
- Se crea automáticamente al registrarse.
- Contiene: nombre de usuario, avatar y número de teléfono.

---

## 2.2 Módulo de Hábitos (Core Loop)

### **Tabla: `habits_catalog` (Catálogo Maestro)**
- Biblioteca de hábitos sugeridos por IA.
- Datos estáticos: título, descripción, categoría, icono, puntos.
- Solo lectura para los usuarios.

### **Tabla: `user_tasks` (Tareas Activas)**
- Relación usuario ↔ hábito.
- Registra estado (pendiente / completada).
- Permite saber qué hábitos realiza cada usuario y cuándo.

---

## 2.3 Módulo de Gamificación (Economía)

### **Tabla: `badges_catalog` (Catálogo de Medallas)**
- Lista de medallas disponibles.
- Incluye precio en puntos, rareza y color.

### **Tabla: `user_badges` (Medallas del Usuario)**
- Registro de compras del usuario.
- Permite calcular puntos gastados y mostrar la colección.

---

## 2.4 Módulo Social (Contenido y Conexiones)

### **Tabla: `reels` (Videos)**
- Videos creados por los usuarios.
- Almacena referencia del archivo, descripción y autor.

### **Tabla: `comments` (Comentarios)**
- Relaciona usuarios con reels.
- Permite interacción en el contenido.

### **Tabla: `follows` (Sistema de Seguimiento)**
- Define relaciones seguidor → seguido.
- No existe tabla de "amistad"; se determina por seguimiento mutuo.

---

# 3. Almacenamiento Multimedia (Storage)

## **Bucket: `avatars`**
- Fotografías de perfil.
- Lectura pública.
- Solo el usuario puede subir/editar su foto.

## **Bucket: `reels`**
- Archivos de video hasta 100MB.
- Lectura pública.
- Escritura solo para usuarios autenticados.

---

# 4. Seguridad y Automatización

## **Row Level Security (RLS)**
Política de seguridad basada en cero confianza:

- Tablas de catálogo y contenido social son de lectura pública.
- Las tareas de cada usuario son privadas.
- Cada usuario solo puede editar o eliminar sus propios registros.

## **Triggers y Automatizaciones**

- **Creación automática de perfiles:**  
  Al registrarse un usuario, se genera automáticamente su fila en `profiles`.
