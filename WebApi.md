# WebApi
The WebApi is a wrapper around the [Xrm.WebApi](https://docs.microsoft.com/en-us/powerapps/developer/model-driven-apps/clientapi/reference/xrm-webapi). It stays as close to the [Xrm.WebApi](https://docs.microsoft.com/en-us/powerapps/developer/model-driven-apps/clientapi/reference/xrm-webapi) as possible without unneeded special logic, etc.

# List of methods
* [retrieveMultipleRecords](#retrieveMultipleRecords)
* [retrieveRecord](#retrieveRecord)
* [updateRecord](#updateRecord)
* [createRecord](#createRecord)
* [upsertRecord](#upsertRecord)
* [count](#count)
* [executeAction](#executeAction)

## Data methods
Data methods are used by the [Generated Entity Service class](GenerateEntity). Use that class instead of the WebApi data methods.

### retrieveMultipleRecords
#### params
* entityLogicalName: string
* options: [MultipleSystemQueryOptions](MultipleSystemQueryOptions)
* maxPageSize?: number

```TypeScript
const options: MultipleSystemQueryOptions = {select: ['name']},
      accounts = await WebApi.retrieveMultipleRecords('account', options),
      accounts = await AccountService.retrieveMultipleRecords(options); // Recommended
```

### retrieveRecord
#### params
* entityLogicalName: string
* id: string
* options: [SystemQueryOptions](SystemQueryOptions)

```TypeScript
const entity = formContext.data.entity,
      id = entity.getId(),
      options: SystemQueryOptions = {select: ['name']},
      account = await WebApi.retrieveRecord('account', id, options),
      account = await AccountService.retrieveRecord(id, options); // Recommended
```

### updateRecord
#### params
* entityLogicalName: string
* id: string
* model: [Model](GenerateEntity)

```TypeScript
const entity = formContext.data.entity,
      id = entity.getId(),
      model: AccountModel = {
          accountid: id,
          name: 'updatedName'
      },
      account = await WebApi.updateRecord('account', id, model),
      account = await AccountService.updateRecord(id, model); // Recommended
```

### createRecord
#### params
* entityLogicalName: string
* model: [Model](GenerateEntity)
```TypeScript
const entity = formContext.data.entity,
      model: AccountModel = {
          name: 'accountName'
      },
      account = await WebApi.createRecord('account', model),
      account = await AccountService.createRecord(model); // Recommended
```
### upsertRecord
#### params
* entityLogicalName: string
* model: [Model](GenerateEntity)

```TypeScript
const entity = formContext.data.entity,
      id = entity.getId(),
      model = {
          accountid: id,
          name: 'accountName'
      },
      account = await WebApi.upsertRecord('account', model),
      account = await AccountService.upsertRecord(model); // Recommended
```

### count
#### params
* entityLogicalName: string
* filters: [Filter](WebApiFilter)[]

```TypeScript
const filters: Filter[] = [{
          conditions: [{
              attribute: 'name',
              value: 'accountName'
          }]
      }],
      nrAccounts = await WebApi.count('account', filters),
      nrAccounts = await AccountService.count(filters); // Recommended
```

### executeAction
#### params
* actionName: string
* data?: any
* entityLogicalName?: string
* id?: string

```TypeScript
const me = await WebApi.executeAction('WhoAmI');
```
