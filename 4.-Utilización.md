## 4. Utilización del Framework: Construyendo el GuestBook

En esta sección detallamos la implementación del proyecto GuestBook, integrando una base de datos PostgreSQL y estableciendo la comunicación entre los servicios de la aplicación.

### Definición del Modelo de Datos (`GuestBookApp.Core`)

En el proyecto `GuestBookApp.Core`, se definirá el modelo de datos para las entradas del libro de firmas y el `DbContext` de Entity Framework Core.

1. **Modelo `GuestBookEntry`:** Cree un archivo `GuestBookEntry.cs` en `GuestBookApp.Core` con la siguiente estructura:
        
    ```C#
    using System;
    using System.ComponentModel.DataAnnotations;
    
    namespace GuestBookApp.Core.Models
    {
        public class GuestBookEntry
        {
            [Key]
            public int Id { get; set; }
            public string Name { get; set; } = string.Empty;
            public DateTime Date { get; set; } = DateTime.UtcNow;
            public string Comment { get; set; } = string.Empty;
        }
    }
    ```
    
2. **Paquetes NuGet de Entity Framework Core:** Añada los siguientes paquetes NuGet al proyecto `GuestBookApp.Core`:
    
    - `Microsoft.EntityFrameworkCore`
    - `Npgsql.EntityFrameworkCore.PostgreSQL`        
    - `Microsoft.EntityFrameworkCore.Design`
    - `Microsoft.EntityFrameworkCore.Tools`
    
    Esto se puede hacer a través de la CLI de.NET en el directorio de `GuestBookApp.Core`:
    
    ```bash
    dotnet add package Microsoft.EntityFrameworkCore
    dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
    dotnet add package Microsoft.EntityFrameworkCore.Design
    dotnet add package Microsoft.EntityFrameworkCore.Tools
    ```
    
3. **`GuestBookDbContext`:** Cree un archivo `GuestBookDbContext.cs` en `GuestBookApp.Core` para definir el contexto de la base de datos:
    
   ```c#
    using Microsoft.EntityFrameworkCore;
    using GuestBookApp.Core.Models;
    
    namespace GuestBookApp.Core.Data
    {
        public class GuestBookDbContext : DbContext
        {
            public GuestBookDbContext(DbContextOptions<GuestBookDbContext> options) : base(options) { }
    
            public DbSet<GuestBookEntry> GuestBookEntries { get; set; }
    
            protected override void OnModelCreating(ModelBuilder modelBuilder)
            {
                // Sembrado de datos iniciales (ver sección de sembrado de datos)
                //...
            }
        }
    }
    ```


### Integración de PostgreSQL con.NET Aspire

Una de las capacidades más potentes de .NET Aspire es su habilidad para abstraer la infraestructura para el desarrollo local. Esto significa que, para incorporar una base de datos como PostgreSQL, no es necesario instalarla manualmente en la máquina local ni gestionar sus contenedores Docker directamente. En su lugar, el desarrollador simplemente declara la necesidad de una base de datos PostgreSQL en el proyecto `AppHost`, y Aspire se encarga de aprovisionarla (generalmente como un contenedor Docker) y de inyectar la cadena de conexión correcta en los servicios dependientes. Esta abstracción es invaluable, ya que permite un ciclo de desarrollo interno mucho más rápido y centrado en la lógica de negocio, en lugar de en la configuración de la infraestructura.  

1. **Agregar dependencia** en `GuestBookApp.AppHost`: Debemos agregar la dependencia en el proyecto de AppHost:

	```bash
	dotnet add package Aspire.Hosting.PostgreSQL
```

1. **Modificar `GuestBookApp.AppHost/Program.cs`:** Añadiremos el servidor PostgreSQL y la base de datos `guestbookdb` al modelo de aplicación distribuida.
    
    ```c#
    var builder = DistributedApplication.CreateBuilder(args);
    
    // Añade un servidor PostgreSQL y una base de datos llamada "guestbookdb"
    var postgres = builder.AddPostgres("postgres");
    var guestBookDb = postgres.AddDatabase("guestbookdb");
    
    
    // Registra el proyecto de la API y le añade una referencia a la base de datos
    var apiservice = builder.AddProject<Projects.GuestBookApp_Api>("apiservice")
                      .WithReference(guestBookDb); // La API depende de la base de datos
    
    // Registra el proyecto de la interfaz de usuario y le añade una referencia a la API
    var webui = builder.AddProject<Projects.GuestBookApp_WebUI>("webui")
                      .WithReference(api);
    
    builder.Build().Run();
    ```
    

