# Filter interface

The Filter interface wraps the complex, hard to read and hard to write [$filter](https://docs.microsoft.com/en-us/powerapps/developer/model-driven-apps/clientapi/reference/xrm-webapi/retrievemultiplerecords).

It uses [Condition](WebApiCondition).

```TypeScript
type FilterType = 'and' | 'or' | 'not';
export interface Filter {
    type?: FilterType;
    conditions: Condition[];
    filters?: Filter[];
}
```

## Example simple Filter
```TypeScript
const filters: Filter[] = [{
          conditions: [{
              attribute: 'name',
              value: 'accountName'
          }]
      }],
      nrAccounts = await AccountService.count(filters);
```

## Example or Filter
```TypeScript
const filters: Filter[] = [{
          type: 'or',
          conditions: [{
              attribute: 'name',
              value: 'accountName'
          }, {
              attribute: 'description',
              value: 'some description'
          }]
      }],
      nrAccounts = await AccountService.count(filters);
```

## Example multiple Filter
```TypeScript
const filters: Filter[] = [{
          conditions: [{
              attribute: 'name',
              value: 'accountName'
          }]
      }, {
          conditions: [{
              attribute: 'description',
              value: 'some description'
          }]
      }]
      nrAccounts = await AccountService.count(filters);
```

## Example nested Filter
```TypeScript
const filters: Filter[] = [{
          conditions: [{
              attribute: 'name',
              value: 'accountName'
          }],
          filters: [{
              conditions: [{
                  attribute: 'description',
                  value: 'some description'
              }]
          }]
      }],
      nrAccounts = await AccountService.count(filters);
```