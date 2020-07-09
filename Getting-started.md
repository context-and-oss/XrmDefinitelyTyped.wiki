Getting started
=================

Get up and running with XrmDefinitelyTyped in a few minutes by following this guide.

Prerequisities
--------------

* [TypeScript >2.0](http://www.typescriptlang.org/index.html#download-links) installed
* TypeScript is set up to compile `.ts` files in your project

Step-by-step
------------

**Setup:**

1. [Install the package via NuGet](https://www.nuget.org/packages/Delegate.XrmDefinitelyTyped)
2. Edit the `appSettings` in the configuration file (`XrmDefinitelyTyped.exe.config`) to fit your Dynamics CRM environment and needs
   (see [arguments available to XDT](Tool-usage)). 
   Avoid storing secrets in the config file and instead store them in a secure way and provide them when calling the executable. XrmDefinitlyTyped supports mixing configuration file and passed arguments.


**Usage:**

1. Run `XrmDefinitelyTyped.exe`*. This will generate the desired declaration files at the specified location (or in the current folder if none specified)
3. Make sure your `tsconfig.json` file includes the generated typings in the TypeScript context
2. Create a TypeScript file, or convert your old .js files to .ts
4. Making form logic? Cast the `Xrm.Page` object to the form you are coding towards
5. Start coding!

*: Since `.exe` files can not be run directly from Visual Studio (out-of-the-box at least), script files are included in the package to enable you to run it from the IDE (Powershell: `Run.ps1`, or F#: `Run.fsx`).

Recommended form script file-setup
----------------------
With the release of Dynamics CRM v9, `Xrm.Page` has been deprecated. This means that if you are developing towards version 9 or newer, you should use a different file-setup.

### Using Dynamics CRM v9 and above

You can get the form context via the execution context on CRM function handlers, and cast it to the desired form type:

```typescript
namespace DG.Contact {
    var Form: Form.contact.Main.Information;

    export function onLoad(executionContext: Xrm.ExecutionContext<any,any>) {
        Form = <Form.contact.Main.Information> executionContext.getFormContext();
        // Code here..
        Form.getAttribute("firstname");
    }
}
```
Remember to tick 'Pass execution context as first parameter' in CRM, when adding your function to the form.

### Using Dynamics CRM v8 and below

Either make a new variable (i.e. `Form`), and set it to `Xrm.Page` casted to the desired form type:

```typescript
namespace DG.Contact {
    const Form = <Form.contact.Main.Information> Xrm.Page;

    export function onLoad() {
        // Code here..
        Form.getAttribute("firstname");
    }
}
```

Or declare the Xrm object to be the form your want it to match:

```typescript
namespace DG.Contact {
    declare var Xrm: Xrm<Form.contact.Main.Information>;

    export function onLoad() {
        // Code here..
        Xrm.Page.getAttribute("firstname");
    }
}
```

(Older) Video Guide
------------

[![XrmDefinitelyTyped: Setup, configuration, and usage](http://img.youtube.com/vi/kOj8AAylJIs/0.jpg)](http://www.youtube.com/watch?v=kOj8AAylJIs)

