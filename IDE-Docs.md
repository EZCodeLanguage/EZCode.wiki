# IDE Docs

The EZ IDE is the easiest way to develop with EZCode. It has a [Debugger](#debugger-view), [Console](console), and [Visual Output](visual-output) built into the IDE. It has a [project explorer](project-explorer), and many [settings](#settings) to customize your experience. There is a [Keyword Highlighting Textbox](#keyword-highlighting-textbox) to type in the code. 

<details open>
<summary><strong>Directory</strong></summary>

- [Tool Strip](#tool-strip)
- [Project Explorer](#project-explorer)
- [Keyword Highlighting Textbox](#keyword-highlighting-textbox)
- [Bottom Tab Control](#bottom-tab-control)
- [Debugging](#debugging)
- [Settings](#settings)
- [Project](#project)
- [Text to Code](#text-to-code)
</details>

## Tool Strip

![Tool Strip](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Tool_Strip.png)

The Tool Strip is the way to access anything in the IDE.
- [File](#file)
- [Edit](#edit)
- [Play](#play)
- [Debug](#debug)
- [Help](#help)
- [Current File](#current-file)

### File

 File > New | File > Open
----|----
![File 1](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Tool_Strip.File.1.png) | ![File 2](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Tool_Strip.File.2.png)

- New > File: This will open a file dialog to create a new file. If the file is not in the current directory, it will ask to open the file's directory. If not, it will add the file to the [Project Explorer](#project-explorer) in a seperate item.
- New > Project: This will open the [New Project](#new-project) dialog.
- Open > File: This will open a file dialog to open a file and open a prompt for the user. If the file is not in the current directory, it will ask to open the file's directory. If not, it will add the file to the [Project Explorer](#project-explorer) in a seperate item.
- Open > Folder: This will open a folder dialog and open the folder to the [Project Explorer](#project-explorer).
- Open > Project: This will open a file dialog to find a `ezproj` file. It will then open the [Project Explorer](#project-explorer) to that directory.
- Save: This will save the current file.
- Exit: This will exit EZ IDE.

#### New Project

![New Project](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/New_Project.png)

This is used to create a new project. Input the Project's directory and name. Then optionally go into the [project properties](#project-settings) to edit the [EZProj](EZProject-Docs) file. It can be edited later.

### Edit

![Edit](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Tool_Strip.Edit.png)

- Edit > Copy: Copies the selected text.
- Edit > Cut: Cuts the selected text.
- Edit > Paste: Pastes to the selected text.
- Edit > Delete: Deletes the selected text.
- Edit > Undo: Undos the last Action in the [Keyword Highlighting Textbox](#keyword-highlighting-textbox).
- Edit > Redo: Redos the last Action in the [Keyword Highlighting Textbox](#keyword-highlighting-textbox).
- Clear Tree View: Clears the [Project Explorer](#project-explorer).
- Refresh Tree View: Refreshes the [Project Explorer](#project-explorer) to any changes in the current directory.
- Text To Code: Opens [Text to Code](#text-to-code) dialog.
- Project Settings: Opens the [Project Settings](#project-settings) dialog.
- Settings/Preferences: Opens the [Settings](#settings) dialog.

### Play

![Play](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Tool_Strip.Play.png)

- Play Project: Plays the [current project](#current-project).
- Play File: Plays the currently open file.
- Quit: Quits any playing project or file.
- Play in Dedicated Window (toggle): Changes the [Dedicated Window](#play-in-dedicated-window) setting. 

### Debug

![Debug](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Tool_Strip.Debug.png)

- Start

### Help

![Help](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Tool_Strip.Help.png)

### Current File

![Current File](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Tool_Strip.Current_File.png)

## Project Explorer

![Project Explorer](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Project_Explorer.png)

## Keyword Highlighting Textbox

![Keyword Highlighting Textbox](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Keyword_Highlighting_Textbox.png)

### Intellisense

![Intellisense](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Keyword_Highlighting_Textbox.intellisense.png)

## Bottom Tab Control

### Console

![Tab Control Console](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Tab_Control.Console.png)

### Visual Output

![Tab Control Visual Output](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Tab_Control.Visual_Output.png)

### Debugger View

![Tab Control Debugger](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Tab_Control.Debug.png)

## Debugging

![Debug Example](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Debug_Example.png)

## Breakpoints

![Breakpoints](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Breakpoints.png)

## Settings

Settings > Settings | Settings > Debug
----|----
![Settings IDE](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Settings.IDE.png) | ![Settings Debug](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Settings.Debug.png)

### Save Tree View Folder Accross Startups

### Current Project

### Default Zoom

### Save File When Start Playing

### Play In Dedicated Window

### Key Presses Before Intellisense Refresh

### Allow Pausing Debug Session With Next Segment

### Highlight Current Line

## Project

### Project Settings

![Project Settings](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Project_Settings.png)

## Text to Code

![Text to Code](https://github.com/JBrosDevelopment/EZCode/blob/master/docs/Images/Text_To_Code.png)