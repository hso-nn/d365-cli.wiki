# CLI Command deploy

### Command
```powershell
hso-d365 deploy
```

### Description
CLI Command 'deploy' will [build](CommandBuild) the project distribution files and uploads them to your D365 environment.
Use the default (HSO) Application Registration or register an Application Registration in the project tenant. See steps below to set it up.

### Configure Application Registration
1. In Azure Active Directory create Application registration
2. Copy client Id and put in tools/crm.json (adal/clientId)
3. In Api Permissions assign Dynamics CRM (user_impersonate)
4. Set Redirect url equal to tools/crm.json/adal/redirectUri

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