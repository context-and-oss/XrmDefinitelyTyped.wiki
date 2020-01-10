Version 5.0.0 introduced breaking changes to the `Xrm.ExecutionContext` type.

You probably use this type in all your onLoad functions in similar way to this
```typescript
export function onLoad(context: Xrm.ExecutionContext<any>) {
    let formContext = <Form.account.Main.Account>context.getFormContext()
```
Instead, you now have to write this.

```typescript
export function onLoad(context: Xrm.ExecutionContext<any,any>) {
    let formContext = <Form.account.Main.Account>context.getFormContext()
```
For other instances where you used `Xrm.ExecutionContext` refer to the table [here](https://github.com/delegateas/XrmDefinitelyTyped/pull/159) for what you type you should provide.