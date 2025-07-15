## 2. Instalación de.NET Aspire

Para comenzar a trabajar con .NET Aspire, es fundamental preparar el entorno de desarrollo con los requisitos previos necesarios. Estos requisitos garantizan una experiencia fluida, tanto si se desarrolla localmente como en entornos basados en la nube como GitHub Codespaces.

### Requisitos Previos Esenciales

Los siguientes componentes deben estar instalados y configurados en el sistema:

- **.NET SDK:** Se requiere la versión 8.0 o superior de.NET SDK. Aunque, para aprovechar las últimas características y la compatibilidad mejorada con entornos como Codespaces, se recomienda mucho instalar la versión 9.0.  
    
- **Docker Desktop (o un Runtime de contenedores compatible):** .NET Aspire utiliza contenedores para orquestar servicios externos como bases de datos (por ejemplo, PostgreSQL) y cachés (por ejemplo, Redis) durante el desarrollo local. Por lo tanto, es imprescindible tener Docker Desktop o un runtime de contenedores compatible (como Podman) instalado y en ejecución.  
    
- **IDE o Editor de Código:** Se puede utilizar Visual Studio 2022 (versión 17.9 o superior) para una experiencia de desarrollo completa. Alternativamente, Visual Studio Code con la extensión C# Dev Kit es una excelente opción, especialmente para entornos basados en contenedores. JetBrains Rider también es compatible con un plugin específico para .NET Aspire.  
    

A continuación, se presenta una tabla resumen de los requisitos previos:

| Requisito               | Versión Recomendada      | Notas                                                             |
| ----------------------- | ------------------------ | ----------------------------------------------------------------- |
| .NET SDK                | 9.0 (o superior)         | Para las últimas características y compatibilidad con Codespaces. |
| Docker Desktop          | Última Estable           | Necesario para la orquestación de servicios en contenedores.      |
| Visual Studio 2022      | 17.9 o superior          | Opcional, pero recomendado para una experiencia IDE completa.     |
| Visual Studio Code      | Última Estable           | Opcional, con la extensión C# Dev Kit.                            |
| Workload de .NET Aspire | Última (v9.3 o superior) | Se instala vía `dotnet workload install aspire`.                  |

### Instalación del Workload de .NET Aspire

Una vez que los requisitos previos básicos están en su lugar, debemos instalar el workload de.NET Aspire:

- **Mediante la CLI de .NET:** Es el método preferido para la mayoría de los entornos, incluyendo Codespaces. Abra una terminal y ejecute los siguientes comandos:
      
    ```bash
    dotnet workload update          # Asegura que los workloads existentes estén actualizados
    dotnet workload install aspire  # Instala el workload de.NET Aspire 
    dotnet workload list            # Verifica que Aspire esté instalado 
    ```
    
    Si se desea asegurar que las plantillas de proyecto de Aspire estén actualizadas, se puede ejecutar:
    
    ```bash
    dotnet new install Aspire.ProjectTemplates --force # Instala/actualiza las plantillas
    ```
    
- **Mediante el Instalador de Visual Studio:** Si se utiliza Visual Studio, el workload de.NET Aspire SDK se puede añadir a través del instalador de Visual Studio. Abra el instalador, seleccione "Modificar" junto a su instalación de Visual Studio 2022, marque la carga de trabajo "Desarrollo de ASP.NET y web", y en el panel de detalles de instalación, seleccione ".NET Aspire SDK" antes de hacer clic en "Modificar" para instalar.  
    
- **Verificación de Plantillas:** Para confirmar que las plantillas de Aspire están disponibles, se puede usar el comando `dotnet new list aspire` en la terminal.  
    

### Configuración para GitHub Codespaces

La capacidad de utilizar GitHub Codespaces para el desarrollo con.NET Aspire es una gran ventaja, especialmente en el contexto de nuestra asignatura. Esta funcionalidad garantiza que todos los desarrolladores, o incluso un solo estudiante trabajando en diferentes máquinas, operen en un entorno de desarrollo idéntico y preconfigurado. Esto elimina los problemas de configuración local ("funciona en mi máquina pero no en la tuya") y acelera drásticamente la incorporación de nuevos miembros a un proyecto.

- **Creación del Repositorio en GitHub:** Se debe comenzar creando un nuevo repositorio en GitHub. Aunque existen plantillas de repositorio de .NET Aspire, se puede crear un repositorio vacío y configurar manualmente el `devcontainer.json` para tener un control más preciso.  
    
- **Configuración del `devcontainer.json`:** El corazón de la configuración de Codespaces es el archivo `.devcontainer/devcontainer.json` ubicado en la raíz del repositorio. Este archivo define el entorno de desarrollo en el contenedor. Es crucial que este archivo incluya la imagen base de.NET 9, la característica Docker-in-Docker (necesaria para que Aspire ejecute contenedores como PostgreSQL dentro del Codespace), y comandos  
    
    `postCreateCommand` para instalar el workload de Aspire y confiar en el certificado de desarrollo de ASP.NET Core. Codespaces gestiona automáticamente el reenvío de puertos, lo que significa que los servicios expuestos por Aspire (como el dashboard o la aplicación web) serán accesibles directamente en el navegador sin configuración manual de puertos. Un ejemplo detallado de este archivo se proporciona en el Apéndice A.  
    
- **Lanzamiento del Codespace:** Una vez que el archivo `devcontainer.json` está en el repositorio, al abrir el repositorio en GitHub y seleccionar la opción "Codespaces", el entorno de desarrollo se preparará automáticamente. Este proceso incluye la construcción del contenedor Docker, la instalación de las dependencias definidas en `devcontainer.json` y la configuración del certificado de desarrollo de ASP.NET Core. Una vez que el terminal aparece, el entorno está listo para interactuar.  
    

A continuación, se presenta una tabla con los comandos clave de.NET CLI que se utilizarán a lo largo de este tutorial:

|Comando|Descripción|Uso|
|---|---|---|
|`dotnet workload install aspire`|Instala el workload de.NET Aspire.|Primera vez que se usa Aspire.|
|`dotnet workload update`|Actualiza todos los workloads instalados.|Mantener Aspire actualizado.|
|`dotnet workload list`|Lista los workloads instalados.|Verificar instalación de Aspire.|
|`dotnet new install Aspire.ProjectTemplates --force`|Instala/actualiza las plantillas de proyecto de Aspire.|Asegurar plantillas disponibles.|
|`dotnet new aspire-starter -n <NombreProyecto>`|Crea una nueva solución Aspire con proyectos base.|Iniciar un nuevo proyecto Aspire.|
|`dotnet run --project <NombreProyecto>.AppHost`|Ejecuta la aplicación Aspire a través del proyecto AppHost.|Iniciar el entorno de desarrollo Aspire.|
