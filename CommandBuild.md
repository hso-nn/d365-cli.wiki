# CLI Command build

### Command
```powershell
hso-d365 build
```

### Description
CLI Command 'build' builds the project distribution files in the 'dist' folder.
The dist folder has a nested structure <publisher>_/<namespace>. Please create Webresources in your D365 environment using same naming like '<publisher>_/<namespace>/Account/Account.js'. This will be done for you when using the [Deploy command](CommandDeploy).
For development you can always use any of the scripts inside package.json:
```powershell
npm run build:prod
npm run build
npm run watch
npm run start
npm run starthttps
```

### Help
Use command
```powershell
hso-d365 build --help
```

### Examples
```powershell
hso-d365 build
```