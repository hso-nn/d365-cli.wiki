# CLI Command generate <schematic> [name]

### Command
```powershell
hso-d365 generate <schematic> [name]
```

### Description
CLI Command 'generate' generates schematics. The following schematics are supported:
1. [Entity](GenerateEntity)
2. [Webresource](GenerateWebresource)
3. [Model](GenerateModel)
4. [GlobalOptionSets](generateGlobalOptionSets)
5. [CustomApis](GenerateCustomApis)
6. [LicenseValidator](GenerateLicenseValidator)
7. [EnvironmentVariable](EnvironmentVariable)

### Help
Use command
```powershell
hso-d365 generate --help
```

### Examples
```powershell
hso-d365 generate Entity Account
hso-d365 generate Webresource MyFirstWebresource
```