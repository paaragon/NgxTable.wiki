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