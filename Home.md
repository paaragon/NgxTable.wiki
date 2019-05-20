This library offers an Angular component that allows you to display your data in a table.

This table handles different events that can be implemented by the developers that use it.

The events are the following:

- [Sort](Sort)
- [Filter](Filter)
- [Create](Create)
- [Edit](Edit)
- [Delete](Delete)
- [Pagination](Pagination)

## Instalation

`npm install --save @paaragon/ngx-table`

## Dependencies

[WIP]

## Usage

```typescript
// component.ts
const exampleData: any[] = [
    { name: 'Delbert', lastname: 'Keeling', birthdate: new Date(1990, 1, 21), company: 'Gislason, Braun and Kerluke', salary: 30432 },
    { name: 'Karine', lastname: 'Rice', birthdate: new Date(1982, 3, 1), company: 'Thiel - Connelly', salary: 29188 },
    { name: 'Rachelle', lastname: 'Flatley', birthdate: new Date(1985, 10, 16), company: 'Bradtke, Donnelly and Gottlieb', salary: 27026 },
    { name: 'Gardner', lastname: 'Lindgren', birthdate: new Date(1982, 9, 20), company: 'Crist - Klein', salary: 52676 }
];
```
```html
<!-- component.html -->
<ngx-table [data]="exampleData"></ngx-table>
```

## Config

[WIP]
