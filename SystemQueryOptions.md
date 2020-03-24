# SystemQueryOptions interface

The SystemQueryOptions interface wraps the complex, hard to read and hard to write [$select and $expand](https://docs.microsoft.com/en-us/powerapps/developer/model-driven-apps/clientapi/reference/xrm-webapi/retrieverecord).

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