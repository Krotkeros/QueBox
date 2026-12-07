# QueBox

![QueBox 3D box example](https://github.com/Krotkeros/QueBox/blob/main/cat_box.png)

QueBox is a web application for creating, visualizing, and saving custom 3D box designs. A user can register or log in, configure the length, height, and width of a box, place decorative images on its vertical surfaces, and keep the designs associated with their account.

## Features

- User registration and login.
- Authenticated access to each user's saved designs.
- Creation and deletion of box designs.
- Editable design name, length, height, and width.
- Four model surfaces for decorative images:
  - Capa 1: right X surface.
  - Capa 2: front Y surface.
  - Capa 3: left X surface.
  - Capa 4: back Y surface.
- Interactive 3D rendering with Plotly.
- Image dimensions and URL editing for each decorative image.
- Automatic grayscale conversion of remote image URLs for the 3D surface.

## Technologies

| Area | Technology |
| --- | --- |
| Front end | Blazor WebAssembly, Razor components, Bootstrap |
| 3D visualization | Plotly.Blazor |
| Image processing | SixLabors.ImageSharp |
| REST API | ASP.NET Core 9 Web API |
| API documentation | Swagger / Swashbuckle |
| Data access | Entity Framework Core and Dapper / Dapper.Contrib |
| Database | Microsoft SQL Server |
| Authentication state | ASP.NET Core Blazor authorization components |
| Solution framework | .NET 9 for the web/API projects; .NET Standard 2.1 for shared and data projects |

## Box Modeling

Each design is modeled by the `Diseno` entity:

```text
Diseno
├── Largo  (length)
├── Alto   (height)
└── Ancho  (width)
```

The SQL database contains four `Capa` records for every new design. This is performed by the `TR_Diseno_AfterInsert` trigger in `QueBox.DataBase/database.sql`. Each layer belongs to one design and has a number from 1 to 4.

```text
Usuario
  └── Diseno
        ├── Largo
        ├── Alto
        ├── Ancho
        ├── Capa 1
        ├── Capa 2
        ├── Capa 3
        ├── Capa 4
        └── ImagenDecorativa (zero or more per layer)
```

A decorative image stores:

- `Url`: the source image URL.
- `Ancho`: image width on the surface.
- `Alto`: image height on the surface.
- `Id_Capa`: the layer where the image is placed.

The 3D view creates Plotly `Surface` traces with `Largo`, `Alto`, and `Ancho` as coordinate limits. The X and Y surfaces form the box sides, while the Z surface forms the base. Remote images are downloaded and converted to grayscale pixel matrices by `Mathy`, then mapped onto the corresponding surface.

The interactive Plotly chart supports changing the camera angle and exploring the resulting 3D model in the browser.

## Project Structure

```text
QueBox/
├── QueBox/                  # ASP.NET Core REST API
│   ├── Controllers/         # API endpoints
│   ├── Contexts/            # Entity Framework database context
│   └── Program.cs           # API, CORS, Swagger, and dependency setup
├── QueBox.Web/              # Blazor WebAssembly client
│   ├── Auth/                # Custom authentication state provider
│   ├── Layout/              # Shared layout and navigation
│   ├── Pages/               # Login, registration, design, and box pages
│   ├── Services/            # HTTP services and 3D/image calculations
│   └── wwwroot/             # Static assets, Bootstrap, CSS, and images
├── QueBox.Models/           # Usuario, Diseno, Capa, and ImagenDecorativa entities
├── QueBox.Query/            # Dapper query interfaces and implementations
├── QueBox.Repository/        # Repository interfaces and implementations
├── QueBox.Services/         # Shared services project
├── QueBox.DataBase/         # SQL Server database script
└── QueBox.sln               # Visual Studio solution
```

The application uses a layered flow:

```text
Blazor pages
  -> web HTTP services
  -> ASP.NET Core controllers
  -> repositories and Dapper queries
  -> SQL Server
```

The entity classes are also shared with the WebAssembly client and are included in both the API and client projects.

## Database Setup

1. Install Microsoft SQL Server or SQL Server Express.
2. Run [QueBox.DataBase/database.sql](QueBox.DataBase/database.sql) to create the `QueBox` database and tables.
3. Verify the SQL connection in [QueBox/appsettings.json](QueBox/appsettings.json). The default uses Windows integrated security:

```json
"Server=localhost;Integrated Security=True;Initial Catalog=QueBox;TrustServerCertificate=True"
```

The SQL script creates:

- `Usuario`
- `Diseno`
- `Capa`
- `ImagenDecorativa`
- `TR_Diseno_AfterInsert`

## Running the Project

The solution contains separate API and WebAssembly applications. Run both projects, using the configured ports.

### 1. Start the API

```powershell
dotnet run --project .\QueBox\QueBox.csproj
```

The API uses `http://localhost:5142` for the HTTP launch profile and provides Swagger in development mode.

### 2. Start the Blazor WebAssembly client

```powershell
dotnet run --project .\QueBox.Web\QueBox.Web.csproj
```

The client uses `http://localhost:5128` by default. Its API base address is currently configured as `http://localhost:5142` in [QueBox.Web/Program.cs](QueBox.Web/Program.cs).

When developing in Visual Studio, open `QueBox.sln` and configure both `QueBox` and `QueBox.Web` as startup projects.

## Main Resources

- [QueBox.Web/Pages/Home.razor](QueBox.Web/Pages/Home.razor): application landing page.
- [QueBox.Web/Pages/Caja.razor](QueBox.Web/Pages/Caja.razor): box dimensions, layers, images, and 3D rendering.
- [QueBox.Web/Pages/Disenos.razor](QueBox.Web/Pages/Disenos.razor): saved-design management.
- [QueBox.DataBase/database.sql](QueBox.DataBase/database.sql): database schema and automatic layer trigger.

## Meaning of QueBox

"Que" means "what" in Spanish. The name evokes the expression "¡Qué caja!" ("What a box!"), reflecting the surprised reaction a user should have when transforming an idea into a customized 3D box.

