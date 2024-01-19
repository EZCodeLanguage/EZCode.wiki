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

# Overview
- [EZCode Samples](#ezcode-sample)
- [Set Up EZCode in Program](#set-up-ezcode-in-program)
- [Set Up EZProject in Program](#set-up-ezproject-in-program)
- [Set Up EZPlayer in Program](#set-up-ezplayer-for-program)
- [All Public Methods and Variables](#all-public-methods-and-variables)

# EZCode Sample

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

        EzCode ezcode = new EzCode() {
            Code = "EZCode...",
        };
        EZProj ezproj = new EZProj(ezcode);
        EZPlayer player = new Player(ezproj)

        Application.Run(player);
    }
}
```

# Set Up [EZCode](ezcode-docs) in Program

First decide which type of program you are using EZCode for,
- A text based program with only text input/output.
- A Console and [Visual Output](Programs#visual-output) program.
- A Window based program.

Create an Instance of EZCode and optionally add the code to run,
```csharp
using EZCode;

EzCode ezcode = new EzCode();
ezcode.Code = "print Hello World!";
```

Next, Initialize the EZCode Instance,
```csharp
ezcode.Initialize(bool inpanel = false, string _directory = "", Control _space = null, RichTextBox _console = null, bool _showFileWithErrors = true, bool _showStartAndEnd = true, bool _clearConsole = true);
```
- `inpanel` if the program is a window or visual output program.
- `directory` the directory the program is running in.
- `_space` the visual output of the program. Any control but usually a panel
- `_console` the console output of the program. Always a RichTextBox.
- `_showFileWithErrors`, `_showStartAndEnd`, and `_clearConsole` are some of the project properties that can be set without using an [EZProject](ezproject-docs).

So for a **text based program**, all of the default values can be used unless you want to input the directory, `Initialize(_directory:"C:\\");`.\
For a **console based program**, input either or both `_space` and `_console`. Also can input the `_directory`, `Initialize(true, "C:/", VisualOutput, Console);`\
For a **window based program**, set the `_inpanel` value to `false` and fill out the `_console` if the program needs a text output, `Initialize(false, "C:/", _console:Console);`

So now an instance of EZCode should be created and initialized to supply the needs of the program. The next step is to add the nessicary event listeners.
```csharp
this.AppDomain.CurrentDomain.UnhandledException += ezcode.CurrentDomain_UnhandledException;

this.KeyDown += ezcode.KeyInput_Down;
this.KeyUp += ezcode.KeyInput_Up;
this.KeyPreview = true;

this.MouseWheel += ezcode.MouseInput_Wheel;
Console.MouseWheel += ezcode.MouseInput_Wheel;
Visualoutput.MouseWheel += ezcode.MouseInput_Wheel;

this.MouseMove += ezcode.MouseInput_Move;
Console.MouseMove += ezcode.MouseInput_Move;
Visualoutput.MouseMove += ezcode.MouseInput_Move;

this.MouseDown += ezcode.MouseInput_Down;
Console.MouseDown += ezcode.MouseInput_Down;
Visualoutput.MouseDown += ezcode.MouseInput_Down;

this.MouseUp += ezcode.MouseInput_Up;
Console.MouseUp += ezcode.MouseInput_Up;
Visualoutput.MouseUp += ezcode.MouseInput_Up;
```
This is nessicary if any [input](EZCode-docs#input) is used in the program, then these event listeners are nessicary. The Unhandled Exception error is optional incase your program takes care of that. Each listener has two methods. For example with Key Down Input,
- `KeyInput_Down(object sender, KeyEventArgs e)`
- `KeyInput_Down(KeyEventArgs e)`

This is like this so that it is easier to call it from a method that already has the event listener. 
```csharp
private void Form1_MouseDown(object sender, EventArgs e)
{
    ezcode.MouseInput_Down(e);
}
``` 

Once that is done, the last step is to play the EZCode, 
```csharp
ezcode.Play("print Hello World!");
```

# Set Up [EZProject](EZProject-docs) in Program

Before going over this section, read over the [section](#set-up-ezcode-in-program) before this. After EZCode has been initialized and all of the nessicary event listeners have been added, use the `PlayFromProj` method to play.
```csharp
EzCode ezcode = new EzCode() {
    Code = @"
    name:""Example""
    startup:""~/file.ezcode"""
};
new EZProj proj = new EZProj(ezcode);
ezcode.PlayFromProj(proj);
```
Here is all of the EZProj method inputs,
```csharp
public EZProj() // empty instance
public EZProj(EzCode code, string _file = "") // EZCode for Contents (converts EZCode # project properties) and optionally FilePath
public EZProj(string file) // FilePath and Contents from string
public EZProj(string contents, string filepath) // FilePath and Contents seperately
public EZProj(FileInfo file) // FilePath and Contents from FileInfo
public EZProj(Stream file, string filepath = "") // Contents and optionally FilePath from Stream.
```
In most cases, you want to use `EZProj(EzCode code, string _file = "")` incase `# project properties` are used in the EZCode file with the (see [Special Keywords](EZCode-Docs#project-properties)).

# Set Up EZPlayer For Program

EZPlayer is designed to simplify displaying **Window based Program**, **Console based Programs**, and **Visual Output programs**. It takes care of displaying the console and visual output with a standered console look-alike window.
```csharp
using EZCode.EZPlayer;

public partial class Player : Form
{
    public Player(EZProj eZProj, bool closeAppOnQuit = true)
}
```
All that is needed is the [EZProject](ezproject-docs) to run and it will take care of everything. It is a Form and acts like that so it can be easily used. Here is an example of it being used,
```csharp
using EZCode;
using EZCode.EZPlayer;

EzCode ez = new EzCode();
string code = "Code...";
ez.Code = code;
EZProj proj = new EZProj(ez);
Player player = new Player(proj);
player.Open();
```
This makes it extremely easy to run an EZCode file. This is what the standered console looks like for Console Programs. It also contains a Visual Output that will display depending on the program type.

![Console Picture](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Console_Picture.png)

# All Public Methods and Variables

## Methods
 
## Variables