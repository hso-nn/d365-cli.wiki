# MultipleSystemQueryOptions interface

The MultipleSystemQueryOptions interface wraps the complex, hard to read and hard to write [query options $select, $filter, $expand, $orderby](https://docs.microsoft.com/en-us/powerapps/developer/model-driven-apps/clientapi/reference/xrm-webapi/retrievemultiplerecords).

It uses [Filter](WebApiFilter) and extends [SystemQueryOptions](SystemQueryOptions).

```TypeScript
type Order = 'asc' | 'desc';
interface OrderBy {
    attribute: string;
    order?: Order;
}
export interface MultipleSystemQueryOptions extends SystemQueryOptions {
    filters?: Filter[];
    orders?: OrderBy[];
    top?: number;
}
```