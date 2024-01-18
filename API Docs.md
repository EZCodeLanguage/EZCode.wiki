# EZCode API

The EZCode API allows EZCode to be incorperated into **C# WinForms** programs. First, either clone EZCode, `git clone https://github.com/JBrosDevelopment/EZCode.git` or install the [Nuget Package](https://www.nuget.org/packages/EZCode). EZCode was made for [.NET 7.0](https://dotnet.microsoft.com/en-us/download/dotnet/7.0)

.Net CLI 
> ``` .Net CLI
>  dotnet add package EZCode
>  ```

Package Manager 
> ``` .Net CLI
>  NuGet\Install-Package EZCode
>  ```
To view more ways to install EZCode Package, go to https://www.nuget.org/packages/EZCode.

## EZCode Sample

Example with returning a `string`.
```csharp
using EZCode;

EzCode ezcode = new EzCode();
ezcode.Initialize(_directory:"C:/");
string result = ezcode.Play("EZCode...");
```
Example of using EZCode with WinForms
```csharp
using EZCode;
using System.Windows.Forms;

Panel VisualOutput = new Panel();
RichTextBox Console = new RichTextBox();

EzCode ezcode = new EzCode();
ezcode.Initialize(true, "C:/", VisualOutput, Console);
ezcode.Play("EZCode...");
```
Example of using Running EZCode and EZPlayer with WinForms from Program Entry.
```csharp
using EZCode;
using EZCode.EZPlayer;
using System.Windows.Forms;

internal static class Program
{
    [STAThread] static void Main()
    {
        ApplicationConfiguration.Initialize();

        EzCode ezcode = new EzCode();
        ezcode.Code = "EZCode...";
        EZProj ezproj = new EZProj(ezcode);
        EZPlayer player = new Player(ezproj)

        Application.Run(player);
    }
}
```

## How To Set It Up 