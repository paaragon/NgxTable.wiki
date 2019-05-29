The configuration Object can customize the table behaviour to your necesities.

To use it you have to declare it in your *component.ts* and pass it throught input binding to the ngx-table component in your component.html.

```typescript
const config: NgxTableConfig = {
  // config options
};
```

```html
<ngx-table [data]="data" [config]="config"></ngx-table>
```

## Default config

| property                  | default | description |
| ------------------------- | ------- | ----------- |
| sort.enable               | false   | Enable / disable sort functionality |
| filter.enable             | false   | Enable / disable filter functionality |
| filter.debounceTime       | 200     | Waiting time between key press and fire filter event. |
| filter.validations        | null    | Array with validations per field. Only necesary the fields you want to validate. |
| filter.lock               | null    | Array with field names that you want to lock in filtering |
| filter.operators          | null    | Array with operators available on filter |
| create.enable             | false   | Enable / disable creation functionality |
| create.validations        | null    | Array with validations per field |
| create.lock               | null    | Array with field names that you want to lock in creation |
| delete.enable             | false   | Enable / disable delete functionality |
| edit.enable               | false   | Enable / disable edit functionality |
| edit.longContent          | 20      | Size where edit input become a textarea |
| edit.lock                 | null    | Array with field names that you want to lock in edition |
| edit.validations          | null    | Array with validations per field |
| paginator.enable          | false   | Enable / disable pagination functionality |
| paginator.elementsPerPage | 10      | Number of elements to show in a page|
| paginator.visiblePages    | 5       | Number of pages visible in paginator |


## Config interface

```typescript
interface NgxTableConfig {
    placeholders?: NgxTablePlaceholders;
    sort?: {
        enable?: boolean
    };
    filter?: {
        enable: boolean,
        debounceTime?: number,
        validations?: {
            [key: string]: {
                regex: string,
                errorMsg: string
            }
        },
        lock?: string[],
        operators?: NgxTableOperator[]
    };
    create?: {
        enable: boolean,
        validations?: {
            [key: string]: {
                regex: string,
                errorMsg: string,
                optional: boolean
            }
        },
        lock?: string[]
    };
    delete?: {
        enable: boolean
    };
    edit?: {
        enable: boolean,
        longContent?: number,
        lock?: string[],
        validations?: {
            [key: string]: {
                regex: string,
                errorMsg: string,
                optional: boolean
            }
        },
    };
    paginator?: {
        enable: boolean,
        elementsPerPage?: number,
        visiblePages?: number
    };
}
```