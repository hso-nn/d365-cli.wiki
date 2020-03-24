# Filter interface

The filter interface wraps the complex, hard to read and hard to write [$filter](https://docs.microsoft.com/en-us/powerapps/developer/model-driven-apps/clientapi/reference/xrm-webapi/retrievemultiplerecords).

It uses [Condition](WebApiCondition).

```TypeScript
type FilterType = 'and' | 'or' | 'not';
export interface Filter {
    type?: FilterType;
    conditions: Condition[];
    filters?: Filter[];
}
```