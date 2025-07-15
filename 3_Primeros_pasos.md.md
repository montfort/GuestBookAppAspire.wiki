## 3. Primeros Pasos con .NET Aspire: Creando el Proyecto GuestBook

Una vez que el entorno de desarrollo está configurado, el siguiente paso es crear la base de la aplicación GuestBook utilizando las plantillas de .NET Aspire.

### Creación de la Solución Base de Aspire

Para iniciar el proyecto, se utilizará la plantilla `aspire-starter`, que proporciona una estructura de solución preconfigurada para aplicaciones distribuidas. Abra una terminal (o el terminal integrado en Codespaces/VS Code) y ejecute el siguiente comando:

```bash
dotnet new aspire-starter -n GuestBookApp
```

Este comando creará una nueva solución llamada `GuestBookApp.sln` y varios proyectos dentro de ella:

- `GuestBookApp.AppHost`: Este es el proyecto orquestador central de la solución Aspire. Es el punto de entrada para el desarrollo local y donde se definen y orquestan todos los servicios y recursos de la aplicación distribuida.  

- `GuestBookApp.ServiceDefaults`: Un proyecto de librería compartida que centraliza configuraciones por defecto para resiliencia, descubrimiento de servicios y telemetría (OpenTelemetry). Todos los proyectos de aplicación dentro de la solución Aspire deberían referenciar este proyecto y llamar a su método  `AddServiceDefaults()` para beneficiarse de estas configuraciones automáticas.
    
- `GuestBookApp.Web`: Una aplicación web ASP.NET Core (típicamente Blazor o MVC) que sirve como interfaz de usuario.  
    
- `GuestBookApp.ApiService`: Un proyecto de API Minimal ASP.NET Core que proporciona datos a la interfaz de usuario.  
    

### Ajustando la Estructura para el GuestBook

Para adaptar la solución a los requisitos del proyecto GuestBook, se realizarán algunos ajustes en la estructura de proyectos:

1. **Renombrar Proyectos:**
    
    - Cambiar el nombre de `GuestBookApp.Web` a `GuestBookApp.WebUI`.
        
    - Cambiar el nombre de `GuestBookApp.ApiService` a `GuestBookApp.Api`.
        
2. **Crear un Proyecto de Librería de Clases Compartida:**
    
    - Añada un nuevo proyecto de tipo "Class Library" a la solución llamado `GuestBookApp.Core`. Este proyecto contendrá los modelos de datos y la lógica de negocio compartida entre la API y la interfaz de usuario.  
        
3. **Añadir Referencias de Proyecto:**
    
    - `GuestBookApp.WebUI` debe referenciar `GuestBookApp.Api` y `GuestBookApp.Core`.
        
    - `GuestBookApp.Api` debe referenciar `GuestBookApp.Core` y `GuestBookApp.ServiceDefaults`.
        
    - `GuestBookApp.AppHost` debe referenciar `GuestBookApp.WebUI` y `GuestBookApp.Api`.
        
    - Es crucial que tanto `GuestBookApp.WebUI` como `GuestBookApp.Api` referencien `GuestBookApp.ServiceDefaults` y que en sus respectivos archivos `Program.cs` se incluya la llamada a `builder.AddServiceDefaults()`.  
        

La estructura resultante de la solución será la siguiente:

|Proyecto|Tipo|Propósito|Dependencias Clave|
|---|---|---|---|
|`GuestBookApp.AppHost`|Proyecto de Orquestación|Define y orquesta todos los servicios y recursos de la aplicación. Punto de entrada para el desarrollo local.|`WebUI`, `Api`, `PostgreSQL` (próximamente)|
|`GuestBookApp.ServiceDefaults`|Librería Compartida|Centraliza configuraciones comunes como telemetría (OpenTelemetry), health checks y descubrimiento de servicios.|Ninguna (referenciado por otros)|
|`GuestBookApp.WebUI`|ASP.NET Core Web App|Interfaz de usuario (formulario de GuestBook y visualización).|`Api`, `Core`, `ServiceDefaults`|
|`GuestBookApp.Api`|ASP.NET Core Minimal API|Backend para la lógica de negocio y acceso a datos del GuestBook.|`Core`, `ServiceDefaults`, `PostgreSQL` (próximamente)|
|`GuestBookApp.Core`|Class Library|Contiene modelos de datos (`GuestBookEntry`) y lógica de negocio compartida.|Ninguna (referenciado por `WebUI`, `Api`)|

### Configuración Inicial del `AppHost` para el Proyecto GuestBook

El proyecto `GuestBookApp.AppHost` es el manifiesto de la aplicación distribuida. No es simplemente un punto de entrada, sino la declaración explícita de la arquitectura de la aplicación, donde se definen los servicios, contenedores y recursos en la nube, junto con sus interdependencias. Esta centralización de la definición de la aplicación simplifica enormemente la comprensión, el despliegue y la depuración de sistemas complejos, ya que se tiene una visión unificada de cómo se componen todos los elementos. Esto significa que la interconexión de servicios se gestiona a un nivel superior, reduciendo la necesidad de configuraciones manuales de red o descubrimiento de servicios en cada componente individual.  

Modifique el archivo `GuestBookApp.AppHost/Program.cs` para registrar los proyectos `WebUI` y `Api` en el modelo de aplicación distribuida de Aspire. Asegúrese de que la aplicación web (`WebUI`) tenga una referencia al proyecto de la API (`Api`), indicando que depende de ella para su funcionamiento:

```C#
var builder = DistributedApplication.CreateBuilder(args);

// Registra el proyecto de la API
var apiService = builder.AddProject<Projects.GuestBookApp_Api>("apiservice");

// Registra el proyecto de la interfaz de usuario y le añade una referencia a la API
var webui = builder.AddProject<Projects.GuestBookApp_WebUI>("webfrontend")
                  .WithReference(api); // La WebUI depende de la API

builder.Build().Run();
```

### Primera Ejecución y el Dashboard de Aspire

Para ver la aplicación en acción por primera vez, ejecute el proyecto `AppHost`. En la terminal, navegue hasta el directorio `GuestBookApp.AppHost` y ejecute:

```bash
dotnet run --project GuestBookApp.AppHost
```

Al ejecutar este comando,.NET Aspire iniciará todos los proyectos registrados y lanzará automáticamente el dashboard de Aspire en el navegador. El dashboard es una interfaz de usuario en tiempo real que proporciona una vista centralizada de todos los servicios en ejecución, sus estados, logs y métricas. Desde el dashboard, se podrá acceder a la aplicación web (`GuestBookApp.WebUI`) y a la API (`GuestBookApp.Api`) a través de los enlaces proporcionados. Esto permite verificar que ambos servicios se están ejecutando y comunicando correctamente.

