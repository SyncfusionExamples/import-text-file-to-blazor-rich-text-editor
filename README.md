# Import text file into Blazor Rich Text Editor

Import the text file into the [Blazor Rich Text Editor](https://www.syncfusion.com/rich-text-editor-sdk/blazor-rich-text-editor) content using file uploader component, and get the text file content from uploader success event. Then, you can able to import the text file values to the editor.

## Overview

This sample shows how to use a file uploader to select a text file, handle the uploader success event to read the file contents, and import the resulting text into the Rich Text Editor for editing or display.

## Features

- **Text file import support** - Demonstrates how to import plain text (`.txt`) files into the Rich Text Editor.
- **File upload integration** - Allows users to select and load text files directly into the editor for immediate editing.
- **Plain text content loading** - Reads and displays text file content within the Rich Text Editor while preserving the original text.
- **Rich text conversion** - Transforms imported plain text into editable content that can be further formatted using Rich Text Editor tools.
- **Seamless content editing** - Enables users to modify, format, and enhance imported text using built-in editing features.
- **Document migration support** - Facilitates the transfer of content from text files into web-based content authoring applications.
- **Simplified content management** - Streamlines the process of importing and managing externally created text documents.
- **User-friendly import workflow** - Demonstrates a straightforward approach for loading and editing text-based content.
- **Syncfusion Rich Text Editor integration** - Showcases file import capabilities using the Syncfusion Blazor Rich Text Editor component.

## Prerequisites

* [.NET SDK 10.0](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or later
* [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) or [Visual Studio Code](https://code.visualstudio.com/)

## How to run the project

**Visual Studio 2026**:

* Checkout this project to a location in your disk.
* Open the project (`Import_Text_File.csproj`) file.
* Restore the NuGet packages.
* Run the project.

**Visual Studio Code**:

* Clone or download this repository.
* Open the repository folder in Visual Studio Code.
* Open the integrated terminal.
* Ensure that you are in the repository root directory where the `Import_Text_File.csproj` file is located.
* Restore the project dependencies:

```bash
dotnet restore
```

* Run the application:

```bash
dotnet run
```

Open the URL displayed in the terminal after the application starts.

## Usage

Start the app, open the importer page, use the file uploader to select a `.txt` file, and on upload success the sample reads the file content and inserts it into the editor.

## Troubleshooting

- Ensure NuGet packages are restored and the project builds before running.
- If export fails, check browser console and server logs for errors and confirm any required licenses are configured.

## Support

This sample is provided for demonstration purposes. For issues, open an issue in the repository.

## See also

- [Online examples](https://blazor.syncfusion.com/demos/rich-text-editor/overview?theme=fluent2)
- [Documentation](https://help.syncfusion.com/rich-text-editor-sdk/blazor/rich-text-editor/import-export#import-text-file-to-editor)

>Looking for the full Blazor Rich Text Editor component overview, features, pricing, and documentation? Visit the [Blazor Rich Text Editor](https://www.syncfusion.com/blazor-components/blazor-rich-text-editor) page.
