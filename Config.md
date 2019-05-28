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



## Config interface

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

