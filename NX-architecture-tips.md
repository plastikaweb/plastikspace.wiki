Extracted from "Lightweight Angular with Standalone Components" and “Enterprise Angular: Micro Frontends and Moduliths with Angular” (https://www.angulararchitects.io)

Each book has its own repository:
- https://github.com/manfredsteyer/demo-nx-standalone
- https://github.com/manfredsteyer/strategic-design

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

## Migrating for Angular Standalone Components

> "Feature libraries contain smart components that implement use cases, while UI libraries house reusable dump components. Domain libraries encapsulate the client-side domain model and services that operate on it, and utility libraries group general utility functions."

> “With the linting rules mentioned, it can now be ensured that each layer may only access the layers below it. Access to other domains can also be prevented. Libraries from the Booking area are therefore not allowed to access libraries in Boarding. If you want to use certain constructs across domains, they should be placed in the shared area, for example.”


<img width="542" alt="Captura de pantalla 2023-01-01 a les 16 32 41" src="https://user-images.githubusercontent.com/5324001/210176347-1191196b-95cb-470c-bcfa-ea333e3dee35.png">

<img width="306" alt="Captura de pantalla 2023-01-01 a les 16 34 06" src="https://user-images.githubusercontent.com/5324001/210176377-596ad2df-9a3a-4e31-a408-1a11a3391fa2.png">

<img width="840" alt="Captura de pantalla 2023-01-01 a les 16 35 14" src="https://user-images.githubusercontent.com/5324001/210176390-bcaabbd2-5259-4b92-85d8-f73a95cc6fca.png">

## Domains are Modelled Separately

Each model is only valid for a specific area:

> “This is the key for decoupling domains from each other. While this might lead to redundancies, very often it doesn’t because each domain has a very unique perspective to its entities.”

> “This approach prevents the creation of a single confusing model that attempts to describe the whole world. Such models have too many interdependencies that make decoupling and subdividing impossible.”

