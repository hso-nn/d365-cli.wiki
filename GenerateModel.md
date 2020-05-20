# CLI Command generate Model [name]

### Command
```powershell
hso-d365 generate Model [name]
```

### Description
CLI Command 'generate Model [name]' generates a Model for an existing [generated entity](GenerateEntity). If not present in your project code yet, please [generated the entity](GenerateEntity) first.
The existing file src/[name]/[name].model.ts will be populated. The model file will contain all attributes for the $select and $expand part of odata.

### Generated files
Following files will be generated:
1. src/[name]/[name].model.ts

### Help
Use command
```powershell
hso-d365 generate Model --help
```
