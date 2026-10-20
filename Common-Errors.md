# Overview

Provides context for errors common to the application and development process. If new errors are encountered on a regular basis add them to the details below. 

## Visual Studio

### License Expiration

The Enterprise and Professional versions of Visual Studio are only available on trial periods. If one of these versions are used their trial period can expire within 2-6 months. Because this application is open source and little to no team working on it actively the community version of Visual Studio can be used. 

[Visual Studio Community Version](https://visualstudio.microsoft.com/vs/community/)

## Logs

If errors are encountered in the published application there are two log files that can be reviewed for detailed information. These files should be accessible by any user on the workstation. These logs are saved based off of the `LogPath` environment variable - the folder locations listed below are based off this variable as a starting point. 

1. Application Logs
   - Located at: `<LogPath>\log.txt`
   - The application logs can be used to see more detailed information on any errors hit

2. TWAIN Driver Logs
   - Located at: `<LogPath>\vstwain.log`
   - Auto-generated logs from TWAIN driver

<details>

<summary>Notes and Limitations</summary>

When the `LogPath` env variable is set to an upper level folder no two users can have the application open at the same time on the same workstation. The TWAIN logs have to have their log file connected while using the TWIN driver. Since this application uses the TWAIN driver heavily the connection is established and should not be taken down until the app is closed. 

Also note that because this application is connected to two files for writing logs directly there will be file I/O delays. WinForm applications manage their own threads and reworking the solution to use async calls would relive some of the 

</details>

# Debug Session Closes Quickly & Without Warning

This is most likely due to settings that have default values within Visual Studio. If your version has been updated recently you may need to update how debugging sessions are handled:

- On the top bar of Visual Studio select Project -> Properties 
- Open the debug section
- Under Enable Debuggers -> Enable unmanaged code debugging needs to be enabled

You may have to close and reopen Visual Studio after making this change. 

# __debugbreak()

This is an annoying error. Because it is being hit on the driver level (lower than the application level) we are unable to catch it. Some protections have been put in place in an attempt to never hitting it - however There are a few different reasons that it could be hit:

1. TWAIN Device Manager repeatedly opened and closed
   - Can also be hit if a device manager exists and the application attempts to create another 
   - See the changes made in [PR#44](https://github.com/bcgov/registries-scanner/pull/44)
     - Considerable effort has been made to 'clean' the solution and remove redundant calls 
   - Search through the code for any instances of `ScannerSettingOb.OpenDeviceManager` or `new DeviceManager`
     - Ensure only one instance of `DeviceManager` is created at a time
     - Ensure that instances of `DeviceManager` are not being spun up and down multiple times while the app is running
2. A configuration file for TWAIN driver is not properly set
   - Ensure no other users have the scanning application open 
   - Try restarting the workstation
3. Can hit this if the scanner is not connected to the workstation
   - Try opening another scanning application "Windows Scan" should be pre-installed on the workstation
   - Attempt to scan 
   - If it fails here someone in the office will have to unplug and replug the scanner in
   - Restart the workstation for good measure

# Application Not Running

If you have followed the steps in [Publishing](https://github.com/bcgov/registries-scanner/wiki/Publishing) and the application will not launch review the `app.config` file. 

1. Review the `RegScan/App.config` file. 
2. Ensure there are no child elements nested within the `<appSettings configSource="Sensitive.config">` element. 
   - You can use the Git changes tab to review any changes that have been made. 
