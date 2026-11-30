# LupitaRoute

Plataforma web integral para la gestión, cotización y rastreo en tiempo real de envíos y paquetería. Permite a los remitentes calcular tarifas y generar guías de envío, a los repartidores asignarse envíos disponibles y actualizar su estado, y a los receptores consultar el historial cronológico de sus entregas mediante un código de rastreo.

## Integrantes y Roles
* **Eva Guadalupe Contreras Antúnez** (`23100150`) — Frontend y DevOps
* **Karely Guadalupe Hernández Navarro** (`23100169`) — Backend y Base de Datos
* **Materia:** Tópicos Avanzados de Programación (Instituto Tecnológico de Nuevo Laredo)
* **Docente:** Ing. Jaime Sebastián Tenorio Ríos

---

## Enlaces Desplegados
- **Aplicación Web (Frontend):** https://lupita-route.vercel.app
- **API REST (Backend):** https://lupitaroutes.runasp.net

---

## Arquitectura del Sistema (Modelo C4)

La documentación visual de la arquitectura se encuentra en la carpeta `docs/modelo-c4/`:
1. **[Nivel 1: Diagrama de Contexto](docs/modelo-c4/context-diagram.md)** — Interacción entre Remitentes, Repartidores, Receptores, LupitaRoute y el servicio externo de correo (SMTP).
2. **[Nivel 2: Diagrama de Contenedores](docs/modelo-c4/container-diagram.md)** — Comunicación entre la SPA (React 19 + TypeScript), la Web API (ASP.NET Core .NET 10) y SQL Server.
3. **[Nivel 3: Diagrama de Componentes](docs/modelo-c4/component-diagram.md)** — Organización interna de controladores, servicios y repositorios en la API.
4. **[Nivel 4: Diagrama de Código](docs/modelo-c4/code-diagram.md)** — Estructura de clases e interfaces del módulo principal de envíos.

---

## Stack Tecnológico
* **Frontend:** React 19, TypeScript, Vite, CSS global (`frontend/src/styles.css`).
* **Backend:** ASP.NET Core Web API (.NET 10), Dapper, autenticación con JWT (JSON Web Tokens), notificaciones por correo con MailKit y documentación de la API con Scalar.
* **Base de Datos:** SQL Server, con la lógica de datos en stored procedures.
* **CI:** GitHub Actions (lint y compilación del frontend y compilación del backend en `develop` y `main`).

---

## Patrones de Diseño y Buenas Prácticas Aplicadas

| Patrón / Práctica | Ubicación en el Proyecto | Problema que Resuelve |
| :--- | :--- | :--- |
| **Repository Pattern** | `backend/LupitaRoute.Api/Repositories/` (`IEnvioRepository`, `EnvioRepository`, `IAuthRepository`, `AuthRepository`) | Desacopla la lógica de negocio del acceso directo a SQL Server, centralizando las consultas y facilitando el mantenimiento. |
| **Dependency Injection (DI)** | `backend/LupitaRoute.Api/Program.cs`, Controladores y Servicios (`IEnvioService`, `IAuthService`, `IEmailService`) | Evita el acoplamiento fuerte entre clases mediante la inversión de control nativa de ASP.NET Core, permitiendo inyectar interfaces en tiempo de ejecución. |
| **DTO (Data Transfer Object)** | `backend/LupitaRoute.Api/DTOs/` (`AuthDtos.cs`, `EnvioDtos.cs`) | Separa los modelos internos de base de datos de los contratos JSON expuestos en la API, protegiendo campos sensibles y validando entradas. |
| **Service Layer** | `backend/LupitaRoute.Api/Services/` (`EnvioService.cs`, `AuthService.cs`, `EmailService.cs`) | Encapsula las reglas de negocio (cálculo de tarifas, generación de guías `LUP-2026-XXXX`, validaciones de cambio de estado y envío de correos) fuera de los controladores. |
| **Custom Hooks & Service Abstraction** | `frontend/src/hooks/` (`useEnvios.ts`, `useEntregas.ts`, `useListaEnvios.ts`) y `frontend/src/services/` (`http.ts`, `lector.ts`, `auth.ts`, `envios.ts`) | Separa el consumo HTTP y el estado de los componentes visuales. `http.ts` centraliza la URL, el token y los errores; `lector.ts` valida que cada respuesta cumpla el contrato de la API. |

