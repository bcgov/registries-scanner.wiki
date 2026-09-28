# Overview

Use the section headers to find the a particular section of interest. 

## Glossary

The glossary of terms applies to many of the sections - if an acronym is used in a section it should be defined within this table. If possible a link is included in the Name column to a reliable source for the topic.

| Name/ Acronym | Description |
| - | - |
| [Multiple-Document Interface (MDI)](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/advanced/multiple-document-interface-mdi-applications) | Applications with the ability to display multiple documents at the same time, with each document displayed in its own window. |
| [Windows Form (WinForm)](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/overview/) | A UI framework for developing Window client applications.  |

# Forms

The application is a (MDI)[#glossary) WinForm. All forms for the application are found within [RegScan/UI/Forms](https://github.com/bcgov/registries-scanner/tree/main/RegScan/UI/Forms). 

## Designer View

An interactive user interface (UI) designer tool for WinForm Forms. Objects can be dragged and dropped from the Toolbox. By selecting and moving items in the designer, you can visually compose the UI.

### To Open

While in Solution View (in the Solution Explorer) right click the form and choose 'Open Designer'.

## File Structure

Each form is made up of 3 files:
1. `<formName>.Designer.cs`
   - The designer form is primarily made up of auto generated code.
   - Changes made to this file will be overwritten if changes are made in the [Designer View](#designer-view).
2. `<formName>.cs`
   - Space for code and logic associated with the form. 
   - Event handlers like functions to handle button clicks are usually held here. 
3. `<formName>.resx`
   - A resource file. This is not always necessary, although it is hard to know when one should be created or not. 

## Adding a New Form to an Application

> [!NOTE]
>Microsoft provides a tutorial for this [Tutorial: Create a Windows From App](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/get-started/create-app-visual-studio) however; the Visual Studio 2022 version no longer has features to add new forms. It seems their own documentation states that these features are available in Visual Studio 2022 v17.12 where the newest version of Visual Studio 2022 is v17.14.

The best method I have had to add a new form is to follow these steps:
1. Open Folder View in Solution Explorer
2. Copy & paste the three files for a form into the UI folder
3. Rename the three files
4. Remove the bulk of the files until they are in their base form
5. Open `RegScan/RegScan.csproj` file
6. Copy and paste the lines for another form into this file, updating the name of the files as necessary.
   - See the code block below for the typical lines that need to be added
```
// In the first section
    <Compile Include="UI\Forms\<formName>.cs">
      <SubType>Form</SubType>
    </Compile>
    <Compile Include="UI\Forms\<formName>.Designer.cs">
      <DependentUpon><formName>.cs</DependentUpon>
    </Compile>
// In a later section
    <EmbeddedResource Include="UI\Forms\<formName>.resx">
      <DependentUpon><formName>.cs</DependentUpon>
    </EmbeddedResource>
```
7. Ensure all created and updated files are saved
8. Switch to Solution View
   - You may need to re-add the solution to the project. This is done by right clicking the solution and selecting 'Add to Project'
9. Right click on the 'UI' folder -> Add -> Existing Item
10. Select the three files that were just created 

If there are errors or if the Designer View wont load for the form try the following:

1. Switch to Folder view
2. Delete `bin` folders from `RegScan` 
   - You can also try deleting the `bin` folders from the other two projects (`BarCodeScanner` and `AppConfiguration`) but `RegScan` will be the most important. 
3. Close and reopen Visual Studio
4. Relaunch the app in debug mode

      