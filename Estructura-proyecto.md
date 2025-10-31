# ===============================
# 4.2 ESTRUCTURA DEL PROYECTO
# ===============================

# Estructura estándar de Maven para el backend del Recetario

app_recetario_backend/
├── pom.xml                               # Configuración de dependencias y build del proyecto
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/recetario/backend/
│   │   │       ├── AppRecetarioBackendApplication.java   # Clase principal (entry point)
│   │   │       ├── config/                  # Configuraciones iniciales (DataInitializer, etc.)
│   │   │       ├── controllers/             # Controladores REST (AuthController, UserController, etc.)
│   │   │       ├── entities/                # Entidades JPA que representan tablas SQL
│   │   │       ├── repositories/            # Repositorios JPA (interfaz con la base de datos)
│   │   │       ├── security/                # Configuración y filtros de seguridad (JWT, Authentication)
│   │   │       ├── services/                # Lógica de negocio y validaciones de dominio
│   │   │       └── utils/                   # Clases utilitarias y helpers generales
│   │   └── resources/
│   │       ├── application.properties       # Archivo de configuración principal
│   │       └── static/                      # (Opcional) Archivos estáticos si se exponen recursos
│   └── test/                                # Pruebas unitarias y de integración
└── target/                                  # Archivos compilados generados por Maven
