# SystemQueryOptions interface

The SystemQueryOptions interface wraps the complex, hard to read and hard to write [$select and $expand](https://docs.microsoft.com/en-us/powerapps/developer/model-driven-apps/clientapi/reference/xrm-webapi/retrieverecord).

## Select
The select is an array of Entity field names. When the field name is a lookup, the code will automatically rewrite to:
_<fieldname>_value.

## Expands
The expand is an array of NavigationPropertyNames. Those are a little bit hard to find. Most times they are equal to the Schema Name and otherwise use <yourenvironment url>/api/data/v9.1/$metadata to find the matching <NavigationProperty/>.
A nested expand is not possible due to D365 restriction.

```TypeScript
interface Expand {
    attribute: string;
    select: string[];
}
export interface SystemQueryOptions {
    select: string[];
    expands?: Expand[];
}
```

## Example select
```TypeScript
const entity = formContext.data.entity,
      id = entity.getId(),
      options: SystemQueryOptions = {
          select: ['name']
      },
      account = await AccountService.retrieveRecord(id, options);
console.log(account.name);
```

## Example expand
```TypeScript
const entity = formContext.data.entity,
      id = entity.getId(),
      options: SystemQueryOptions = {
          select: ['name'],
          expands: [{
              attribute: 'owninguser',
              select: ['firstname']
          }]
      },
      account = await AccountService.retrieveRecord(id, options);
console.log(account.owninguser.firstname);
```