### Configuración de Entity Framework Core en la API (`GuestBookApp.ApiService`)

Ahora, el proyecto `GuestBookApp.Api` necesita configurarse para usar `GuestBookDbContext` con PostgreSQL y la cadena de conexión proporcionada por Aspire.

1. **Añadir Referencia de Proyecto:** Asegúrese de que `GuestBookApp.ApiService` referencia a `GuestBookApp.Core`.
    
2. **Configurar `DbContext` en `GuestBookApp.ApiService/Program.cs`:** Aspire inyecta automáticamente la cadena de conexión correcta a través de su mecanismo de descubrimiento de servicios. Para que la API se conecte a la base de datos PostgreSQL orquestada por Aspire, se debe configurar Entity Framework Core para usar la cadena de conexión con el patrón `https+http://<nombre-servicio>/`.  
    
    En `GuestBookApp.ApiService/Program.cs`, añada la configuración del `DbContext` antes de `builder.Build()`:
    
    ```C#
    using GuestBookApp.Core.Data;
    using Microsoft.EntityFrameworkCore;
    
    var builder = WebApplication.CreateBuilder(args);
    
    //... (otras configuraciones, como AddServiceDefaults())
    
    // Configura el DbContext para usar PostgreSQL con la cadena de conexión de Aspire
    builder.Services.AddDbContext<GuestBookDbContext>(options =>
        options.UseNpgsql(builder.Configuration.GetConnectionString("guestbookdb"))); // "guestbookdb" es el nombre del recurso de base de datos definido en AppHost
    
    //... (resto de configuraciones)
    ```
    
3. **Aplicar Migraciones de EF Core:** Desde el directorio de solución que contiene al proyecto `GuestBookApp.ApiService` y al proyecto `GuestBookApp.Core`, ejecute los siguientes comandos para crear la migración inicial y aplicar el esquema de la base de datos:
    
    ```bash
    dotnet tool install --global dotnet-ef
    dotnet ef migrations add InitialCreate -p GuestBookApp.Core -s GuestBookApp.ApiService
    dotnet ef database update -p GuestBookApp.Core -s GuestBookApp.ApiService
    ```
    
    El parámetro `-p` especifica el proyecto que contiene el `DbContext` (GuestBookApp.Core), y `-s` especifica el proyecto de inicio (GuestBookApp.Api) para que EF Core pueda encontrar la configuración del `DbContext`.
    
    Cuidado aquí, ya que obtendremos un error al actualizar la base de datos porque no existe en tiempo de diseño, ni tampoco cadena de conexión, ya que esas las provee Aspire en tiempo de ejecución.
    
    Para solventar este problema, la mejor práctica en Aspire es aplicar las migraciones de Entity Framework Core al inicio de la aplicación, utilizando un servicio de migración dedicado. Esto asegura que la base de datos se inicialice y se actualice cada vez que la aplicación se inicie, lo cual es requerido en entornos contenerizados donde las bases de datos pueden ser efímeras.
    
    Vamos a crear un servicio de migración dedicado.
	
### 1. Crear un Servicio de Migración Dedicado

Añade un nuevo proyecto de tipo "Worker Service" a tu solución. Este servicio será el encargado de ejecutar las migraciones.

- **Desde la CLI de.NET (en el directorio de la solución):**
    
    ```bash
    dotnet new worker -n GuestBookApp.MigrationService -f "net8.0"
    dotnet sln add GuestBookApp.MigrationService
    ```
    
- **Añadir referencias de proyecto:** Asegúrate de que `GuestBookApp.MigrationService` referencia a `GuestBookApp.Core` (donde está tu `DbContext`) y a `GuestBookApp.ServiceDefaults`.
    
    ```bash
    dotnet add GuestBookApp.MigrationService reference GuestBookApp.Core
    dotnet add GuestBookApp.MigrationService reference GuestBookApp.ServiceDefaults
    ```
    
