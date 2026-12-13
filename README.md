# Compañía de Repuestos — Repuestos S.A.S

Aplicación web interna de **gestión de inventario, proveedores, usuarios, ventas y auditoría** para una compañía de repuestos. Permite iniciar sesión con roles, registrar productos y proveedores, vender repuestos descontando stock, generar el informe diario de ventas y consultar un registro de auditoría de las acciones realizadas.

> **Autor:** Daniel Caicedo (según `SeedData.cs` y la vista principal).
> **Estado:** proyecto académico/interno en ASP.NET Core MVC. No incluye tests, CI ni Dockerfile.

---

## Tabla de contenido

- [Resumen funcional](#resumen-funcional)
- [Stack tecnológico](#stack-tecnológico)
- [Arquitectura](#arquitectura)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Modelo de datos](#modelo-de-datos)
- [Autenticación, sesión y roles](#autenticación-sesión-y-roles)
- [Rutas y funcionalidades](#rutas-y-funcionalidades)
- [Flujos principales](#flujos-principales)
- [Instalación y ejecución](#instalación-y-ejecución)
- [Configuración](#configuración)
- [Credenciales iniciales (seed)](#credenciales-iniciales-seed)
- [Publicación en producción](#publicación-en-producción)
- [Solución de problemas](#solución-de-problemas)
- [Limitaciones y deuda técnica conocida](#limitaciones-y-deuda-técnica-conocida)
- [Desarrollo](#desarrollo)

---

## Resumen funcional

El sistema resuelve la operación diaria de un almacén de repuestos:

1. **Inicio de sesión** por correo y contraseña, con sesión por cookie (30 minutos) y opción «Recuérdame».
2. **Gestión de usuarios** (solo Administrador): crear, editar y eliminar usuarios asignándoles un rol.
3. **Gestión de proveedores y productos** (solo Administrador): alta de proveedores y de productos asociados a un proveedor con su precio unitario de compra.
4. **Ventas** (Administrador y Usuario): registrar la venta de un producto indicando el ID y la cantidad; se valida el stock, se calcula el total (`valorVenta × cantidadVendida`) y se descuenta el inventario.
5. **Informe diario de ventas** (Administrador y Usuario): monto total del día y cantidad vendida por cada repuesto (agrupado por descripción), solo del día en curso.
6. **Auditoría** (solo Administrador): listado de acciones registradas en `RegistroAuditoria` con fecha, acción y correo del usuario.

No existe una pantalla pública de registro: las cuentas las crea el Administrador (o el seed inicial).

## Stack tecnológico

| Capa | Tecnología | Versión / detalle |
| --- | --- | --- |
| Lenguaje / runtime | C# sobre ASP.NET Core MVC | `.NET 6.0` (`net6.0`, `Nullable` e `ImplicitUsings` habilitados) en `CompaniaRepuestos.csproj` |
| ORM | Entity Framework Core | `7.0.17` (`Microsoft.EntityFrameworkCore`, `.SqlServer`, `.Tools`) |
| Base de datos | SQL Server | Proveedor `UseSqlServer`; migraciones EF incluidas en `Migrations/` |
| Hash de contraseñas | BCrypt.Net-Next | `4.0.3` — usado al crear las cuentas del seed y al validar el login |
| Autenticación | ASP.NET Core Authentication con cookie propia | Esquema `CompaniaRepuestosCookie`, login en `/Home/Login`, expiración 30 min |
| Vistas | Razor (`.cshtml`) renderizadas en servidor | Sin SPA ni API REST |
| Frontend | Plantilla **SB Admin 2** | Bootstrap `4.6.0`, jQuery, jQuery Easing, Font Awesome, Chart.js y DataTables **incluidos en `wwwroot/`** (no requiere `npm`) |
| Servidor de desarrollo | Kestrel / IIS Express | Perfiles en `Properties/launchSettings.json` |

## Arquitectura

Es un **monolito MVC renderizado en servidor**: una sola aplicación ASP.NET Core que contiene presentación, lógica de negocio (en los controladores) y acceso a datos (EF Core). No hay capa de servicios ni repositorios formal; la única clase de apoyo con lógica de contraseñas es `ServiciosCompaniaRepuestos` (ubicada en `Models/`), y el seed de datos vive en `Models/SeedData.cs`.

```mermaid
flowchart LR
    U[Navegador] -->|HTTPS| M["Program.cs<br/>Middleware: StaticFiles → Routing<br/>→ Authentication → Authorization"]
    M --> C["Controladores<br/>Home · Administrador · Usuario"]
    C --> S["ServiciosCompaniaRepuestos<br/>(hash/verificación BCrypt)"]
    C --> EF["CompaniaRepuestosContext<br/>EF Core"]
    S --> EF
    EF --> DB[("SQL Server<br/>7 tablas")]
    C --> V["Vistas Razor<br/>SB Admin 2 / Bootstrap 4"]
    V -->|HTML/CSS/JS| U
```

### Arranque (`Program.cs`)

1. Registra `CompaniaRepuestosContext` con la cadena `SqlServerConnection`.
2. Configura autenticación por cookie (`CompaniaRepuestosCookie`, `LoginPath` y `AccessDeniedPath` = `/Home/Login`, `ExpireTimeSpan = 30 min`) y dos políticas: `Administrador` y `Usuario` (`RequireRole`).
3. Al iniciar, ejecuta `SeedData.Initialize` dentro de un `try/catch (SqlException)`: si la base responde pero las tablas aún no existen, imprime el error y la app levanta igualmente (el login fallará hasta crear el esquema).
4. Pipeline: en no-Development agrega `UseExceptionHandler("/Home/Error")` + HSTS; siempre `UseHttpsRedirection`, `UseStaticFiles`, `UseRouting`, `UseAuthentication`, `UseAuthorization`.
5. Ruta por defecto: `{controller=Home}/{action=Login}/{id?}` — **la raíz redirige al login**, no a un Index público.

### Capas y responsabilidades

| Carpeta / archivo | Responsabilidad |
| --- | --- |
| `Program.cs` | Composición de servicios, autenticación/autorización, seed al arrancar y pipeline HTTP |
| `Controllers/` | Lógica de negocio y orquestación (ver rutas). `AdministradorController` está protegido con `[Authorize(Policy = "Administrador")]`; `UsuarioController` y `Home.Index` solo exigen `[Authorize]` |
| `Models/` | Entidades EF Core (`Usuario`, `Rol`, `Producto`, `Proveedor`, `RelacionProducProv`, `Venta`, `RegistroAuditoria`), `ServiciosCompaniaRepuestos` (BCrypt/SHA-256) y `SeedData` |
| `Data/CompaniaRepuestosContext.cs` | `DbContext` con los 7 `DbSet`; en `OnModelCreating` fuerza los nombres de tabla `Usuario` y `Rol` |
| `ViewModels/` | Modelos de vista compuestos: `CrearProductoViewModel`, `CrearVentaViewModel`, `InformeDiarioViewModel` |
| `Views/` | Vistas Razor por controlador + `Shared/_Layout.cshtml` (sidebar/topbar de SB Admin 2 condicionado por rol) |
| `Migrations/` | Migraciones EF: `PrimeraMigracion` y `BaseDeDatosRecompuesta` |
| `wwwroot/` | Activos estáticos versionados en el repo: Bootstrap, jQuery, Chart.js, DataTables, Font Awesome, `css/sb-admin-2`, `js/sb-admin-2.js`, imágenes `undraw_*` |

## Estructura del proyecto

```text
CompaniaRepuestos/
├── CompaniaRepuestos.sln
├── CompaniaRepuestos.csproj          # net6.0; EF Core 7.0.17, BCrypt, Bootstrap (paquetes NuGet)
├── Program.cs                        # arranque, auth por cookie, políticas y seed
├── appsettings.json                  # cadena de conexión (placeholders <>) y logging
├── appsettings.Development.json      # solo logging
├── Properties/launchSettings.json    # perfiles Kestrel (7274/5150) e IIS Express (17580/44380)
├── Controllers/
│   ├── HomeController.cs             # Login, Iniciar_Sesion, Index, Error
│   ├── AdministradorController.cs    # usuarios, proveedor, producto, auditoría
│   └── UsuarioController.cs          # venta e informe diario
├── Models/
│   ├── Usuario.cs  Rol.cs
│   ├── Producto.cs Proveedor.cs  RelacionProducProv.cs
│   ├── Venta.cs    RegistroAuditoria.cs
│   ├── ServiciosCompaniaRepuestos.cs # HashPassword/VerifyPassword (BCrypt), SHA-256 legado
│   └── SeedData.cs                   # roles + usuarios iniciales
├── Data/CompaniaRepuestosContext.cs
├── ViewModels/
│   ├── CrearProductoViewModel.cs
│   ├── CrearVentaViewModel.cs
│   └── InformeDiarioViewModel.cs
├── Views/
│   ├── Home/         Login.cshtml · Index.cshtml
│   ├── Administrador/ CrearUsuario · EditarUsuario · EliminarUsuario
│   │                  CrearProveedor · CrearProducto · Auditoria
│   ├── Usuario/      Venta.cshtml · GenerarInformeDiario.cshtml
│   ├── Shared/       _Layout.cshtml · _footer · Error · _ValidationScriptsPartial
│   └── _ViewStart.cshtml (Layout global) · _ViewImports.cshtml (tag helpers)
├── Migrations/                       # 2 migraciones + ModelSnapshot
└── wwwroot/                          # SB Admin 2: bootstrap/, jquery/, chart.js/,
                                      # datatables/, fontawesome-free/, css/, js/, img/
```

## Modelo de datos

Siete entidades mapeadas por EF Core (Data Annotations en cada modelo). Relaciones:

```mermaid
erDiagram
    ROL ||--o{ USUARIO : "idRol"
    USUARIO ||--o{ VENTA : "idUsuario"
    PRODUCTO ||--o{ VENTA : "idProducto"
    USUARIO ||--o{ REGISTROAUDITORIA : "idUsuario"
    PRODUCTO ||--o{ RELACIONPRODUCPROV : "idProducto"
    PROVEEDOR ||--o{ RELACIONPRODUCPROV : "idProveedor"
```

| Tabla | Clave | Campos relevantes | Notas |
| --- | --- | --- | --- |
| `Rol` | `idRol` | `nombreRol` (req., máx. 50) | Valores semilla: `Administrador` (1), `Usuario` (2) |
| `Usuario` | `idUsuario` | `nombreUsuario` (req., 3–100), `Correo` (req.), `contraseña` (req., mín. 8, `nvarchar(MAX)`), `idRol` → `Rol` | Sin índice único sobre `Correo` |
| `Producto` | `idProducto` | `cantidadProducto` (req.), `descripcion` (req., máx. 100), `modelo` (req., máx. 100), `valorVenta` (req., `double`) | El stock se decrementa en cada venta |
| `Proveedor` | `idProveedor` | `nombreProveedor` (req., 3–100), `telefono` (req., `int`), `correo` (req., máx. 50), `direccion` (req., máx. 50) | `telefono` es entero: no admite formato internacional ni ceros a la izquierda |
| `RelacionProducProv` | `idRelacion` | `precioUnitario` (req., `double` — precio de compra), `idProducto` → `Producto`, `idProveedor` → `Proveedor` | Tabla puente producto↔proveedor creada al dar de alta un producto |
| `Venta` | `idVenta` | `fechaVenta` (req.), `totalVenta` (req., `double`), `cantidadVendida` (req.), `idUsuario` → `Usuario`, `idProducto` → `Producto` | `totalVenta = valorVenta × cantidadVendida` calculado en el controlador |
| `RegistroAuditoria` | `idAuditoria` | `fechaAccion` (req.), `accionRealizada` (req., máx. 100), `idUsuario` → `Usuario` | Se crea en cada acción mutante importante |

> **Cambios de nombre de tablas:** en `CompaniaRepuestosContext.OnModelCreating` se fuerzan `Usuario` y `Rol`, pero el `ModelSnapshot` generado lista `Usuarios`/`Roles`. La segunda migración (`BaseDeDatosRecompuesta`) recrea/renombra esas tablas. Antes de desplegar en una base limpia, verificá que `dotnet ef database update` deje el esquema esperado (ver [Limitaciones](#limitaciones-y-deuda-técnica-conocida)).

## Autenticación, sesión y roles

### Login

- La página de login (`Views/Home/login.cshtml`, sin layout) envía `POST /Home/Iniciar_Sesion` con `correo`, `contrasena` y `recordar`.
- `ServiciosCompaniaRepuestos.IsUserLogin` busca al usuario por `Correo` y verifica la contraseña con **BCrypt** (`BCrypt.Net.BCrypt.Verify`). Si la verificación falla lanza una excepción que el controlador captura y traduce a «Correo o contraseña incorrectos».
- Si es válido, se crea una identidad con claims `Name` (nombre), `Actor` (es el `idUsuario` — de ahí se recupera el usuario en ventas/auditoría) y `Role` (`nombreRol`), y se firma la cookie `CompaniaRepuestosCookie` (30 min; persistente si se marcó «Recuérdame»).
- Tras el login redirige a `/Home/Index`. Sin sesión, cualquier ruta protegida redirige a `/Home/Login` (también `AccessDeniedPath` apunta ahí).

### Roles y permisos

Hay dos roles precargados (`Rol.idRol` 1 y 2). Las políticas `Administrador`/`Usuario` se definen en `Program.cs`, pero el control efectivo es:

- `AdministradorController` → `[Authorize(Policy = "Administrador")]` (todo el controlador).
- `UsuarioController` → `[Authorize]` genérico: **cualquier usuario autenticado** (también el Administrador) puede vender y generar el informe, aunque la política `Usuario` exista. El sidebar además muestra esos enlaces a ambos roles.

| Funcionalidad | Administrador (`idRol = 1`) | Usuario (`idRol = 2`) | Sin sesión |
| --- | :---: | :---: | :---: |
| Dashboard (`/Home/Index`) | ✅ | ✅ | ❌ → login |
| Crear / editar / eliminar usuarios | ✅ | ❌ | ❌ |
| Crear proveedor | ✅ | ❌ | ❌ |
| Crear producto (+ relación con proveedor) | ✅ | ❌ | ❌ |
| Ver auditoría | ✅ | ❌ | ❌ |
| Registrar venta | ✅ | ✅ | ❌ |
| Informe diario de ventas | ✅ | ✅ | ❌ |
| Cerrar sesión | ⚠️ No implementado (enlace/modal de la plantilla sin acción real) | ⚠️ | — |

## Rutas y funcionalidades

Enrutado convencional `{controller=Home}/{action=Login}/{id?}`. Formularios con tag helpers (`asp-controller` / `asp-action`), validación del lado servidor vía Data Annotations y mensajes con `ModelState`.

| Ruta | Método | Acción | Vista / comportamiento |
| --- | --- | --- | --- |
| `/` · `/Home/Login` | GET | `Home.Login` | Formulario de ingreso (layout nulo) |
| `/Home/Iniciar_Sesion` | POST | `Home.Iniciar_Sesion(correo, contrasena, recordar)` | Valida con BCrypt, crea cookie y redirige a `Index` |
| `/Home/Index` | GET `[Authorize]` | `Home.Index` | Dashboard de bienvenida |
| `/Home/Error` | GET | `Home.Error` | Vista de error con `RequestId` |
| `/Administrador/CrearUsuario` | GET / POST | `CrearUsuario` / `CrearUsuarioAsync(Usuario)` | Alta de usuario con `idRol` manual; auditoría «Crear Usuario» |
| `/Administrador/EditarUsuario` | GET / POST | `EditarUsuario(Usuario)` | Edición por `idUsuario` (nombre, correo, contraseña, rol); auditoría «Edito Usuario» |
| `/Administrador/EliminarUsuario` | GET / POST | `EliminarUsuario(int idUsuario)` | Baja por ID con confirmación JS; auditoría «Elimino Usuario» |
| `/Administrador/CrearProveedor` | GET / POST | `CrearProveedor(Proveedor)` | Alta de proveedor; auditoría «Crear Proveedor» |
| `/Administrador/CrearProducto` | GET / POST | `CrearProducto(CrearProductoViewModel)` | Alta de producto **y** de su `RelacionProducProv` (`idProveedor`, `precioUnitario`); auditoría «Creo Producto» |
| `/Administrador/Auditoria` | GET | `Auditoria()` | Tabla con fecha, acción y correo del usuario (`Include(u => u.Usuario)`) |
| `/Usuario/Venta` | GET / POST | `Venta(CrearVentaViewModel)` | Venta por `Producto.idProducto` + `Venta.cantidadVendida`; descuenta stock; auditoría «Crear Venta» |
| `/Usuario/GenerarInformeDiario` | GET | `GenerarInformeDiario()` | Ventas con `fechaVenta.Date == hoy`: `MontoTotalVentas` y diccionario repuesto → cantidad |

La navegación (sidebar de `Views/Shared/_Layout.cshtml`) muestra la sección *Admin* solo si `User.IsInRole("Administrador")` y la sección de ventas/informe tanto a Administrador como a Usuario.

## Flujos principales

### 1. Arranque y seed
Al iniciar, `Program.cs` llama a `SeedData.Initialize`: si ya existe algún rol, no hace nada; si la tabla está vacía, inserta `Administrador` (1) y `Usuario` (2) y dos cuentas con contraseña **BCrypt** (ver [Credenciales iniciales](#credenciales-iniciales-seed)).

### 2. Venta de repuestos
1. Se ingresa el ID del producto y la cantidad vendida (`Views/Usuario/Venta.cshtml`).
2. El controlador busca el producto; si no existe o la cantidad supera el stock, devuelve error de validación.
3. Calcula `totalVenta = valorVenta × cantidadVendida`, decrementa `Producto.cantidadProducto`, crea la `Venta` con `fechaVenta = DateTime.Now` y el usuario del claim `Actor`, y registra la auditoría «Crear Venta».
4. Redirige de vuelta a `/Usuario/Venta`.

> ⚠️ Detalle de implementación: el bloque de venta se ejecuta dentro de `if (!ModelState.IsValid)`. Como el formulario solo envía dos campos del `CrearVentaViewModel` (el resto de propiedades requeridas quedan inválidas), en la práctica el flujo entra por esa rama. Es frágil: cambiar el modelo de vista puede romper la venta (ver deuda técnica).

### 3. Informe diario
`UsuarioController.GenerarInformeDiario` toma las ventas de `DateTime.Today`, suma `totalVenta` y agrupa `cantidadVendida` por `Producto.descripcion` (`InformeDiarioViewModel`: `Fecha`, `MontoTotalVentas`, `RepuestosVendidos`). La vista solo muestra esos datos; no hay exportación a PDF/Excel.

### 4. Auditoría
Ambos controladores duplican el helper privado `CrearRegistroAuditoria(accion)`: lee el claim `Actor` (por defecto `1`), usa `DateTime.Now` y guarda el texto de la acción. Se invoca al crear/editar/eliminar usuarios, crear proveedores/productos y registrar ventas. El Administrador la consulta en `/Administrador/Auditoria`.

## Instalación y ejecución

### Requisitos

- **.NET SDK 6.0+** (el proyecto apunta a `net6.0`; con un SDK posterior también compila).
- **SQL Server** accesible (LocalDB, instancia local, Azure SQL o contenedor). Ejemplo opcional con Docker:
  ```bash
  docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=TuClaveFuerte1" \
    -p 1433:1433 --name compania-repuestos-sql \
    -d mcr.microsoft.com/mssql/server:2022-latest
  ```
- Herramienta EF Core CLI acorde a EF 7: `dotnet tool install --global dotnet-ef --version 7.0.17` (o `dotnet tool update --global dotnet-ef --version 7.0.17`).
- Visual Studio 2022 (17.7+) o VS Code con la extensión de C# si se prefiere IDE. **No requiere Node/npm**: los assets del frontend están versionados en `wwwroot/`.

### Pasos

1. **Clonar y restaurar paquetes**
   ```bash
   git clone <URL-del-repo> CompaniaRepuestos
   cd CompaniaRepuestos
   dotnet restore
   ```

2. **Crear la base de datos vacía** en SQL Server (ej. `CompaniaRepuestos`) con SSMS/Azure Data Studio o:
   ```sql
   CREATE DATABASE CompaniaRepuestos;
   ```

3. **Configurar la cadena de conexión** en `appsettings.json` (hoy contiene placeholders `<>`):
   ```json
   "ConnectionStrings": {
     "SqlServerConnection": "Server=localhost,1433;Database=CompaniaRepuestos;User Id=sa;Password=TuClave;Trust Server Certificate=true"
   }
   ```
   Mantené `Trust Server Certificate=true` (recomendación del propio archivo) y no commitees credenciales reales: en su lugar usá la variable de entorno `ConnectionStrings__SqlServerConnection` (ver [Configuración](#configuración)).

4. **Aplicar migraciones** (crea las 7 tablas e índices de FK):
   ```bash
   dotnet ef database update
   ```
   En Visual Studio también funciona `Update-Database` desde la consola del Administrador de paquetes NuGet.

5. **Ejecutar**
   ```bash
   dotnet run
   ```
   o F5 en Visual Studio. Perfiles definidos en `Properties/launchSettings.json`:
   - Kestrel (proyecto): `https://localhost:7274` y `http://localhost:5150`, navegador automático, `ASPNETCORE_ENVIRONMENT=Development`.
   - IIS Express: `http://localhost:17580` (SSL `44380`).

6. **Ingresar** con las cuentas del seed (abajo). Al arrancar, el seed crea roles y usuarios solo si `Rol` está vacía.

### Verificar la instalación

```bash
dotnet build                          # debe compilar sin errores
curl -k https://localhost:7274/       # redirige al login
```
Si el certificado de desarrollo no es de confianza: `dotnet dev-certs https --trust` (Windows/macOS).

## Configuración

| Clave / archivo | Descripción |
| --- | --- |
| `ConnectionStrings:SqlServerConnection` (`appsettings.json`) | Cadena SQL Server en formato `Server=...;Database=...;User Id=...;Password=...;Trust Server Certificate=true`. Reemplazar los placeholders `<>` del repo |
| Variable de entorno `ConnectionStrings__SqlServerConnection` | Sobreescribe la cadena anterior sin tocar archivos (recomendado en producción) |
| `ASPNETCORE_ENVIRONMENT` | `Development` por defecto en los perfiles de launch; en producción activa el handler de errores `/Home/Error` y HSTS |
| `Logging` (ambos `appsettings*.json`) | Nivel por defecto `Information`, `Microsoft.AspNetCore` en `Warning` |
| `AllowedHosts` | `*` en el `appsettings.json` actual |
| Cookie `CompaniaRepuestosCookie` (`Program.cs`) | `LoginPath`/`AccessDeniedPath = /Home/Login`, expiración 30 min (salvo «Recuérdame») |

## Credenciales iniciales (seed)

Creadas por `Models/SeedData.cs` la primera vez que arranca la aplicación contra una base con `Rol` vacía. La contraseña se guarda hasheada con BCrypt.

| Rol | Nombre | Correo | Contraseña |
| --- | --- | --- | --- |
| Administrador (`idRol = 1`) | Daniel Caicedo | `danieleduaedo13@gmail.com` | `12345678` |
| Usuario (`idRol = 2`) | usuario | `usuario@gmail.com` | `12345678` |

> ⚠️ **Seguridad:** son credenciales débiles y públicas en el código fuente. Cambialas apenas ingreses (edición de usuario) o insertá tus propias cuentas antes de exponer la app. El seed **no vuelve a ejecutarse** si ya existe cualquier rol: si borrás los usuarios pero no los roles, las cuentas iniciales no se recrean.

## Publicación en producción

```bash
dotnet publish -c Release -o ./publish
# variables mínimas equivalentes
export ASPNETCORE_ENVIRONMENT=Production
export ConnectionStrings__SqlServerConnection="Server=...;Database=...;User Id=...;Password=...;Trust Server Certificate=true"
dotnet ./publish/CompaniaRepuestos.dll
```

- Detrás de IIS o de un reverse proxy con HTTPS terminado; la app redirige a HTTPS (`UseHttpsRedirection`) y activa HSTS fuera de Development.
- La base debe tener las migraciones aplicadas (`dotnet ef database update --environment Production`) antes del primer arranque.
- Revisar las limitaciones de seguridad/hashing listadas abajo antes de cualquier despliegue real.

## Solución de problemas

| Síntoma | Causa probable | Solución |
| --- | --- | --- |
| `SqlException` al arrancar / login imposible | Cadena con placeholders `<>`, servidor caído o base inexistente | Completar `SqlServerConnection`, crear la DB y aplicar migraciones (`dotnet ef database update`) |
| Error de certificado SSL al conectar | Falta `Trust Server Certificate=true` | Agregar ese sufijo a la cadena |
| La app levanta pero no deja ingresar | El seed no corrió porque faltaban tablas | Ejecutar las migraciones y reiniciar; el seed crea roles/usuarios solo con `Rol` vacía |
| `dotnet ef` no reconocido | Falta la herramienta global | `dotnet tool install -g dotnet-ef --version 7.0.17` |
| Error de certificado HTTPS en el navegador | Certificado de desarrollo no confiado | `dotnet dev-certs https --trust` |
| Puerto en uso (7274/5150/17580) | Otra instancia levantada | Liberar el puerto o editar `applicationUrl` en `Properties/launchSettings.json` |
| «Correo o contraseña incorrectos» con usuario creado por el Administrador | Ver deuda técnica: alta/edición guardan `contraseña` sin hashear y el login verifica BCrypt | Usar cuentas del seed o corregir el hashing al crear/editar (ver abajo) |
| Informe diario vacío | Solo incluye ventas con `fechaVenta` de **hoy** (fecha local del servidor) | Registrar una venta en el día o revisar la zona horaria del servidor |
| Tras crear usuario/producto/proveedor, error 404 | Redirects a `Index` de controladores que no tienen esa acción (`Administrador/Index`, `Proveedor/Index`) | Navegar manualmente al Dashboard; ver deuda técnica |

## Limitaciones y deuda técnica conocida

Documentadas para que quien mantenga el proyecto no las descubra por accidente:

1. **Hashing inconsistente de contraseñas:** el seed y el login usan BCrypt, pero `CrearUsuario`/`EditarUsuario` guardan `Usuario.contraseña` tal como llega del formulario (texto plano), por lo que esos usuarios no podrán iniciar sesión. Además existe código legado SHA-256 (`CifrarContraseña`/`comprobarContraseña`, este último con doble hash y sin uso) que convendría eliminar.
2. **Venta acoplada a `ModelState` inválido:** la lógica corre bajo `if (!ModelState.IsValid)`; funciona por los campos no enviados del viewmodel, pero es frágil ante cambios de validación.
3. **Redirects a destinos inexistentes:** varios POST redirigen a `Index` en `AdministradorController` (sin acción `Index`) y `CrearProveedor` a un controlador `Proveedor` inexistente → 404 tras guardar. El alta de usuario se llama `CrearUsuarioAsync`, distinto del `asp-action="CrearUsuario"` del formulario.
4. **Sin pantallas de listado** de usuarios, productos ni proveedores: las altas se cargan por ID manual (rol, proveedor, producto) sin desplegables, salvo el intento parcial de `SelectList` en un camino de error.
5. **Sin cierre de sesión:** el modal «Logout» de SB Admin 2 enlaza a `login.html` (inexistente); no hay endpoint `SignOut`.
6. **Sin transacciones:** producto+relación, venta+stock y auditoría se guardan con múltiples `SaveChanges` separados; un fallo intermedio deja datos parciales e inconsistentes.
7. **Sin tests** ni pipeline CI; el `ILogger` inyectado en `Administrador`/`Usuario` está tipado como `HomeController` (y no se usa).
8. **Tipos mejorables:** dinero y precios como `double` (sugerido `decimal`), `telefono` como `int`, auditoría con `DateTime.Now` local.
9. **Migraciones vs. snapshot:** `OnModelCreating` fuerza tablas `Usuario`/`Rol` pero el snapshot refleja `Usuarios`/`Roles`; validar el esquema en una base limpia puede requerir corregir/regenerar migraciones.
10. **`.csproj` ruidoso:** incluye cientos de `<None Include>` de `wwwroot` y rutas absolutas de Windows (`C:\Users\ADMIN\.nuget\...`) heredadas de Visual Studio; inocuo pero ensucia el archivo.
11. **Textos de plantilla:** quedan títulos y enlaces en inglés de SB Admin 2 («Dashboard», «Back to List», links *Edit/Details/Delete* de la vista de auditoría generada por scaffolding, sin acciones asociadas) y algunas rutas relativas `vendor/...` rotas en vistas puntuales.
12. **Errores genéricos:** los `catch` capturan `Exception` y muestran mensajes poco específicos; el intento de login con contraseña incorrecta depende de una excepción para mostrar el error.

## Desarrollo

- **Nueva migración** tras tocar un modelo:
  ```bash
  dotnet ef migrations add NombreDelCambio
  dotnet ef database update
  dotnet ef migrations list        # ver migraciones aplicadas/disponibles
  dotnet ef dbcontext script       # SQL resultante (útil para revisión/despliegue)
  ```
- **Convenciones actuales:** nombres en español en dominio (`nombreUsuario`, `cantidadProducto`, `fechaVenta`) mezclados con el inglés del framework; entidades con Data Annotations (`[Key]`, `[Required]`, `[StringLength]`, `[ForeignKey]`); vistas fuertemente tipadas con su modelo/viewmodel; toda acción mutante debería registrar auditoría con `CrearRegistroAuditoria`.
- **Al agregar un rol nuevo:** insertarlo en `Rol`, definir su política en `Program.cs` y condicionar el sidebar en `_Layout.cshtml` con `User.IsInRole(...)`.
- **Comandos frecuentes:**
  ```bash
  dotnet restore && dotnet build && dotnet run     # ciclo completo
  dotnet watch run                                 # recarga en desarrollo
  dotnet publish -c Release -o ./publish           # publicación
  ```

---

*README generado a partir del código fuente del repositorio (controladores, modelos, `Program.cs`, migraciones y vistas). Si el código cambia, conviene actualizar sobre todo credenciales del seed, rutas y la sección de deuda técnica.*
