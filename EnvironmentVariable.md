# CLI Command generate EnvironmentVariable

### Command
```powershell
hso-d365 generate EnvironmentVariable
```

### Description
CLI Command 'generate EnvironmentVariable' generates a folder EnvironmentVariable.

### Generated files
Following files will be generated:
1. src/EnvironmentVariable/EnvironmentVariable.service.ts
2. src/EnvironmentVariable/EnvironmentVariable.model.ts

### EnvironmentVariable.service.ts
This is a service class similar as generated for Entities. It contains the Solution Environment Variables getters.

#### Example
```typescript
export class EnvironmentVariableService {
    // Method generated for you
    public static async getYourEnvVar(): Promise<string> {
        // logic generated for you
    }

    //
}
```

#### Example in form
```typescript
static async onLoad(executionContext: Xrm.Events.EventContext): Promise<void> {
    const myVar = await EnvironmentVariableService.getYourEnvVar();
}
```
####


### EnvironmentVariable.model.ts
This is a model class similar as generated for Entities. You don't have to look into this one.

### Help
Use command
```powershell
hso-d365 generate EnvironmentVariable --help
```
