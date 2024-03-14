# Manual Building
## Requirements
### Dotnet
- dotnet 7 for Core/GUI projects
- dotnet 6 for Electron.NET CLI
- dotnet 5 for CssBuilder

Additional flavors of dotnet can be installed via the Visual Studio installed. Select "Individual Components" and then pick the appropriate dotnet runtimes.

### Electron.NET
Electron.NET is split up into "ElectronNET.API" and "ElectronNET.CLI". The GUI.csproj specifies the API, but for building we need to install the CLI as well. Install that with: `dotnet tool install ElectronNET.CLI -g`. This gives access to the `electronize` command.

## Performing the Build
With the dependencies installed, navigate to the GUI project directory, and then run: `electronize build /target win`

Once the build finishes, it'll be available at: "DeepRockGalacticSaveSyncer/GUI/bin/Desktop/DRG Save Syncer Setup [version].exe"

# Automatic Building
Just complete a pull request into main! Make sure to update the version strings in the `*.csproj` files, as well as the `electron.manifest.json`.