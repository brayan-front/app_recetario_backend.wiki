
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

## 2. Contexto del problema
La empresa 4201 Software busca crear la aplicación Recetario, orientada a la administración de recetas, ingredientes y preparaciones para una cadena de restaurantes.  
Actualmente no existe un sistema centralizado que gestione recetas, costos ni compras, lo que genera duplicación de esfuerzos, errores en pedidos e imposibilidad de escalar a múltiples restaurantes.

El backend será el núcleo de la solución, encargado de:
* Gestionar restaurantes, usuarios y roles (administradores, chefs).
* Manejar la lógica de negocio para recetas, ingredientes y planificación de menús.
* Proveer servicios REST seguros y escalables a los frontends web y móvil.
* Integrarse con la base de datos Postgres y desplegarse en AWS para garantizar disponibilidad y escalabilidad.

## 3. Requerimientos (Historias de Usuario – Backend)
* Como administrador de restaurante, quiero editar la información de mi restaurante (dirección, contacto) para mantener datos actualizados.
* Como administrador de restaurante, quiero gestionar usuarios (chefs y colaboradores) para controlar accesos al sistema.
* Como administrador de restaurante, quiero aprobar recetas propuestas por mis chefs para validar calidad antes de su publicación.
* Como administrador de restaurante, quiero **consultar y gestionar el menú semanal** para que el sistema calcule las compras de ingredientes.
* Como administrador de restaurante, quiero **acceder a estadísticas de costos y consumo de ingredientes** para optimizar gastos.


## 4. Estrategia de Arquitectura
En esta sección encontrarás enlaces a las páginas hijas donde se documentará la arquitectura detallada por sprint:
* [Arquitectura – Inicial](./Arquitectura-Inicial)
* [Arquitectura – Sprint 1](Arquitectura-Sprint-1)
* [Arquitectura – Sprint 2](Arquitectura-Sprint-2)
* [Arquitectura – Sprint 3](Arquitectura-Sprint-3)

## 5. Historial de cambios
| ID | Tipo | Tecnología | Cambio | Impacto | Decisión |
|-|-|-|-|-|-|
| C1 | REST Service  | API Django | Disponer servicios REST para apps móviles. | Ajuste de rutas para evitar conflictos. | Uso de API RestDjango y URL propias. |