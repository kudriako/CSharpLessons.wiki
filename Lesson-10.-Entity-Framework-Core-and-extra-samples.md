EF Core
https://docs.microsoft.com/ru-ru/ef/core/

EF 6
https://docs.microsoft.com/ru-ru/ef/ef6/

## Create a project 
dotnet new classlib -o CSharpLessons.OrganizationData

dotnet sln CSharpLessons.sln add CSharpLessons.OrganizationData

dotnet add CSharpLessons.OrganizationData reference CSharpLessons.OrganizationModel

dotnet add CSharpLessons.OrganizationApp reference CSharpLessons.OrganizationData

## Add .NET Core

dotnet add CSharpLessons.OrganizationData package Microsoft.EntityFrameworkCore.SqlServer

dotnet add CSharpLessons.OrganizationApp package Microsoft.EntityFrameworkCore

Diagramm
http://www.nomnoml.com/#view/%5BOrganizationApp%5D--%3E%5BOrganizationData%5D%0A%5BOrganizationApp%5D--%3E%5BOrganizationModel%5D%0A%5BOrganizationData%5D--%3E%5BOrganizationModel%5D

