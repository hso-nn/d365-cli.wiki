# WebApi
The WebApi is a wrapper around the [Xrm.WebApi](https://docs.microsoft.com/en-us/powerapps/developer/model-driven-apps/clientapi/reference/xrm-webapi). It stays as close to the [Xrm.WebApi](https://docs.microsoft.com/en-us/powerapps/developer/model-driven-apps/clientapi/reference/xrm-webapi) as possible without unneeded special logic, etc.



## Data methods
Data methods are used by the [Generated Entity Service class](GenerateEntity). Use that class instead of directly the WebApi data methods.

### retrieveMultipleRecords
```TypeScript
const accounts = await WebApi.retrieveMultipleRecords('account', {select: ['name']});
const accounts = await AccountService.retrieveMultipleRecords({select: ['name']}); // Recommended
```

### retrieveRecord
```TypeScript
const entity = formContext.data.entity,
      id = entity.getId(),
      account = await WebApi.retrieveRecord('account', id, {select: ['name']}),
      account = await AccountService.retrieveRecord(id, {select: ['name']}); // Recommended
```

### updateRecord
```TypeScript
const entity = formContext.data.entity,
      id = entity.getId(),
      account = await WebApi.updateRecord('account', id, {accountid: id, name: 'updatedName}),
      account = await AccountService.updateRecord(id, {accountid: id, name: 'updatedName'}); // Recommended
```

### createRecord
```TypeScript
const entity = formContext.data.entity,
      account = await WebApi.createRecord('account', {name: 'accountName}),
      account = await AccountService.createRecord({name: 'accountName'}); // Recommended
```
### upsertRecord
```TypeScript
const entity = formContext.data.entity,
      id = entity.getId(),
      account = await WebApi.upsertRecord('account', {accountid: id, name: 'accountName}),
      account = await AccountService.upsertRecord({accountid: id, name: 'accountName'}); // Recommended
```

### count
```TypeScript
const entity = formContext.data.entity,
      filters: Filter[] = [{
          conditions: [{
              attribute: 'name',
              value: 'accountName'
          }]
      }],
      account = await WebApi.count('account', filters),
      account = await AccountService.count(filters); // Recommended
```
