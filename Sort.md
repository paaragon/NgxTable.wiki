This component allows you to activate sort functionality. When it is active, user can click on table headers and an event will be fired.

This event contains info about what header has been clicked and the direction to order.

To enable sorting, you have to change the config variable `sort.enable` to `true`.

```typescript
config: NgxTableConfig = {
    sort: {
      enable: true
    },
    ...
}
```

```html
<!-- your component.html -->
<ngx-table [data]="exampleData" [config]="config" (sort)="onSort($event)"></ngx-table>
```

```typescript
// your component.ts
onSort(order: NgxTableOrder) {
 // your sort logic
}
```