---

## Registro de usuarios

Los receptores pueden registrarse desde el inicio de sesión. Los remitentes y repartidores pueden crear cuentas de su mismo rol desde el botón superior de su panel, sin cerrar su sesión.

Esta separación se aplica únicamente en la interfaz: la API actual permite registrar cualquiera de los tres roles sin autenticación. Para hacerla efectiva como medida de seguridad, es necesario restringir el registro también en el backend.

## Guía breve de uso

Abre la [aplicación web](https://lupita-route.vercel.app) e inicia sesión con una cuenta del rol correspondiente. Los receptores pueden crear su cuenta desde la pantalla de inicio de sesión; los remitentes y repartidores pueden crear cuentas de su mismo rol desde su panel.

### Remitente
1. En **Cotizar envío**, captura el peso y la distancia para consultar el costo estimado.
2. En **Crear envío**, escribe el correo del receptor y selecciona **Verificar receptor**. Completa las direcciones de origen y entrega, la descripción, el peso y la distancia; después selecciona **Crear envío**.
3. Guarda el código de rastreo que aparece al crear el envío. En **Mis envíos** puedes consultar el envío y su estado.

### Repartidor
1. En **Envíos disponibles**, selecciona **Asignar a mí** para tomar un envío, o **Registrar recolección** y confirma solo cuando ya hayas recogido el paquete.
2. Consulta tus envíos en **Mis entregas**. En **Actualizar estado**, selecciona una entrega, elige el nuevo estado y, si lo deseas, agrega un comentario antes de guardar.

### Receptor
1. En **Mis paquetes**, consulta los envíos dirigidos a tu cuenta.
2. En **Rastrear paquete**, ingresa el código que te compartió el remitente y selecciona **Consultar** para ver el estado y el historial de movimientos.

## Ejecución Local

### Requisitos previos
* Node.js 22 o superior
* .NET SDK 10.0
* SQL Server (local o en contenedor)

### 1. Base de Datos
1. Crea una base de datos llamada `LupitaRouteDb` en tu instancia de SQL Server.
2. Ejecuta el script de creación de tablas y catálogos ubicado en `docs/database.sql`.

### 2. Backend (ASP.NET Core Web API)
Las credenciales y cadenas de conexión se gestionan mediante `dotnet user-secrets` para mantenerlas fuera del repositorio:

```bash
cd backend/LupitaRoute.Api

# Configurar secretos locales
dotnet user-secrets init
dotnet user-secrets set "ConnectionStrings:DefaultConnection" "Server=localhost;Database=LupitaRouteDb;Trusted_Connection=True;TrustServerCertificate=True;"
dotnet user-secrets set "Jwt:Key" "ClaveSecretaSuperSeguraDeAlMenos32Caracteres!"

# Opcional: contraseña del correo emisor para las notificaciones (Email:Password).
# Si no se configura, el envío de correos se omite y se registra una advertencia.
dotnet user-secrets set "Email:Password" "<contraseña-de-aplicación>"

# Restaurar dependencias y ejecutar
dotnet restore
dotnet run --launch-profile https
```

La API queda en `https://localhost:7234` y su documentación interactiva (Scalar) está disponible mientras corre en modo desarrollo.

### 3. Frontend (React + Vite)
```bash
cd frontend
cp .env.example .env.local   # en PowerShell: Copy-Item .env.example .env.local
npm install
npm run dev
```

`VITE_API_URL` debe apuntar a la API (por defecto `https://localhost:7234`). La aplicación queda en `http://localhost:5173`.

### 4. Validaciones
```bash
cd frontend
npm run lint
npm run build
node --test tests/endpoints-backend.test.mjs
```

Para el backend: `dotnet build backend/LupitaRoute.Api/LupitaRoute.Api.csproj --configuration Release`.

