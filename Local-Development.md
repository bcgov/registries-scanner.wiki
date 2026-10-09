# Requirements

1. Install Visual Studio 2026 (Community Edition) locally.
   - Visual Studio has features for WinForm applications that Visual Studio Code and other IDEs do not provide. 
   - This Wiki and all documentation for this application will be rooted in Visual Studio. 
   - Visual Studio 2022 and 2026 Professional and Enterprise will also work - but has a limit on the free trial length. 
   - Download links
     - [Visual Studio 2022](https://visualstudio.microsoft.com/vs/older-downloads/#visual-studio-2022-and-other-products)
     - [Visual Studio 2026](https://visualstudio.microsoft.com/downloads/) 
   - Microsoft Learn - [Visual Studio Documentation](https://learn.microsoft.com/en-us/visualstudio/windows/?view=visualstudio)
2. Some understanding of Windows Forms (WinForm)
   - [Windows Forms Overview](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/overview/)
     - Note that this application uses .NET framework v4.8
   - Tutorial - [Creating a WinForm App](https://learn.microsoft.com/en-us/dotnet/desktop/winforms/get-started/create-app-visual-studio)
3. Local .NET v4.8 and C# (pronounced C-Sharp) installation & information
   - These are included in Windows OS - but the following can be used to verify [.NET Framework Versions](https://learn.microsoft.com/en-us/dotnet/framework/install/how-to-determine-which-versions-are-installed)
   - Microsoft Documentation - [C# Guide](https://learn.microsoft.com/en-us/dotnet/csharp/)
   - Microsoft Learn - [C# Tutorials](https://learn.microsoft.com/en-us/dotnet/csharp/tour-of-csharp/tutorials/)
   - Geeks for Geeks - [C# Introduction](https://www.w3schools.com/cs/cs_intro.php)

# Setup Local Environment

## Repository

1. Copy URL from GitHub
   1. From the home 'Code' page of this repository
   2. Use the drop down '<> Code' menu
   3. Copy the `HTTPS` URL
2. Open Visual Studio
   - You should be prompted to set up a new repo
   - If not Use 'File' -> 'Clone Repository'
3. Use the GitHub URL to clone the repo

## Set Up Environment Variables

Gain access to a copy of the variables used. This can be done by contacting a current developer on the team, or gaining access to the [Registries & Digital Services -> Assets -> Document Service -> Scanner](https://bcgov.sharepoint.com/:f:/r/teams/13651/Shared%20Documents/General/Internal/All%20Teams%20%26%20Products/Assets/Document%20Service/Scanner?d=w4e0c0db8e793497da949e9869f627761&csf=1&web=1&e=GtRKvh) folder. Noting that the link here will only work if permissions have been set and you are a current Government of B.C. employee.
1. Open the repository in Visual Studio
2. Ensure you are in Folder View
   - How to switch between them see [Microsoft Documentation - Learn about Solution Explorer](https://learn.microsoft.com/en-us/visualstudio/ide/use-solution-explorer?view=visualstudio)
3. Right click on the RegScan folder
4. Select Add -> New File
5. In the file editor create and save the file as `Sensitive.config`
6. Switch the view to Solution View
7. With the RegScan folder expanded you should be able to see that the Sensitive.config file is missing. 
   - See attached screenshot and note the red x in the file icon
<img width="479" height="444" alt="senconfig-notadded" src="https://github.com/user-attachments/assets/e232f4fc-e287-48b3-93e0-07196d860539" />

8. Right click on the RegScan folder name
9. Select Add -> Existing Item
10. Using the folder window that is opened select the file you just created -> `Sensitive.config`
    - Note that you may need to select 'Show All' for the file type

Verify:
- The Solution View should now show the `Sensitive.config` as included in the project
  - No red x on file icon

> [!CAUTION]
> Ensure that the `Sensitive.config` is NEVER included in a git commit. It is explicitly ignored in the `.gitignore` file. However; commits should always be checked for sensitive information before submitting to the repository.
