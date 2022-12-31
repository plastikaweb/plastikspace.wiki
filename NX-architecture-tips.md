Extracted from "Lightweight Angular with Standalone Components" by Manfred Steyer. (https://www.angulararchitects.io)
Take a look at https://github.com/manfredsteyer/demo-nx-standalone for code.

## Architecture with Standalone Components

> "Standalone Components make the future of Angular applications more lightweight. We don’t need NgModules anymore. Instead, we use EcmaScript modules. This makes Angular solutions more straightforward and lowers the entry barrier into the world of the framework. Thanks to the mental model, which regards standalone components as a combination of a component and a NgModule, this new form of development remains compatible with existing code.
For the grouping of related building blocks, simple barrels are ideal for small solutions. For larger projects, the transition to monorepos as offered by the CLI extension Nx seems to be the next logical step. Libraries subdivide the overall solution here and offer public APIs based on barrels. In addition, dependencies between libraries can be visualized and avoided using linting."

- use when possible standalone components over NG Modules.
- use barrels to get modularization. (pàg. 10).
- use whole barrels **when possible** to export always related classes and import as an array. (pàgin. 11).
- define paths in tsconfig file to import elements with short, pretty, and descriptive naming.

## Routing and Lazy Loading
> “The Angular team recommends to use this providers array with caution and to favor providedIn: 'root' instead. As already mentioned in a previous chapter, also providedIn: 'root' allows for lazy loading. If you just use a services provided with providedIn: 'root' in lazy parts of your application, they will only be loaded together with them.

> However, there is one situation where providedIn: 'root' does not work and hence the providers array shown is needed, namely if you need to pass a configuration to a library. I’ve already indicated this in the above example by passing a config object to my custom provideBookingDomain."

- use lazy loading of components.
- set ngrx as provider for bootstrapping apps.
- set ngrx as provider for lazy loaded slices.

