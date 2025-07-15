## Apéndice A: Configuración Detallada del `devcontainer.json`

El archivo `devcontainer.json` es fundamental para definir el entorno de desarrollo en GitHub Codespaces o en contenedores de desarrollo locales (Dev Containers). Este archivo asegura que todos los requisitos previos para.NET Aspire estén instalados y configurados automáticamente, proporcionando un entorno de desarrollo consistente y reproducible.

### Archivo `devcontainer.json` Completo

A continuación, presentamos un ejemplo completo y comentado del archivo `.devcontainer/devcontainer.json` optimizado para.NET Aspire 9.x y la ejecución de contenedores dentro de Codespaces:

JSON

```
{
    "name": ".NET Aspire GuestBook Dev Container",
    // Utiliza una imagen de contenedor de desarrollo de.NET 9 con Debian Bookworm.
    // Esta imagen incluye el SDK de.NET 9 y herramientas básicas.
    "image": "mcr.microsoft.com/devcontainers/dotnet:9.0-bookworm",

    "features": {
        // Habilita Docker-in-Docker. esto es importante para.NET Aspire,
        // ya que Aspire utiliza contenedores (como PostgreSQL) para orquestar servicios
        // durante el desarrollo local. Sin esto, Aspire no podría iniciar esos contenedores.
        "ghcr.io/devcontainers/features/docker-in-docker:2": {
            "version": "latest"
        },
        // Opcional: Si se necesita PowerShell en el contenedor.
        "ghcr.io/devcontainers/features/powershell:1": {
            "version": "latest"
        }
    },

    "customizations": {
        "vscode": {
            "extensions": []
        }
    },

    // Comandos que se ejecutan una vez que el contenedor se ha creado por primera vez.
    "postCreateCommand": "dotnet workload install aspire && dotnet dev-certs https --trust",
    // Este comando instala el workload de.NET Aspire.
    // Luego, 'dotnet dev-certs https --trust' confía en el certificado de desarrollo HTTPS de ASP.NET Core,
    // evitando errores de certificado al acceder a la aplicación web o al dashboard de Aspire.

    // Puertos que se reenvían automáticamente desde el contenedor al host local.
    // GitHub Codespaces maneja automáticamente la mayoría de los puertos expuestos por Aspire (como el dashboard y las aplicaciones web).
    // Sin embargo, se pueden especificar puertos adicionales si es necesario (ej. PgAdmin en 5050).
    "forwardPorts": , // 18888 para el dashboard de Aspire, 5050 para PgAdmin (si se usa)

    // Define el usuario que se utilizará dentro del contenedor.
    "remoteUser": "vscode"
}
```

¡
### Lanzar tu Codespace

Vamos a lanzar la aplicación en un Codespace de GitHub:

1. **Clona este repositorio en tu cuenta en GitHub.**: https://github.com/montfort/GuestBookAppAspire
    
2. Haz clic en el botón verde **`< > Code`**.
    
3. Selecciona la pestaña **"Codespaces"**.
    
4. Haz clic en **"Create codespace on main"**.  
    

GitHub Codespaces comenzará a preparar tu entorno. Esto puede tardar unos minutos la primera vez, ya que construirá la imagen del contenedor, instalará el _workload_ de Aspire y configurará el certificado de desarrollo. Verás una notificación en la parte inferior derecha del navegador que indica el progreso.  

### 4. Ejecutar la Aplicación en Codespaces

Una vez que el Codespace esté listo y veas el terminal de Visual Studio Code en tu navegador:

1. **Abre una nueva terminal** (si no se abre automáticamente) dentro de Codespaces: `Ctrl + Shift +` (la tilde invertida).
    
2. **Navega al directorio de tu proyecto `AppHost`:**
    
    Bash
    
    ```
    cd GuestBookApp.AppHost
    ```
    
3. **Ejecuta tu aplicación Aspire:**
    
    Bash
    
    ```
    dotnet run --project GuestBookApp.AppHost
    ```
    
    Aspire iniciará todos tus servicios (la base de datos PostgreSQL, la API, la UI web y el servicio de migración).  
    
4. **Accede al Dashboard de Aspire y a tu Aplicación Web:**
    
    - En la salida del terminal, verás una URL para el **Dashboard de Aspire**. Haz clic en ella. Se abrirá en una nueva pestaña del navegador.  
        
    - En el Dashboard de Aspire, en la pestaña "Resources", verás tu `GuestBookApp.Web` y `GuestBookApp.ApiService` listados. Haz clic en el enlace de la URL de `GuestBookApp.Web` para abrir tu aplicación web en otra pestaña.  
        
    
    GitHub Codespaces gestiona automáticamente el reenvío de puertos, lo que significa que las URLs que ves en el dashboard (que terminan en `.github.dev`) se mapean a los servicios que se ejecutan dentro de tu Codespace. Es posible que se te pida autenticarte con tu cuenta de GitHub para acceder a estos puertos reenviados.  
    

¡Y listo! Nuestra aplicación .NET Aspire, incluyendo la base de datos PostgreSQL, estará ejecutándose y accesible en línea a través de GitHub Codespaces. Podrás interactuar con ella como si estuvieras en tu máquina local.