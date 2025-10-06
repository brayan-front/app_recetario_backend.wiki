# Documentación de Endpoints – Backend del Recetario

**Versión inicial (basada en modelo SQL y HU 01–09).**  
API RESTful estructurada por módulos.  
Prefijo base: **`/api/v1/`**

---

## Módulo de Autenticación y Usuarios

**Tablas:** `users`, `roles`, `restaurant_users`

| Método | Endpoint                     | Descripción                  | Cuerpo (Body JSON)                                                                 | Respuesta esperada |
|--------|------------------------------|------------------------------|------------------------------------------------------------------------------------|--------------------|
| POST   | `/auth/register`             | Registrar nuevo usuario      | `{ "username": "chef1", "email": "chef@mail.com", "password": "123456" }`          | `201 Created`      |
| POST   | `/auth/login`                | Iniciar sesión               | `{ "email": "chef@mail.com", "password": "123456" }`                               | Token JWT          |
| GET    | `/users`                     | Listar todos los usuarios    | —                                                                                  | Lista de usuarios  |
| GET    | `/users/{id}`                | Obtener datos de un usuario  | —                                                                                  | Detalle de usuario |
| PUT    | `/users/{id}`                | Actualizar usuario           | `{ "full_name": "Juan Pérez" }`                                                    | `200 OK`           |
| POST   | `/users/{id}/assign-role`    | Asignar rol a usuario        | `{ "role_id": "uuid", "restaurant_id": "uuid" }`                                   | `200 OK`           |

---

## Módulo de Restaurantes

**Tablas:** `restaurants`, `restaurant_users`

| Método | Endpoint                              | Descripción                                     | Cuerpo (Body JSON)                                                                 |
|--------|---------------------------------------|-------------------------------------------------|------------------------------------------------------------------------------------|
| POST   | `/restaurants`                        | Crear un restaurante (HU-01)                   | `{ "name": "Restaurante Central", "nit": "900123", "city": "Cali", "country": "Colombia" }` |
| GET    | `/restaurants`                        | Listar todos los restaurantes                  | —                                                                                  |
| GET    | `/restaurants/{id}`                   | Obtener restaurante por ID                     | —                                                                                  |
| PUT    | `/restaurants/{id}`                   | Editar datos del restaurante (HU-02)           | `{ "address": "Calle 10 #23-45" }`                                                 |
| POST   | `/restaurants/{id}/assign-user`       | Asignar usuario (admin o chef) a restaurante (HU-05) | `{ "user_id": "uuid", "role_id": "uuid" }`                                         |
| GET    | `/restaurants/{id}/users`             | Consultar usuarios asignados al restaurante    | —                                                                                  |

---

## Módulo de Recetas

**Tablas:** `recipes`, `recipe_ingredients`, `preparations`

| Método | Endpoint                       | Descripción                        | Cuerpo (Body JSON) |
|--------|--------------------------------|------------------------------------|--------------------|
| POST   | `/recipes`                     | Crear receta (HU-06)               | `{ "restaurant_id": "...", "title": "Arroz con pollo", "description": "Tradicional", "servings": 4, "ingredients": [{ "ingredient_id": "...", "quantity": 500, "unit_id": "..." }], "preparations": [{ "step_number": 1, "instructions": "Cocinar el arroz" }] }` |
| GET    | `/recipes`                     | Listar todas las recetas           | — |
| GET    | `/recipes/{id}`                | Consultar una receta específica    | — |
| PUT    | `/recipes/{id}`                | Editar receta local (HU-08)        | `{ "description": "Nueva versión", "ingredients": [...], "preparations": [...] }` |
| DELETE | `/recipes/{id}`                | Eliminar receta                    | — |
| POST   | `/restaurants/{id}/recipes`    | Crear receta asociada a restaurante (HU-07) | Igual a `/recipes` |

---

## Módulo de Ingredientes

**Tablas:** `ingredients`, `units`

