# .NET 10.0 Upgrade Plan

## Execution Steps

Execute steps below sequentially one by one in the order they are listed.

1. Validate that an .NET 10.0 SDK required for this upgrade is installed on the machine and if not, help to get it installed.
2. Ensure that the SDK version specified in global.json files is compatible with the .NET 10.0 upgrade.
3. Upgrade SimpleToolkit.Core.csproj
4. Upgrade SimpleToolkit.SimpleShell.csproj
5. Upgrade SimpleToolkit.SimpleShell.Controls.csproj
6. Upgrade Sample.Core.csproj
7. Upgrade Sample.SimpleShellSharpnadoTabs.csproj
8. Upgrade Sample.SimpleShellTopBar.csproj
9. Upgrade Sample.SimpleShell.csproj
10. Upgrade Playground.Original.csproj
11. Run unit tests to validate upgrade in the projects listed below:
  - Sample.Core.csproj
  - Sample.SimpleShellSharpnadoTabs.csproj
  - Sample.SimpleShellTopBar.csproj
  - Sample.SimpleShell.csproj

## Settings

This section contains settings and data used by execution steps.

### Excluded projects

Table below contains projects that do belong to the dependency graph for selected projects and should not be included in the upgrade.

| Project name                                   | Description                 |
|:-----------------------------------------------|:---------------------------:|

### Aggregate NuGet packages modifications across all projects

NuGet packages used across all selected projects or their dependencies that need version update in projects that reference them.

| Package Name                        | Current Version | New Version | Description                                   |
|:------------------------------------|:---------------:|:-----------:|:----------------------------------------------|
| Microsoft.Extensions.Logging.Debug  |   9.0.0         |  10.0.0     | Recommended for .NET 10.0                     |

### Project upgrade details
This section contains details about each project upgrade and modifications that need to be done in the project.

#### SimpleToolkit.Core modifications

Project properties changes:
<<<<<<< HEAD
  - Target frameworks should be changed from `net9.0;net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0` to `net10.0;net10.0-android;net10.0-ios;net10.0-maccatalyst;net10.0-windows10.0.19041.0;net10.0-windows`
=======
  - Target frameworks should be changed from `net9.0;net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0` to `net9.0;net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0;net10.0-windows`
>>>>>>> a2658fc (Fix XML declaration encoding inconsistencies)

#### SimpleToolkit.SimpleShell modifications

Project properties changes:
<<<<<<< HEAD
  - Target frameworks should be changed from `net9.0;net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0` to `net10.0;net10.0-android;net10.0-ios;net10.0-maccatalyst;net10.0-windows10.0.19041.0;net10.0-windows`
=======
  - Target frameworks should be changed from `net9.0;net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0` to `net9.0;net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0;net10.0-windows`
>>>>>>> a2658fc (Fix XML declaration encoding inconsistencies)

#### SimpleToolkit.SimpleShell.Controls modifications

Project properties changes:
<<<<<<< HEAD
  - Target frameworks should be changed from `net9.0;net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0` to `net10.0;net10.0-android;net10.0-ios;net10.0-maccatalyst;net10.0-windows10.0.19041.0;net10.0-windows`
=======
  - Target frameworks should be changed from `net9.0;net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0` to `net9.0;net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0;net10.0-windows`
>>>>>>> a2658fc (Fix XML declaration encoding inconsistencies)

#### Sample.Core modifications

Project properties changes:
<<<<<<< HEAD
  - Target frameworks should be changed from `net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0` to `net10.0-android;net10.0-ios;net10.0-maccatalyst;net10.0-windows10.0.19041.0;net10.0-windows`
=======
  - Target frameworks should be changed from `net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0` to `net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0;net10.0-windows`
>>>>>>> a2658fc (Fix XML declaration encoding inconsistencies)

NuGet packages changes:
  - Microsoft.Extensions.Logging.Debug should be updated from `9.0.0` to `10.0.0` (*recommended for .NET 10.0*)

#### Sample.SimpleShellSharpnadoTabs modifications

Project properties changes:
<<<<<<< HEAD
  - Target frameworks should be changed from `net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0` to `net10.0-android;net10.0-ios;net10.0-maccatalyst;net10.0-windows10.0.19041.0;net10.0-windows`
=======
  - Target frameworks should be changed from `net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0` to `net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0;net10.0-windows`
>>>>>>> a2658fc (Fix XML declaration encoding inconsistencies)

NuGet packages changes:
  - Microsoft.Extensions.Logging.Debug should be updated from `9.0.0` to `10.0.0` (*recommended for .NET 10.0*)

#### Sample.SimpleShellTopBar modifications

Project properties changes:
<<<<<<< HEAD
  - Target frameworks should be changed from `net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0` to `net10.0-android;net10.0-ios;net10.0-maccatalyst;net10.0-windows10.0.19041.0;net10.0-windows`
=======
  - Target frameworks should be changed from `net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0` to `net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0;net10.0-windows`
>>>>>>> a2658fc (Fix XML declaration encoding inconsistencies)

NuGet packages changes:
  - Microsoft.Extensions.Logging.Debug should be updated from `9.0.0` to `10.0.0` (*recommended for .NET 10.0*)

#### Sample.SimpleShell modifications

Project properties changes:
<<<<<<< HEAD
  - Target frameworks should be changed from `net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0` to `net10.0-android;net10.0-ios;net10.0-maccatalyst;net10.0-windows10.0.19041.0;net10.0-windows`
=======
  - Target frameworks should be changed from `net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0` to `net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0;net10.0-windows`
>>>>>>> a2658fc (Fix XML declaration encoding inconsistencies)

NuGet packages changes:
  - Microsoft.Extensions.Logging.Debug should be updated from `9.0.0` to `10.0.0` (*recommended for .NET 10.0*)

#### Playground.Original modifications

Project properties changes:
<<<<<<< HEAD
  - Target frameworks should be changed from `net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0` to `net10.0-android;net10.0-ios;net10.0-maccatalyst;net10.0-windows10.0.19041.0;net10.0-windows`
=======
  - Target frameworks should be changed from `net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0` to `net9.0-android;net9.0-ios;net9.0-maccatalyst;net9.0-windows10.0.19041.0;net10.0-windows`
>>>>>>> a2658fc (Fix XML declaration encoding inconsistencies)
