# CLI Command deploy

### Command
```powershell
hso-d365 deploy
```

### Description
CLI Command 'deploy' will [build](CommandBuild) the project distribution files and uploads them to your D365 environment.
Before deployment make sure the files are built by using the following command:
```powershell
npm run build:prod
```

### Force option
Use command
```powershell
hso-d365 deploy --force
```

### Help
Use command
```powershell
hso-d365 deploy
```

### Examples
```powershell
hso-d365 deploy
```