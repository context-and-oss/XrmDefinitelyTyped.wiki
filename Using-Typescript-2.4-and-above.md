Typescript 2.4 added checks for [weak types](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-4.html). This meant they changed the interface "Account" located in their standard library, such that it required displayname and id. Therefore it was no longer possible to use the type Account in XDT, without specifying a displayname and id.

Our proposed fix is to use the namespace functionality of XDT. When generating entities for either the Web or REST API, you can specify a string parameter along with it. All the generated types will be wrapped by a namespace with the specified name.

This means if you specify the namespace as "XDT" and you previously wrote
```typescript
const entity: Account = {
    ...
};
```

You now write
```typescript
const entity: XDT.Account = {
    ...
};
```

This fixes the issue introduced in 2.4 related to the modified interface in the standard library.