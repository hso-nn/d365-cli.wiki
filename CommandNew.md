# CLI Command new <project>

### Command
```powershell
hso-d365 new <project> [--environment a] [--solution_deploy b] [--solution_generate c] 
                       [--solution_pcf d] [--publisher_name e] [--publisher_prefix f] [--namespace g]
```

### Description
CLI Command 'new' creates a new project. Spaces are not allowed in the project name.
You will be asked for some information. Make sure the solution and publisher name matches exactly the ones in your D365 environment.
A new folder <project>/Webresources will be created. The Webresources folder will be your project root. Execute other CLI commands from there.

### Help
Use command
```powershell
hso-d365 new --help
```

### Example
```powershell
hso-d365 new myFirstProject
```