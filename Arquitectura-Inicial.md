La arquitectura inicial define la base técnica del sistema para comenzar el desarrollo desde cero. Se usa Spring Boot para el backend, PostgreSQL para la base de datos y se considera despliegue en AWS. Este diseño servirá como punto de partida para los sprints posteriores.

## Componentes Principales

| Componente            | Descripción                                                                 |
|-----------------------|-----------------------------------------------------------------------------|
| Controladores REST    | Reciben las peticiones HTTP y dirigen las solicitudes a los servicios.      |
| Servicios de Negocio  | Contienen la lógica central de la aplicación (validaciones y procesos).     |
| Repositorios JPA      | Manejan la persistencia y las consultas a la base de datos.                 |
| Base de Datos         | PostgreSQL, con tablas iniciales para usuarios, recetas, ingredientes.      |
| Configuración de AWS  | Preparar el entorno de despliegue para staging y producción.                |