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

## Example
```TypeScript
const filters: Filter[] = [{
          conditions: [{
              attribute: 'name',
              value: 'accountName'
          }]
      }],
      account = await AccountService.count(filters);
```