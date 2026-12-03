# ⚙️ TecnoRosita — Backend API REST (Spring Boot + JWT + Docker)

**API RESTful y orquestación Docker Compose para la plataforma e-commerce TecnoRosita**  
Proyecto académico para **Desarrollo Fullstack II (DSY1104 — Duoc UC)**  
Desarrollado por **Constanza Camila Cerda Bravo** y **Juan Carlos Alvarado Ortega**

![Java 17](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.3.5-22c55e?style=for-the-badge&logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL_8.0-tecnorosita__v2-0ea5e9?style=for-the-badge&logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-HMAC--SHA-111827?style=for-the-badge&logo=jsonwebtokens&logoColor=e8b74d)
![Swagger](https://img.shields.io/badge/Swagger-OpenAPI_3.0-85EA2D?style=for-the-badge&logo=swagger&logoColor=111827)
![Docker](https://img.shields.io/badge/Docker_Compose-3_Servicios-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Tests](https://img.shields.io/badge/MockMvc_Tests-5%2F5_Aprobadas-22c55e?style=for-the-badge&logo=junit5&logoColor=white)

---

Gestiona la autenticación sin estado con **JWT**, control de acceso basado en roles (**`ADMINISTRADOR`**, **`VENDEDOR`**, **`CLIENTE`**), catálogo de productos y categorías, emisión transaccional de boletas con descuento real de stock en **MySQL 8.0**, documentación interactiva con **Swagger UI** y orquestación completa en contenedores con **Docker Compose**.

> [!TIP]
> **Seeder automático incluido (`DatabaseSeeder.java`):** Al arrancar el backend con la base de datos vacía, inserta automáticamente **3 usuarios de prueba**, **11 categorías** y **44 productos** (incluyendo ítems con stock normal, stock bajo `≤ 5` y sin stock `= 0` para validar filtros de inventario).

---

## 🏗️ 1. Stack Tecnológico y Dependencias

* **Lenguaje y Framework:** Java 17, Spring Boot `3.3.5` (Maven Wrapper incluido).
* **Seguridad:** Spring Security (`SessionCreationPolicy.STATELESS`), `jjwt 0.11.5` (tokens firmados con HMAC-SHA y vigencia de 10 horas) y encriptación `BCryptPasswordEncoder`.
* **Persistencia:** Spring Data JPA / Hibernate (`ddl-auto=update`) + MySQL 8.0 (`tecnorosita_v2`).
* **Productividad y Validación:** Lombok `1.18.42`, Spring Boot Starter Validation.
* **Documentación API:** `springdoc-openapi-starter-webmvc-ui 2.5.0` (Swagger UI con esquema `bearerAuth`).
* **Infraestructura:** Docker & Docker Compose (`tecnorosita_mysql`, `tecnorosita_backend`, `tecnorosita_frontend` en red `tecnorosita-net`).
* **Pruebas:** Spring Boot Starter Test (`@SpringBootTest`, `MockMvc`) + Base de datos en memoria **H2** (`5/5` aprobadas).

### 📁 Estructura del Proyecto

```text
Backend/
├── docker-compose.yml                       # Orquestación de MySQL (1404), Backend (1405) y Frontend (1406)
├── Dockerfile                               # Build multi-stage Maven 3.9.6 + Eclipse Temurin 17 Alpine
└── src/
    ├── main/
    │   ├── java/tecnorosita/backend/
    │   │   ├── BackendApplication.java
    │   │   ├── config/
    │   │   │   ├── CorsConfig.java          # Configuración CORS hacia el frontend (1406 / 5173)
    │   │   │   └── SwaggerConfig.java       # OpenAPI 3 + esquema Bearer JWT (bearerAuth)
    │   │   ├── controller/
    │   │   │   ├── AuthController.java      # /api/v1/auth (login y registro)
    │   │   │   ├── BoletaController.java    # /api/v1/boletas (checkout @Transactional)
    │   │   │   ├── CategoriaController.java # /api/v1/categorias
    │   │   │   ├── ProductoController.java  # /api/v1/productos (CRUD catálogo)
    │   │   │   └── UsuarioController.java   # /api/v1/usuarios (solo ADMINISTRADOR)
    │   │   ├── dto/                         # 6 DTOs (UsuarioResponseDTO omite password)
    │   │   ├── model/                       # 5 Entidades JPA: USUARIO, CATEGORIA, PRODUCTO, BOLETA, DETALLE_BOLETA
    │   │   ├── repository/                  # 5 Repositorios Spring Data JPA
    │   │   ├── security/
    │   │   │   ├── JwtRequestFilter.java    # Filtro por petición que valida JWT y extrae rol
    │   │   │   ├── JwtUtil.java             # Generación y validación de tokens JWT (10h)
    │   │   │   └── SecurityConfig.java      # Reglas de autorización por ruta y rol
    │   │   ├── seeder/
    │   │   │   └── DatabaseSeeder.java      # Carga inicial de usuarios, 11 categorías y 44 productos
    │   │   └── service/
    │   │       └── ProductoService.java     # Lógica de negocio de productos y categorías
    │   └── resources/
    │       └── application.properties       # MySQL localhost:1404 y server.port=8080
    └── test/
        └── java/tecnorosita/backend/
            ├── BackendApplicationTests.java # Carga del contexto Spring Boot (1 test)
            └── SeguridadIntegracionTest.java# Pruebas HTTP reales con MockMvc en H2 (4 tests)
```

---

## 🐳 2. Arquitectura Docker Compose (`tecnorosita-net`)

| Contenedor | Imagen / Base | Puerto Host → Interno | URL / Conexión |
| :--- | :--- | :---: | :--- |
| **`tecnorosita_mysql`** | `mysql:8.0` | `1404` → `3306` | `db:3306/tecnorosita_v2` *(volumen `db_data` + `healthcheck`)* |
| **`tecnorosita_backend`** | Maven 3.9.6 + Temurin 17 | `1405` → `8080` | `http://localhost:1405/api/v1` |
| **`tecnorosita_frontend`** | Node 22 Alpine + Nginx | `1406` → `80` | `http://localhost:1406` |

---

## 🔌 3. Endpoints de la API y Control de Roles

* **Base URL Docker:** `http://localhost:1405/api/v1` *(IDE Local: `http://localhost:8080/api/v1`)*
* **Swagger UI:** `http://localhost:1405/swagger-ui/index.html`
* **OpenAPI JSON:** `http://localhost:1405/v3/api-docs`

| Módulo | Método | Endpoint | Acceso / Rol Requerido | Descripción |
| :--- | :---: | :--- | :--- | :--- |
| **Auth** | ![POST](https://img.shields.io/badge/POST-22c55e?style=flat-square) | `/api/v1/auth/login` | Público | Valida credenciales y retorna JWT + datos del usuario (`200` / `401`). |
| **Auth** | ![POST](https://img.shields.io/badge/POST-22c55e?style=flat-square) | `/api/v1/auth/registro` | Público | Registra cuenta con rol `CLIENTE` y retorna JWT (`201 Created`). |
| **Productos** | ![GET](https://img.shields.io/badge/GET-0ea5e9?style=flat-square) | `/api/v1/productos` | Público | Lista los 44 productos con su categoría embebida (`@ManyToOne`). |
| **Productos** | ![GET](https://img.shields.io/badge/GET-0ea5e9?style=flat-square) | `/api/v1/productos/{id}` | Público | Obtiene el detalle de un producto por ID. |
| **Productos** | ![POST](https://img.shields.io/badge/POST-22c55e?style=flat-square) | `/api/v1/productos` | ![ADMIN](https://img.shields.io/badge/ADMINISTRADOR-e8b74d?style=flat-square) | Crea un nuevo producto (stock por defecto: `15`). |
| **Productos** | ![PUT](https://img.shields.io/badge/PUT-f59e0b?style=flat-square) | `/api/v1/productos/{id}` | ![ADMIN](https://img.shields.io/badge/ADMINISTRADOR-e8b74d?style=flat-square) | Actualiza nombre, precio, stock, imagen o categoría. |
| **Productos** | ![DELETE](https://img.shields.io/badge/DELETE-ef4444?style=flat-square) | `/api/v1/productos/{id}` | ![ADMIN](https://img.shields.io/badge/ADMINISTRADOR-e8b74d?style=flat-square) | Elimina un producto del catálogo. |
| **Categorías** | ![GET](https://img.shields.io/badge/GET-0ea5e9?style=flat-square) | `/api/v1/categorias` | Público | Lista las 11 categorías activas. |
| **Categorías** | ![POST](https://img.shields.io/badge/POST-22c55e?style=flat-square) | `/api/v1/categorias` | ![ADMIN](https://img.shields.io/badge/ADMINISTRADOR-e8b74d?style=flat-square) | Crea una nueva categoría. |
| **Boletas** | ![GET](https://img.shields.io/badge/GET-0ea5e9?style=flat-square) | `/api/v1/boletas` | `ADMINISTRADOR`, `VENDEDOR`, `CLIENTE` | Staff ve todas las órdenes; `CLIENTE` solo sus compras propias. |
| **Boletas** | ![POST](https://img.shields.io/badge/POST-22c55e?style=flat-square) | `/api/v1/boletas` | `ADMINISTRADOR`, `VENDEDOR`, `CLIENTE` | Crea `BOLETA` y `DETALLE_BOLETA` en `@Transactional` y descuenta stock real. |
| **Usuarios** | ![GET](https://img.shields.io/badge/GET-0ea5e9?style=flat-square) | `/api/v1/usuarios` | ![ADMIN](https://img.shields.io/badge/ADMINISTRADOR-e8b74d?style=flat-square) | Lista usuarios mediante `UsuarioResponseDTO` (sin contraseñas). |

> [!NOTE]
> Para probar endpoints protegidos en Swagger UI, ejecuta `POST /api/v1/auth/login`, copia el token devuelto (sin comillas) y pégalo en el botón **`Authorize` (`bearerAuth`)** confirmando que aparezca el estado `Authorized`.

---

## 🔐 4. Credenciales Iniciales (`DatabaseSeeder`)

| Rol | Nombre | Correo | Contraseña |
| :--- | :--- | :--- | :--- |
| ![Administrador](https://img.shields.io/badge/ADMINISTRADOR-e8b74d?style=flat-square) | Juan Carlos | `admin@tecnorosita.cl` | `admin123` |
| ![Vendedor](https://img.shields.io/badge/VENDEDOR-0ea5e9?style=flat-square) | Constanza Cerda | `vendedor@tecnorosita.cl` | `vende123` |
| ![Cliente](https://img.shields.io/badge/CLIENTE-8b5cf6?style=flat-square) | Cliente Frecuente | `cliente@correo.cl` | `cliente123` |

---

## 🚀 5. Guía de Instalación y Ejecución

### 🐳 Opción 1: Levantar el Sistema Completo con Docker Compose *(Recomendado)*
```bash
git clone [https://github.com/constanzacerda/TecnoRosita-Backend.git](https://github.com/constanzacerda/TecnoRosita-Backend.git)
git clone [https://github.com/juancajk/TecnoRosita-Duoc.git](https://github.com/juancajk/TecnoRosita-Duoc.git)
cd TecnoRosita-Backend
docker compose up --build -d
docker compose ps
```

### 💻 Opción 2: Levantar el Backend desde Consola o IntelliJ IDEA
> [!WARNING]
> En `src/main/resources/application.properties` la conexión apunta al puerto **`1404`** (`jdbc:mysql://localhost:1404/tecnorosita_v2?createDatabaseIfNotExist=true&allowPublicKeyRetrieval=true&useSSL=false`) para reutilizar el contenedor MySQL de Docker con usuario `root` y contraseña vacía. Si utilizas un MySQL local en otro puerto (ej. `3306`), ajústalo antes de ejecutar.

**Windows (PowerShell / CMD):**
```powershell
.\mvnw.cmd spring-boot:run
```

**Linux / macOS:**
```bash
./mvnw spring-boot:run
```

---

## 🧪 6. Ejecución de Pruebas de Integración (`5/5` Aprobadas)

Las pruebas se ejecutan de forma aislada utilizando **H2 en memoria** (sin alterar los datos de MySQL) y validan `4` escenarios HTTP reales en `SeguridadIntegracionTest.java` (`401` login inválido, `403` `/api/v1/boletas` sin token, `200` `/api/v1/productos` público y `200` `/v3/api-docs`) más `BackendApplicationTests.java`:

**Windows:**
```powershell
.\mvnw.cmd test
```

**Linux / macOS:**
```bash
./mvnw test
```

---

## 🔗 Repositorio Frontend Relacionado
* **Frontend React + Vite:** [`juancajk/TecnoRosita-Duoc`](https://github.com/juancajk/TecnoRosita-Duoc) *(Fork: [`constanzacerda/TecnoRosita-Duoc`](https://github.com/constanzacerda/TecnoRosita-Duoc))*