- **Añadir paquete NuGet de Aspire para PostgreSQL y EF Core Tools:** Navega al directorio de `GuestBookApp.MigrationService` y añade los paquetes necesarios:
    
    ```bash
    cd GuestBookApp.MigrationService
    dotnet add package Aspire.Npgsql.EntityFrameworkCore.PostgreSQL
    dotnet add package Microsoft.EntityFrameworkCore.Tools # Importante para evitar fallos silenciosos
    ```
    

#### 2. Configurar el Servicio de Migración

Modifica los archivos `Program.cs` y `Worker.cs` en el proyecto `GuestBookApp.MigrationService`.

- **`GuestBookApp.MigrationService/Program.cs`:** Este archivo configurará el `DbContext` para el servicio de migración y registrará el `Worker` como un servicio alojado.
    
    ```C#
    using GuestBookApp.Core.Data; // Asegúrate de que este namespace apunte a tu DbContext
    using GuestBookApp.MigrationService;
    using Microsoft.EntityFrameworkCore; // Necesario para AddDbContext
    
    var builder = Host.CreateApplicationBuilder(args);
    
    builder.AddServiceDefaults(); // Configuración por defecto de Aspire
    
    // Configura el DbContext para usar PostgreSQL con la cadena de conexión de Aspire
    // "guestbookdb" es el nombre del recurso de base de datos definido en AppHost
    builder.AddNpgsqlDbContext<GuestBookDbContext>("guestbookdb");
    
    builder.Services.AddHostedService<Worker>();
    
    var host = builder.Build();
    host.Run();
    ```
    
    **Nota:** `builder.AddNpgsqlDbContext<GuestBookDbContext>("guestbookdb")` es un método de extensión de Aspire que simplifica la configuración del `DbContext` con la cadena de conexión proporcionada por el `AppHost`.  
    
- **`GuestBookApp.MigrationService/Worker.cs`:** Este `Worker` ejecutará las migraciones y el sembrado de datos al inicio.
    
    ```C#
    using OpenTelemetry.Trace;
    using System.Diagnostics;
    using Microsoft.EntityFrameworkCore;
    using Microsoft.Extensions.DependencyInjection;
    using Microsoft.Extensions.Hosting;
    using GuestBookApp.Core.Data; // Asegúrate de que este namespace apunte a tu DbContext
    using GuestBookApp.Core.Models; // Asegúrate de que este namespace apunte a tus modelos
    
    namespace GuestBookApp.MigrationService;
    
    public class Worker(
        IServiceProvider serviceProvider,
        IHostApplicationLifetime hostApplicationLifetime) : BackgroundService
    {
        public const string ActivitySourceName = "Migrations";
        private static readonly ActivitySource s_activitySource = new(ActivitySourceName);
    
        protected override async Task ExecuteAsync(CancellationToken cancellationToken)
        {
            using var activity = s_activitySource.StartActivity("Migrating database", ActivityKind.Client);
            try
            {
                using var scope = serviceProvider.CreateScope();
                var dbContext = scope.ServiceProvider.GetRequiredService<GuestBookDbContext>();
    
                // Aplica las migraciones pendientes
                await RunMigrationAsync(dbContext, cancellationToken);
    
                // Sembrado de datos (si no lo haces en OnModelCreating con HasData)
                // Si ya lo haces en OnModelCreating con HasData, puedes omitir esta llamada
                await SeedDataAsync(dbContext, cancellationToken);
            }
            catch (Exception ex)
            {
                activity?.RecordException(ex);
                throw;
            }
            hostApplicationLifetime.StopApplication(); // Detiene el worker una vez completado
        }
    
        private static async Task RunMigrationAsync(GuestBookDbContext dbContext, CancellationToken cancellationToken)
        {
            var strategy = dbContext.Database.CreateExecutionStrategy();
            await strategy.ExecuteAsync(async () =>
            {
                // Ejecuta la migración dentro de una transacción para mayor seguridad
                await dbContext.Database.MigrateAsync(cancellationToken);
            });
        }
    
        private static async Task SeedDataAsync(GuestBookDbContext dbContext, CancellationToken cancellationToken)
        {
            // Solo si no hay entradas existentes, para evitar duplicados en cada inicio
            if (!await dbContext.GuestBookEntries.AnyAsync(cancellationToken))
            {
                var strategy = dbContext.Database.CreateExecutionStrategy();
                await strategy.ExecuteAsync(async () =>
                {
                    // Sembrar datos iniciales (ejemplo, si no usas HasData en OnModelCreating)
                    await using var transaction = await dbContext.Database.BeginTransactionAsync(cancellationToken);
                    dbContext.GuestBookEntries.AddRange(
                        new GuestBookEntry { Name = "Alice Smith", Date = DateTime.UtcNow.AddDays(-5), Comment = "¡Qué gran libro de firmas! Me encanta." },
                        new GuestBookEntry { Name = "Bob Johnson", Date = DateTime.UtcNow.AddDays(-3), Comment = "Excelente iniciativa. ¡Saludos desde la red!" },
                        new GuestBookEntry { Name = "Charlie Brown", Date = DateTime.UtcNow.AddDays(-1), Comment = "He dejado mi huella digital aquí. ¡Gracias!" }
                    );
                    await dbContext.SaveChangesAsync(cancellationToken);
                    await transaction.CommitAsync(cancellationToken);
                });
            }
        }
    }
    ```
    
    **Nota sobre el sembrado de datos:** Si ya estás utilizando el método `HasData` en `OnModelCreating` de tu `GuestBookDbContext` (como se describe en el tutorial), la llamada a `SeedDataAsync` en el `Worker.cs` puede ser redundante o incluso causar errores si los IDs de los datos sembrados se duplican. El método `HasData` es la forma preferida de sembrar datos con migraciones de EF Core. Si usas  `HasData`, puedes eliminar la lógica de `SeedDataAsync` de este `Worker` o adaptarla para sembrar datos que no sean parte de las migraciones.
    

