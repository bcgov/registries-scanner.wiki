# Resources

The Scanning Application uses semantic versioning. To learn more about this style of versioning see:
- [Semantic Versioning Documentation](https://semver.org/)
- [Microsoft Versioning Guide](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/versioning)

> [!NOTE]
> Microsoft versioning uses the form <MAJOR>.<MINOR>.<BUILD>.<REVISION>. To match semantic versioning use BUILD value as PATCH and ignore REVISION numbers.

For information on using releases within GitHub see [Releases in a Repository](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository)

# Workflow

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
      -  Open the Project `RegScan`s Properties
      - Select the "Publish" tab
      - Under Publish Version update the values as required
   2. From `RegScan`s Properties -> Publish -> Publish Wizard or Visual Studios menu bar Build -> Publish
   3. Use a local folder to save the published application to
   4. "How will users install the application?"
      - From a CS-ROM or DVD-ROM
   5. "Where will the application check for updates?"
      - The application will not check for updates
   6. Review the information and select "Finish" when ready
   7. Wait for the process to complete then continue with step 3.
3. A file explorer should launch with the newly published application files
   - Right click `setup.exe` 
   - "Run as Administrator"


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