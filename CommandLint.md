# CLI Command lint

### Command
```powershell
hso-d365 lint
```

### Description
CLI Command 'lint' generates schematics. The following schematics are supported:
1. [Entity](GenerateEntity)
2. [Webresource](GenerateWebresource)
3. [LicenseValidator](GenerateLicenseValidator)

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