#### 3. Orquestar el Servicio de Migración en el `AppHost`

Ahora, el proyecto `GuestBookApp.AppHost` debe ser modificado para iniciar el servicio de migración antes que la API, asegurando que la base de datos esté lista.

- **`GuestBookApp.AppHost/Program.cs`:** Añade el servicio de migración y asegúrate de que la API espere a que las migraciones se completen.
    
    ```C#
    var builder = DistributedApplication.CreateBuilder(args);
    
    // Añade un servidor PostgreSQL y una base de datos llamada "guestbookdb"
    var postgres = builder.AddPostgres("postgres");
    var guestBookDb = postgres.AddDatabase("guestbookdb");
    
    // Registra el proyecto de migración y le añade una referencia a la base de datos
    // y espera a que la base de datos esté lista
    var migrations = builder.AddProject<Projects.GuestBookApp_MigrationService>("migrations")
       .WithReference(guestBookDb)
       .WaitFor(guestBookDb); // Espera a que el recurso de la DB esté listo
    
    // Registra el proyecto de la API y le añade referencias a la base de datos y al servicio de migración
    // y espera a que el servicio de migración complete su tarea
    var api = builder.AddProject<Projects.GuestBookApp_Api>("apiservice")
                     .WithReference(guestBookDb)
                     .WithReference(migrations) // La API depende del servicio de migración
                     .WaitForCompletion(migrations); // Espera a que las migraciones terminen 
    
    // Registra el proyecto de la interfaz de usuario y le añade una referencia a la API
    var webui = builder.AddProject<Projects.GuestBookApp_WebUI>("webfrontend")
                     .WithReference(apiService);
    
    builder.Build().Run();
    ```
    
    **Importante:** Si el código no puede resolver el proyecto de servicio de migración, añade una referencia a él en el proyecto `AppHost`:
    
    ```bash
    dotnet add GuestBookApp.AppHost reference GuestBookApp.MigrationService
    ```
    

Con esto, cuando ejecutes `dotnet run --project GuestBookApp.AppHost`, Aspire:

1. Iniciará el contenedor de PostgreSQL.
    
2. Una vez que PostgreSQL esté listo, iniciará el `GuestBookApp.MigrationService`.
    
3. El `MigrationService` se conectará a la base de datos (cuya cadena de conexión es proporcionada por Aspire) y aplicará todas las migraciones pendientes, incluyendo el sembrado de datos.
    
4. Una vez que el `MigrationService` haya terminado, Aspire iniciará el `GuestBookApp.Api` y el `GuestBookApp.WebUI`.
    

Este enfoque es la forma robusta y "nativa de la nube" de manejar las migraciones de bases de datos en un entorno Aspire, garantizando que la aplicación siempre tenga un esquema de base de datos actualizado y datos iniciales al arrancar.

