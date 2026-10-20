# Resources

The Scanning Application uses semantic versioning. To learn more about this style of versioning see:
- [Semantic Versioning Documentation](https://semver.org/)
- [Microsoft Versioning Guide](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/versioning)

> [!NOTE]
> Microsoft versioning uses the form <MAJOR>.<MINOR>.<BUILD>.<REVISION>. To match semantic versioning use BUILD value as PATCH and ignore REVISION numbers.

For information on using releases within GitHub see [Releases in a Repository](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)

# Workflow

The workflow is split into two streams - GitHub and and Visual Studio. 
1. Prep a new release in GitHub
   1. https://github.com/bcgov/registries-scanner/releases
   2. Check to make sure no releases have been created and left in draft mode. 
      - If there is a release in draft mode check:
        - It is something that was released in the past
          - Select edit release then Publish Release
          - Continue to step 1.3
        - It is the one you are currently releasing
          - Select edit release
          - Continue on step 1.5
   3. Select "Create new Release"
   4. Create a new tag 
      - The tag should reflect the new version number of the Application
      - See [Versioning](#Versioning) below for more information on updating a version number
      - Use information on changes made from step 5 to help determine the level of changes made
   5. Use "Generate Release Notes" button to auto populate all changes
      - These are pulled from PRs such that you wont have to review past work manually
   6. Save the Release as a Draft
2. In Visual Studio
   1. Update Application Version Number
      - Open the Project in Solution Explorer
      - Open `RegScan/Properties/AssemblyInfo.cs`
      - Update the lines at the very bottom for `AssemblyVersion` and `AssemblyFileVersion` 
        - Match the version number here to the GitHub version number
   2. Check manifest settings
      - Open the Project `RegScan's` Properties
      - Select the "Application" tab
      - Ensure the "Manifest" drop down is set to "Create application without a manifest"
   3. Switch to Release
      - Change the dropdown at the top of the screen from `Debug` to `Release`
      - Check that `x86` is selected and NOT `any CPU`
   4. Clean and Build
      - Right Click `Solution 'RegScan'` at the top of solution explorer
      - Select 'Clean'
        - Wait for process to finish
      - Right Click `Solution 'RegScan'` at the top of solution explorer
        - Select 'Rebuild'
          - Wait for process to finish
          - You may have to resolve errors before finalizing the release
3. Find & Test the Release
   - Open File Explorer
   - Typically under `C:\Users\<USER>\source\repos\registries-scanner\RegScan\bin\x86\Release`
     - Where <USER> is your IDIR
   - Find `RegScan.exe`
   - Try right clicking and `Run as Administrator`
     - If the app does not open check [Common Errors - Application Not Running](https://github.com/bcgov/registries-scanner/wiki/Common-Errors#application-not-running) for troubleshooting ideas
4. Placing onto Users Computers
   - The entire `Release` folder is considered the release and can be copy pasted onto users computers
     - Include all DLL, config, exe, ..., etc files are included
   - A shortcut can be made of `RegScan.exe` 
     - Or the `RegScan.exe` can be pinned to the users taskbar 
   - The first time the app is run on a users computer it may need Admin approval to run


# Versioning

## Overview

Versions typically follow this format:
<MAJOR>.<MINOR>.<PATCH>

Where each of the three items listed below indicate a numeric value consisting of digits

- MAJOR:
  - This number indicates the most severe changes
  - Indicates that changes were made that renders older versions incompatible
  - EX: External connections updated, new database
- MINOR
  - Indicates that changes were made that add functionality or features
  - These changes are backward compatible
  - EX: Adding a new type of barcode that can be scanned - without removing any of the previous barcode types
- PATCH
  - Most common version update
  - Indicates that a small fix was made to exiting features or functionality
  - Should have no noticeable changes to the end user
  - EX. Package library updated

## The Scanning Application 

### v1.0.0 

- The version that is used on the workstations and connects to COLIN and SOFI 

### v1.0.1

- The first traceable version of the application (when it was uploaded to GitHub February 2026)

### v2.0.0

- The updated version of the scanning application that connects to DRS API
- This is the version that is currently being developed
- Once the application is ready to be released to users this is the version number that should be set