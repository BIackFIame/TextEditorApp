# Text Editor

English · [Русский](README.md)

A tabbed plain-text editor built with C# and Avalonia 11. Keep notes and test results open in separate tabs and save each document independently.

![Creating a second document and returning to the first tab](docs/demo.gif)

[Still screenshot](docs/preview.png)

## Run locally

Install the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8) and run these commands in a desktop session. The project file is named `TextEditorAp.csproj`.

```sh
git clone https://github.com/BIackFIame/TextEditorApp.git
cd TextEditorApp
dotnet run --project TextEditorAp.csproj
```

## Try the tab workflow

1. Choose **New**, type a note and select **Save**. Choose a file path for the first save.
2. Open a second tab with **New** and type a different note.
3. Choose **Load** and select the first file again. The editor switches back to its existing tab and keeps the second note open.
4. Save any changes before using **X**. Closing a tab discards unsaved edits without prompting.

## Build and explore

```sh
dotnet build TextEditorAp.csproj -c Release
```

The [window markup](MainWindow.axaml) defines the toolbar and tab layout. The [event handlers](MainWindow.axaml.cs) manage open paths, native file dialogs and asynchronous reads and writes.
