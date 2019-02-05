## 1. .NET SDK
Install the .NET SDK https://dotnet.microsoft.com/learn/dotnet/hello-world-tutorial

## 2. Visual Studio Code
Install Visual Studio Code https://code.visualstudio.com/

## 3. C# for Visual Studio Code
Install C# for Visual Studio Code https://marketplace.visualstudio.com/items?itemName=ms-vscode.csharp

## 4. Create a solution
Create a solution Organization by executing commands

```
dotnet new sln -n CSharpLessons
```

## 5. Create a library
Create a library

```
dotnet new classlib -o CSharpLessons.OrganizationModel
dotnet sln CSharpLessons.sln add CSharpLessons.OrganizationModel
```

## 6. Create a console application
Create a console application and add a reference

```
dotnet new console -o CSharpLessons.OrganizationApp
dotnet sln CSharpLessons.sln add CSharpLessons.OrganizationApp
dotnet add CSharpLessons.OrganizationApp reference CSharpLessons.OrganizationModel
```
## 8. Start Visual Sturdio Code
Start Visual Sturdio Code

```
code .
```
## 9. Compile solution
Compile solution by clicking. The folder .vscode will be created.

## 10. Change output to external console
In file CSharpLessons\.vscode\launch.json find **console** parameter and set it to **externalTerminal**.

## 11. Run solution.