### Implementación de la API (`GuestBookApp.ApiServices`)

El proyecto `GuestBookApp.ApiService` contendrá los endpoints para gestionar las entradas del GuestBook.

1. **Modificar `GuestBookApp.ApiService/Program.cs`:** Añada los endpoints para obtener y añadir firmas. Asegúrese de que el `DbContext` se inyecte correctamente.
    
    ```C#
    using GuestBookApp.Core.Data;
    using GuestBookApp.Core.Models;
    using Microsoft.EntityFrameworkCore;
    
    var builder = WebApplication.CreateBuilder(args);
    
    builder.AddServiceDefaults(); // Configuración por defecto de Aspire
    
    builder.Services.AddDbContext<GuestBookDbContext>(options =>
        options.UseNpgsql(builder.Configuration.GetConnectionString("guestbookdb")));
    
    var app = builder.Build();
    
    app.MapDefaultEndpoints(); // Mapea endpoints de Aspire (health checks, etc.)
    
    // Endpoint para obtener todas las firmas
    app.MapGet("/guestbook", async (GuestBookDbContext db) =>
    {
        return await db.GuestBookEntries.ToListAsync();
    });
    
    // Endpoint para añadir una nueva firma
    app.MapPost("/guestbook", async (GuestBookEntry entry, GuestBookDbContext db) =>
    {
        entry.Date = DateTime.UtcNow; // Asegura la fecha actual
        db.GuestBookEntries.Add(entry);
        await db.SaveChangesAsync();
        return Results.Created($"/guestbook/{entry.Id}", entry);
    });
    
    app.Run();
    ```
    

### Implementación de la UI Web (`GuestBookApp.Web`)

El proyecto `GuestBookApp.Web` será la interfaz de usuario para el GuestBook, permitiendo añadir y visualizar firmas.

1. **Añadir Referencia de Proyecto:** Asegúrese de que `GuestBookApp.Web` referencia a `GuestBookApp.Api` y `GuestBookApp.Core`.
    
2. **Configurar `HttpClient` para el Descubrimiento de Servicios:** En `GuestBookApp.Web/Program.cs`, configure un `HttpClient` que utilizará el descubrimiento de servicios de Aspire para comunicarse con la API. Aspire configura automáticamente `HttpClient` para resolver las direcciones de los servicios por su nombre lógico.  
    
    ```C#
    var builder = WebApplication.CreateBuilder(args);
    
    builder.AddServiceDefaults(); // Configuración por defecto de Aspire
    
    // Configura HttpClient para comunicarse con la API usando el nombre de servicio "api"
    builder.Services.AddHttpClient<GuestBookApiClient>(client =>
    {
        // "api" es el nombre del proyecto de la API definido en GuestBookApp.AppHost
        client.BaseAddress = new Uri("https+http://api/");
    });
    
    //... (resto de configuraciones)
    
    var app = builder.Build();
    //...
    app.Run();
    ```
    
    Cree una clase `GuestBookApiClient` en `GuestBookApp.Web` para encapsular las llamadas a la API:
    
    ```C#
    using GuestBookApp.Core.Models;
    using System.Net.Http.Json;
    
    namespace GuestBookApp.WebUI.Services
    {
        public class GuestBookApiClient
        {
            private readonly HttpClient _httpClient;
    
            public GuestBookApiClient(HttpClient httpClient)
            {
                _httpClient = httpClient;
            }
    
            public async Task<List<GuestBookEntry>?> GetGuestBookEntriesAsync()
            {
                return await _httpClient.GetFromJsonAsync<List<GuestBookEntry>>("/guestbook");
            }
    
            public async Task<GuestBookEntry?> AddGuestBookEntryAsync(GuestBookEntry entry)
            {
                var response = await _httpClient.PostAsJsonAsync("/guestbook", entry);
                response.EnsureSuccessStatusCode();
                return await response.Content.ReadFromJsonAsync<GuestBookEntry>();
            }
        }
    }
    ```
    
