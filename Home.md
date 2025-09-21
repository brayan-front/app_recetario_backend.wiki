
Bienvenidos a la wiki del proyecto Recetario.  
Aquí encontrarás la información general del equipo, el contexto, los requerimientos y el control de cambios.  
En el menú lateral encontrarás las páginas hijas con el detalle de la arquitectura por sprint.

## 1. Información del equipo de desarrollo

| Proyecto | Grupo |
|-|-|
| Recetario | Backend 4201Software |



| Nombre | Rol  |
|-|-|
| Felipe Henao Hoyos | Desarrollador Backend |
| Brayan Montilla Meza | Desarrollador Backend |
| Julian Villa Alos | Desarrollador Backend |
| Francisco Marulanda Jurado | Desarrollador Backend |

---

## 2. Contexto del problema
La empresa 4201 Software busca crear la aplicación Recetario, orientada a la administración de recetas, ingredientes y preparaciones para una cadena de restaurantes.  
Actualmente no existe un sistema centralizado que gestione recetas, costos ni compras, lo que genera duplicación de esfuerzos, errores en pedidos e imposibilidad de escalar a múltiples restaurantes.

El backend será el núcleo de la solución, encargado de:
* Gestionar restaurantes, usuarios y roles (administradores, chefs).
* Manejar la lógica de negocio para recetas, ingredientes y planificación de menús.
* Proveer servicios REST seguros y escalables a los frontends web y móvil.
* Integrarse con la base de datos Postgres y desplegarse en AWS para garantizar disponibilidad y escalabilidad.

---

## 3. Requerimientos (Historias de Usuario – Backend)
* Como administrador de restaurante, quiero editar la información de mi restaurante (dirección, contacto) para mantener datos actualizados.
* Como administrador de restaurante, quiero gestionar usuarios (chefs y colaboradores) para controlar accesos al sistema.
* Como administrador de restaurante, quiero aprobar recetas propuestas por mis chefs para validar calidad antes de su publicación.
* Como administrador de restaurante, quiero **consultar y gestionar el menú semanal** para que el sistema calcule las compras de ingredientes.
* Como administrador de restaurante, quiero **acceder a estadísticas de costos y consumo de ingredientes** para optimizar gastos.

---

## 4. Estrategia de Arquitectura
La estrategia de arquitectura para el proyecto contempla las siguientes vistas y modelos: **Vista de Contexto**, **Vista Funcional**, **Vista de Información** y **Vista de Despliegue**.
### 4.1 Vista de Contexto (Modelo de Contexto)
### Tipos de usuarios del sistema
* Administrador de restaurante 
* Chefs
* Dueños de la cadena
### Sistemas de información externos
* Frontend Web (Angular)
* Aplicación Móvil
* AWS RDS (Postgres)
### Frontera del sistema
El backend gestiona:
* Lógica de negocio
* Seguridad
* Persistencia
* APIs REST
No Incluye:
* Interfaces gráficas
* Reportes visuales

### 4.2 Vista Funcional (Modelo Componente–Conector)
### Componentes Principales
* API Gateway / Controladores REST
* Módulo de Gestión de Restaurantes
* Módulo de Usuarios y Roles
* Módulo de Recetas e Ingredientes
* Módulo de Compras/Planificación 
* Persistencia con JPA (Postgres)
### Conectores fundamentales
* HTTP/HTTPS (REST)
* JDBC (Postgres)
* AWS SDK

### Responsabilidades (resumen)
* API Gateway / Controladores REST: recibir peticiones y exponer servicios.
* Gestión de Restaurantes: CRUD de restaurantes y datos asociados.
* Usuarios y Roles: autenticación, autorización y gestión de perfiles.
* Recetas e Ingredientes: CRUD de recetas, ingredientes y reglas de negocio.
* Compras/Planificación: cálculo de compras y planificación semanal.
* Persistencia: acceso a la base de datos y mapeo de entidades.

### 4.3 Vista de Información (Modelo de Dominio)
### Entidades principales
* Restaurante: {id, nombre, dirección, contacto}
* Usuario: {id, nombre, email, rol, restaurante_id}
* Receta: {id, nombre, descripción, ingredientes, calorías, costo, estado}
* Ingrediente: {id, nombre, unidad, costo_unitario}
* Compra/Planificación: {id, fecha, recetas_asociadas, cantidad}

### 4.4 Vista de Despliegue (Modelo de Despliegue)
### Infraestructura en AWS
* EC2 para el backend (Docker + Spring Boot)
* RDS para la base de datos Postgres
* S3 para almacenamiento de imágenes/documentos
### Protocolos de comunicación
* HTTPS para APIs
* JDBC para persistencia
### Seguridad
* Autenticación y autorización con JWT + Spring Security


---

## 5. Historial de cambios
| ID | Tipo | Tecnología | Cambio | Impacto | Decisión |
|-|-|-|-|-|-|
| C1 | REST Service  | API Django | Disponer servicios REST para apps móviles. | Ajuste de rutas para evitar conflictos. | Uso de API RestDjango y URL propias. |