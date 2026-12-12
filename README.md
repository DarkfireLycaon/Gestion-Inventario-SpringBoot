# Gestión de Inventario — Backend (Spring Boot)

API REST para un sistema de gestión de inventario y ventas, desarrollada con Java y Spring Boot. Permite que cada usuario registrado gestione sus propios productos, clientes, proveedores y ventas, con autenticación mediante JWT y confirmación de cuenta por correo electrónico.

Es el backend del frontend [Gestion-Inventario-Angular](https://github.com/DarkfireLycaon/Gestion-Inventario-Angular).

## Características

- **Autenticación y cuentas de usuario**
  - Registro con contraseña cifrada con BCrypt.
  - Confirmación de cuenta por correo electrónico (código/enlace enviado con SendGrid); la cuenta permanece deshabilitada hasta confirmarla.
  - Inicio de sesión que devuelve un token JWT (vigencia de 24 horas).
  - Recuperación de contraseña con token temporal (expira a los 15 minutos) enviado por correo.
- **Datos aislados por usuario**: los listados de productos, clientes, proveedores y ventas se filtran por el usuario autenticado, y al consultar, editar o eliminar un producto se valida que pertenezca a ese usuario.
- **CRUD completo** de productos (descripción, precio de compra, precio de venta y stock), clientes y proveedores.
- **Ventas**: registro de una venta asociada a un cliente, con sus detalles (producto, cantidad y precio de venta) y total, y listado de las ventas del usuario.
- **Relaciones entre entidades** con JPA/Hibernate: un cliente tiene muchas ventas, una venta tiene muchos detalles, y productos y proveedores se relacionan muchos a muchos.
- **Seguridad**: Spring Security con filtro JWT; solo los endpoints de `/auth/**` (y las peticiones `OPTIONS` de CORS) son públicos, el resto requiere autenticación.
- **CORS** configurado para el frontend en local (`http://localhost:4200`) y para dominios `*.vercel.app`.
- **Docker**: `Dockerfile` multi-stage que compila con Maven/Java 21 y ejecuta el JAR sobre una imagen JRE ligera.

## Stack tecnológico

| Área | Tecnología |
| --- | --- |
| Lenguaje | Java 21 |
| Framework | Spring Boot 3.2.4 (Web, Data JPA, Security, Mail) |
| Persistencia | MySQL (MySQL Connector/J) con Hibernate |
| Autenticación | JWT (JJWT 0.11.5) + BCrypt |
| Correo | SendGrid (`sendgrid-java` 4.10.3) |
| Build | Maven (incluye Maven Wrapper) |
| Contenedores | Docker |

## Arquitectura y estructura

Arquitectura en capas clásica de Spring: controladores REST → servicios → repositorios JPA → entidades.

```text
src/main/java/com/galvan/inventarios/
├── InventariosApplication.java   # Punto de entrada (@SpringBootApplication, @EnableAsync)
├── SecurityConfig.java           # Spring Security, CORS y BCrypt
├── config/
│   ├── CustomUserDetailsService.java
│   ├── JwtFilter.java            # Valida el token en cada petición
│   └── JwtUtils.java             # Generación y lectura de tokens
├── controlador/
│   ├── AuthController.java       # Registro, login y recuperación
│   ├── ClienteControlador.java
│   ├── ProductoControlador.java
│   ├── ProveedorControlador.java
│   └── VentaControlador.java
├── servicio/                     # Lógica de negocio (interfaces I*Servicio e implementaciones)
│   ├── ClienteServicio.java
│   ├── ProductoService.java
│   ├── ProveedorServicio.java
│   ├── VentaServicio.java
│   ├── UsuarioServicio.java      # Registro, confirmación y reseteo de contraseña
│   └── SendGridApiService.java   # Correos de confirmación y recuperación
├── repositorio/                  # Interfaces JpaRepository
├── modelo/                       # Entidades JPA: Usuario, Producto, Cliente,
│                                 # Proveedor, Venta, DetalleVenta (+ ResetPasswordDTO)
└── exepcion/
    └── RecursoNoEncontradoExepcion.java
src/main/resources/
└── application.properties
```

### Modelo de datos

- **Usuario**: nombre, email único, contraseña cifrada, estado de confirmación y tokens de confirmación/recuperación.
- **Producto**: descripción, precio de compra, precio de venta, stock y usuario propietario.
- **Cliente**: nombre, apellido, teléfono, email, usuario propietario y sus ventas.
- **Proveedor**: nombre, apellido, dirección, teléfono, email, usuario propietario y productos asociados.
- **Venta**: fecha, total, cliente, usuario propietario y lista de detalles.
- **DetalleVenta**: producto, cantidad y precio de venta aplicado.

## Requisitos

- JDK 21
- Una base de datos MySQL accesible (local o remota)
- Una cuenta de SendGrid con API key (para los correos de confirmación y recuperación)
- Maven no es imprescindible: el proyecto incluye Maven Wrapper (`mvnw` / `mvnw.cmd`)
- Docker (opcional, para ejecutar en contenedor)

## Variables de entorno

La configuración se lee de variables de entorno (ver `src/main/resources/application.properties`). Solo se listan los nombres, sin valores:

| Variable | Uso |
| --- | --- |
| `PORT` | Puerto HTTP de la aplicación |
| `SPRING_DATASOURCE_URL` | URL JDBC de conexión a MySQL |
| `SPRING_DATASOURCE_USERNAME` | Usuario de la base de datos |
| `SPRING_DATASOURCE_PASSWORD` | Contraseña de la base de datos |
| `SENDGRID_API_KEY` | API key de SendGrid para el envío de correos |
| `MAIL_USER` | Usuario de correo (configuración SMTP de Spring Mail) |
| `MAIL_PASS` | Contraseña de correo (configuración SMTP de Spring Mail) |
| `SPRING_JPA_HIBERNATE_DDL_AUTO` | Estrategia de generación del esquema de Hibernate |
| `SPRING_JPA_SHOW_SQL` | Mostrar o no las consultas SQL en consola |

> Nunca subas un archivo `.env` con valores reales al repositorio.

## Instalación y ejecución local

1. Clonar el repositorio:

   ```bash
   git clone https://github.com/DarkfireLycaon/Gestion-Inventario-SpringBoot.git
   cd Gestion-Inventario-SpringBoot
   ```

2. Crear una base de datos MySQL vacía para la aplicación (Hibernate crea/actualiza las tablas según `SPRING_JPA_HIBERNATE_DDL_AUTO`).

3. Definir las variables de entorno. Ejemplo en Linux/macOS:

   ```bash
   export PORT=8080
   export SPRING_DATASOURCE_URL="jdbc:mysql://localhost:3306/<nombre_bd>"
   export SPRING_DATASOURCE_USERNAME="<usuario_bd>"
   export SPRING_DATASOURCE_PASSWORD="<contraseña_bd>"
   export SENDGRID_API_KEY="<tu_api_key>"
   export MAIL_USER="<usuario_correo>"
   export MAIL_PASS="<contraseña_correo>"
   ```

4. Ejecutar la aplicación con el Maven Wrapper:

   ```bash
   ./mvnw spring-boot:run
   ```

   En Windows:

   ```bat
   mvnw.cmd spring-boot:run
   ```

   La API quedará disponible en `http://localhost:8080` (o en el puerto definido en `PORT`).

### Con Docker

```bash
docker build -t gestion-inventario-backend .
docker run -p 8080:8080 \
  -e PORT=8080 \
  -e SPRING_DATASOURCE_URL="jdbc:mysql://<host>:3306/<nombre_bd>" \
  -e SPRING_DATASOURCE_USERNAME="<usuario_bd>" \
  -e SPRING_DATASOURCE_PASSWORD="<contraseña_bd>" \
  -e SENDGRID_API_KEY="<tu_api_key>" \
  -e MAIL_USER="<usuario_correo>" \
  -e MAIL_PASS="<contraseña_correo>" \
  gestion-inventario-backend
```

### Tests

```bash
./mvnw test
```

## Endpoints de la API

Todos los endpoints, salvo los de `/auth/**`, requieren la cabecera `Authorization: Bearer <token>` con el JWT obtenido en el login.

### Autenticación (`/auth`, públicos)

| Método | Ruta | Descripción |
| --- | --- | --- |
| `POST` | `/auth/registrar` | Registra un usuario y envía el correo de confirmación |
| `POST` | `/auth/login` | Inicia sesión y devuelve `{ "token": "..." }` |
| `GET` | `/auth/confirmar?token=...` | Confirma la cuenta desde el enlace del correo |
| `POST` | `/auth/olvide-password` | Solicita el correo de recuperación de contraseña |
| `POST` | `/auth/reset-password` | Cambia la contraseña con el token de recuperación |

### Productos

| Método | Ruta | Descripción |
| --- | --- | --- |
| `GET` | `/productos` | Lista los productos del usuario autenticado |
| `POST` | `/productos` | Crea un producto |
| `GET` | `/productos/{id}` | Obtiene un producto por id |
| `PUT` | `/productos/{id}` | Actualiza un producto |
| `DELETE` | `/productos/{id}` | Elimina un producto |

### Clientes

| Método | Ruta | Descripción |
| --- | --- | --- |
| `GET` | `/clientes` | Lista los clientes del usuario autenticado |
| `POST` | `/clientes` | Crea un cliente |
| `GET` | `/clientes/{id}` | Obtiene un cliente por id |
| `PUT` | `/clientes/{id}` | Actualiza un cliente |
| `DELETE` | `/clientes/{id}` | Elimina un cliente |

### Proveedores

| Método | Ruta | Descripción |
| --- | --- | --- |
| `GET` | `/proveedores` | Lista los proveedores del usuario autenticado |
| `POST` | `/proveedores` | Crea un proveedor |
| `GET` | `/proveedores/{id}` | Obtiene un proveedor por id |
| `PUT` | `/proveedores/{id}` | Actualiza un proveedor |
| `DELETE` | `/proveedores/{id}` | Elimina un proveedor |

### Ventas

| Método | Ruta | Descripción |
| --- | --- | --- |
| `GET` | `/ventas` | Lista las ventas del usuario autenticado (con sus detalles) |
| `POST` | `/ventas` | Registra una venta con su cliente y detalles |

## Autor

**Rafael Torretta** — Full Stack Developer

- Portafolio: https://torretta-portfolio.netlify.app/
- LinkedIn: https://www.linkedin.com/in/rafael-torretta/
- GitHub: https://github.com/DarkfireLycaon