3. **Crear el Formulario y la Página de Visualización:** Utilizaremos razor pages porque estamos ante una solución de tipo Blazor.
    
    - **Página para Añadir Firmas (`Pages/GuestBookForm.razor`):** Cree un formulario para que los usuarios puedan introducir su nombre, comentario y añadir una nueva firma.  
        
        ```html
@page "/addentry"
@inject GuestBookApiClient ApiClient
@inject NavigationManager Navigation
@using GuestBookApp.Core.Models
@using GuestBookApp.Web.Services
@rendermode InteractiveServer

<PageTitle>Añadir Firma</PageTitle>

<h1>Añadir una nueva firma</h1>

<EditForm FormName="guestBookForm" Model="@newEntry" OnValidSubmit="@HandleValidSubmit">
    <DataAnnotationsValidator />
    <ValidationSummary />

    <div class="form-group">
        <label for="name">Nombre:</label>
        <InputText id="name" class="form-control" @bind-Value="newEntry.Name" />
        <ValidationMessage For="@(() => newEntry.Name)" />
    </div>
    <div class="form-group">
        <label for="comment">Comentario:</label>
        <InputTextArea id="comment" class="form-control" @bind-Value="newEntry.Comment" />
        <ValidationMessage For="@(() => newEntry.Comment)" />
    </div>
    <button type="submit" class="btn btn-primary">Firmar</button>
</EditForm>

@code {
    private GuestBookEntry newEntry = new GuestBookEntry();

    private async Task HandleValidSubmit()
    {
        await ApiClient.AddGuestBookEntryAsync(newEntry);
        Navigation.NavigateTo("/guestbook"); // Redirige a la página de visualización después de guardar
    }
}
        ```
        
    - **Página para Mostrar Firmas (`Pages/GuestBookDisplay.razor`):** Modifique la página `Index` para mostrar la lista de firmas obtenidas de la API. 
        
        ```html
@page "/guestbook"
@inject GuestBookApiClient ApiClient
@using GuestBookApp.Core.Models
@using GuestBookApp.Web.Services

<PageTitle>Libro de Firmas</PageTitle>

<h1>Libro de Firmas</h1>

<p>
    <a href="/addentry" class="btn btn-success">Añadir Nueva Firma</a>
</p>

@if (guestBookEntries == null)
{
    <p><em>Cargando firmas...</em></p>
}
else if (!guestBookEntries.Any())
{
    <p>No hay firmas en el libro de visitas. ¡Sé el primero en firmar!</p>
}
else
{
    <table class="table">
        <thead>
            <tr>
                <th>Nombre</th>
                <th>Fecha</th>
                <th>Comentario</th>
            </tr>
        </thead>
        <tbody>
            @foreach (var entry in guestBookEntries)
            {
                <tr>
                    <td>@entry.Name</td>
                    <td>@entry.Date.ToShortDateString() @entry.Date.ToShortTimeString()</td>
                    <td>@entry.Comment</td>
                </tr>
            }
        </tbody>
    </table>
}

@code {
    private List<GuestBookEntry>? guestBookEntries;

    protected override async Task OnInitializedAsync()
    {
        guestBookEntries = await ApiClient.GetGuestBookEntriesAsync();
        if (guestBookEntries != null)
        {
            guestBookEntries = guestBookEntries.OrderByDescending(e => e.Date).ToList();
        }
    }
}
        ```

Vamos ahora a agregar un enlace en el layout principal para poder acceder a estas páginas desde la interface de usuario. En el archivo `NavMenu.razor`, dentro de la lista de items de navegación, agrega estos dos nuevos elementos:

```HTML
<div class="nav-item px-3">
    <NavLink class="nav-link" href="guestbook" >
        <span class="oi oi-list-rich" aria-hidden="true"></span> Ver Firmas
    </NavLink>
</div>

<div class="nav-item px-3">
    <NavLink class="nav-link" href="addentry">
        <span class="oi oi-plus" aria-hidden="true"></span> Añadir Firma
    </NavLink>
</div>

```

Con estos pasos, el proyecto GuestBook estará completamente implementado, con una API que interactúa con una base de datos PostgreSQL gestionada por Aspire y una interfaz de usuario web que consume esa API. 

Ejecuta la siguiente línea desde la carpeta principal de la solución y obtén las ligas de acceso al dashboard de Aspire, allí encontrarás una lista de servicios activos, busca el de webfrontend, allí te indicará las url de acceso al front end, cópialas y pégalas en tu navegador.

```bash

dotnet run --project GuestBookApp.AppHost

```