| Método | Endpoint                  | Descripción              | Cuerpo (Body JSON) |
|--------|---------------------------|--------------------------|--------------------|
| POST   | `/ingredients`            | Crear ingrediente nuevo  | `{ "name": "Arroz", "default_unit_id": "uuid", "calories_per_unit": 150 }` |
| GET    | `/ingredients`            | Listar ingredientes      | — |
| GET    | `/ingredients/{id}`       | Ver detalle de ingrediente | — |
| PUT    | `/ingredients/{id}`       | Actualizar ingrediente   | `{ "description": "Arroz blanco precocido" }` |
| DELETE | `/ingredients/{id}`       | Eliminar ingrediente     | — |
| GET    | `/units`                  | Listar unidades disponibles | — |

---

## Módulo de Menús

**Tablas:** `menus`, `menu_items`, `menu_planning`, `menu_planning_items`

| Método | Endpoint                 | Descripción                  | Cuerpo (Body JSON) |
|--------|--------------------------|------------------------------|--------------------|
| POST   | `/menus`                 | Crear nuevo menú             | `{ "restaurant_id": "...", "name": "Menú semanal", "start_date": "2025-10-06", "end_date": "2025-10-13" }` |
| GET    | `/menus`                 | Listar menús                 | — |
| GET    | `/menus/{id}`            | Consultar menú específico    | — |
| POST   | `/menus/{id}/recipes`    | Agregar receta a un menú     | `{ "recipe_id": "uuid" }` |
| GET    | `/menus/{id}/recipes`    | Consultar recetas de un menú | — |
| POST   | `/menu-planning`         | Crear planificación de menú  | `{ "restaurant_id": "...", "menu_id": "...", "planned_date": "2025-10-07" }` |

---

## Módulo de Compras e Inventario

**Tablas:** `suppliers`, `supplier_items`, `purchase_orders`, `purchase_items`, `inventory`

| Método | Endpoint                           | Descripción                          | Cuerpo (Body JSON) |
|--------|------------------------------------|--------------------------------------|--------------------|
| POST   | `/suppliers`                       | Registrar proveedor                   | `{ "name": "Proveedor 1", "contact_info": "3005551234" }` |
| GET    | `/suppliers`                       | Listar proveedores                    | — |
| POST   | `/suppliers/{id}/items`            | Registrar producto ofrecido por proveedor | `{ "ingredient_id": "...", "price_per_unit": 2500, "unit_id": "..." }` |
| POST   | `/purchase-orders`                 | Crear orden de compra                 | `{ "restaurant_id": "...", "supplier_id": "...", "status": "pending" }` |
| GET    | `/purchase-orders`                 | Listar órdenes de compra              | — |
| GET    | `/purchase-orders/{id}`            | Consultar orden específica            | — |
| POST   | `/purchase-orders/{id}/items`      | Agregar ítem a orden                  | `{ "ingredient_id": "...", "quantity": 10, "price": 2500, "unit_id": "..." }` |
| GET    | `/inventory`                       | Consultar inventario del restaurante  | — |
| PUT    | `/inventory/{id}`                  | Actualizar cantidad de inventario     | `{ "quantity": 30 }` |

---

## Módulo DevOps (HU-09)

**Tablas:** `recipes`  
**Uso:** Automatización y despliegue continuo.

| Método | Endpoint              | Descripción                      | Cuerpo (Body JSON) |
|--------|-----------------------|----------------------------------|--------------------|
| POST   | `/devops/recipes`     | Crear receta desde pipeline DevOps | `{ "title": "Automated Recipe", "author": "system" }` |
| GET    | `/devops/health`      | Verificar estado del servicio    | — |

---

## Estructura general del backend

/api/v1/

├── auth/

├── users/

├── restaurants/

├── recipes/

├── ingredients/

├── menus/

├── suppliers/

├── purchases/

├── inventory/

└── devops/


---

## Notas generales

- Todos los endpoints usan **autenticación JWT**.  
- Roles admitidos: `admin`, `chef`, `devops`, `superadmin`.  
- Respuestas en formato **JSON** con códigos HTTP:
  - `200 OK`
  - `201 Created`
  - `400 Bad Request`
  - `404 Not Found`
  - `500 Internal Server Error`  
- En producción usar prefijo **`/api/v1/`** y documentación **Swagger/OpenAPI**.


