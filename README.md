# Blazor DataGrid - Change Orientation of Header Text

## Overview

This sample demonstrates how to change the orientation of column header text in the Syncfusion [Blazor DataGrid](https://www.syncfusion.com/blazor-components/blazor-datagrid) using custom CSS styles. The implementation uses a Blazor page that hosts an `SfGrid` component and applies CSS-based customization to modify the visual presentation of column headers. Rotating or displaying header text vertically helps optimize horizontal space usage, making it easier to display multiple columns within a limited viewport while maintaining readability and a clean layout.

## Key Features

- Uses the Syncfusion Blazor DataGrid (`SfGrid`) component to render tabular data.
- Demonstrates changing column header text orientation through custom CSS styling.
- Shows how DataGrid header elements can be customized without modifying the component source code.
- Helps reduce header width requirements when working with narrow columns.
- Provides a practical example of UI customization focused on DataGrid header presentation.

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- Visual Studio 2026 (or Visual Studio 2022 with .NET 10 support) or Visual Studio Code

## How to Run the Project

This is a Blazor Web App (Interactive Server render mode) targeting `net10.0` and using Syncfusion Blazor 35.2.15 packages.

**Visual Studio**

1. Clone or download this repository.
2. Open the `RotateHeaderText.csproj` project file.
3. Restore all NuGet packages and build.
4. Run the application using `Ctrl+F5`.

**Visual Studio Code / command line**

1. Open the repository folder in a terminal.

```bash
dotnet restore
dotnet run
```

2. Open the local application URL displayed in the terminal after the application starts.

## Project Structure

- `Components/Pages/Home.razor` — contains the Syncfusion Blazor `SfGrid` implementation and the column definitions that demonstrate changing DataGrid header text orientation through custom CSS styling.
- `wwwroot/orientation.js` — sets the header height to match the rotated header text.
- `Components/App.razor` — root component with the Syncfusion theme and script references.
- `Program.cs` — registers Blazor services and Syncfusion Blazor.

## Support and Feedback

- For general product questions, visit the [Syncfusion Community Forum](https://www.syncfusion.com/forums) or [Syncfusion Support](https://www.syncfusion.com/support).
- To report an issue specific to this sample, open a GitHub issue in this repository.
- For feature documentation, see the Syncfusion Blazor DataGrid columns documentation: https://help.syncfusion.com/grid-sdk/blazor/data-grid/column-headers#change-the-orientation-of-header-text

## License

This is a Syncfusion sample project provided to demonstrate product usage. Review the [Syncfusion license terms](https://www.syncfusion.com/sales/pricing?category=ui-components) before using Syncfusion components in your own applications.
