# CLI Command generate Entity [name]

### Command
```powershell
hso-d365 generate Entity [name]
```

### Description
CLI Command 'generate Entity' generates an Entity.

## Generated files
Following files will be generated:
1. src/[name]/[name].form.ts
2. src/[name]/[name].model.ts
3. src/[name]/[name].service.ts
4. src/[name]/[name].ts

## Configuration
An entry will be added for you in webpack.config.js file.

## [name].ts
This is the root file. It mentions the function you have to add to your D365 form or ribbon:
* onLoad function for your form (take care to check the 'pass formcontext' checkbox)
* myRibbonMethod for your ribbon

## [name].form.ts
This is the file for form logic. The onLoad is the starting point for all your business logic.

## [name].model.ts
This file contains all fields/NavigationPropertyNames for the odata query. The [name].service.ts class needs it.

## [name].service.ts
This file wraps the Xrm.WebApi methods and also knows the logicalName. Normally you use the Service class in your Form class instead of using the WebApi class directly.
See more about [WebApi](WebApi).

### Help
Use command
```powershell
hso-d365 generate Entity --help
```

### Example
```typescript
import {Translation} from '../translation/Translation';
import {AccountService} from './Account.service';
import {AccountModel} from './Account.model';

export class EntityForm {
    static async onLoad(executionContext: Xrm.Events.EventContext): Promise<void> {
        const accounts: AccountModel[] = await AccountService.retrieveMultipleRecords({
            select: ['name', 'description'],
            filters: [{
                type: 'and',
                conditions: [{
                    attribute: 'name',
                    operator: 'eq',
                    value: 'test'
                }]
            }]
        });
        console.log(accounts.length);
    }
}
```