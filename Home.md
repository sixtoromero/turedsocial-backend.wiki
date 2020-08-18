En este documento se encuentran las especificaciones de lo requerido para ejecutar las fuentes del backend

Tecnologías usadas:
* [.Net Core 3.1](https://dotnet.microsoft.com/download/dotnet-core/3.1)

Librerías incluidas:
* AutoMapper
* AutoMapper.Extensions.Microsoft.DependencyInjection
* Microsoft.AspNetCore.Authentication.JwtBearer
* Microsoft.AspNetCore.Mvc.NewtonsoftJson
* Microsoft.EntityFrameworkCore
* Microsoft.EntityFrameworkCore.Design
* Microsoft.EntityFrameworkCore.SqlServer
* Microsoft.EntityFrameworkCore.Tools
* Microsoft.Extensions.Logging.Debug
* Newtonsoft.Json
* Serilog

Desde el Visual Studio 2019 Community se pueden instalar haciendo uso de NuGet

* Toda esta parte se desarrolló con [Visual Studio Community](https://visualstudio.microsoft.com/es/vs/)

* ### **Base de datos:**
**### NOTA IMPORTANTE:**
En el inicio la creación de la base de datos la realicé con MySQL, pero dado al caso del servicio y la publicación en Azure decidí irme por SQL Server

* * Sql Server Express 2019 with advanced services [Descargar](https://go.microsoft.com/fwlink/?linkid=866658)

Actualmente el backend está configurado en Azure, por este motivo no es necesario montar localmente la base de datos, en caso contrario de que la BD en Azure no funcione se deben ejecutar los siguientes comandos:

Para Instalar EF Core 3.x [Guía de Instalación](https://docs.microsoft.com/en-us/ef/core/miscellaneous/cli/dotnet)
Menú en VS 2019 Community: Tools > NuGet Package Manager > Package Manager Console

dotnet tool install --global dotnet-ef

antes de continuar deben cambiar las credenciales de conexión a la base de datos en el archivo appsettings.json del proyecto en la key glukyDB de ConnectionStrings

una vez cambiado el string de conexión ejecutar los siguientes 2 comandos:

* add-migration InitialGluky

Una vez termine ejecutar el otro comando para que la base de datos sea creada.
* update-database



### **Importante**
Una vez se abra el proyecto con Visual Studio 2019 Community  deben restaurar todos los paquetes dando click derecho sobre el proyecto y clic en restaurar paquetes NuGet
