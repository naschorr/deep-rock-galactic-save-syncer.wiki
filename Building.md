## Requirements
### Dotnet
- dotnet 7 for Core/GUI projects
- dotnet 5 for CssBuilder

Additional flavors of dotnet can be installed via the Visual Studio installed. Select "Individual Components" and then pick the dotnet 5 runtime.

### Electron.NET
Electron.NET is split up into "ElectronNET.API" and "ElectronNET.CLI". The GUI.csproj specifies the API, but for building we need to install the CLI as well. Install that with: `dotnet tool install ElectronNET.CLI -g`. This gives access to the `electronize` command.

## Performing the Build
With the dependencies installed, navigate to the GUI project directory, and then run: `electronize build /target win`

Once the build finishes, it'll be available at: "DeepRockGalacticSaveSyncer/GUI/bin/Desktop/DRG Save Syncer Setup [version].exe"
