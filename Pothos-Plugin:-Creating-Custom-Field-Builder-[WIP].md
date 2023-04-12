This document outlines the steps for creating a custom field builder for a __Pothos Plugin__.

## What is a Custom Field Builder?

A `Field Builder` in Pothos is used when defining a field for an object, query or mutation. E.g:

```typescript
const builder = new SchemaBuilder({
  plugins: [SimpleObjectsPlugin],
});

const ContactInfo = builder.simpleObject('ContactInfo', {
  fields: (t) => ({
    //t.string is a field builder
    email: t.string({
      nullable: false,
    }),
    phoneNumber: t.string({
      nullable: true,
    }),
  }),
});
```

In the previous example, `t.string` is a field builder that will create an `email` field as a string for the `ContactInfo` object.

Elastigraph will have a few custom field builders for convenience. These will allow users to specify if a field is a `keyword`, a `text`, an int etc. Elastigraph will use this knowledge to generate the appropriate queries and input types. For example, if a field is a `text`, Elastigraph can generate the text match input types for all text match queries.

## Create Required Files
Create the following files: `index.ts`, `global-types.ts`, `types.ts` and `schema-builder.ts`.

## Define the Plugin
In `index.ts` we need to create a `pluginName` const and expose it as the default import. We then need to create a class that extends `BasePlugin` and register it with the `SchemaBuilder`:

```typescript

import SchemaBuilder, {BasePlugin, SchemaTypes} from "@pothos/core";  
import './global-types';  
import './schema-builder';  
export * from './types';  
  
const pluginName = 'elastigraph' as const;  
export default pluginName  

export class ElastigraphPlugin<Types extends SchemaTypes>
	extends BasePlugin<Types> {  
}  
  
SchemaBuilder.registerPlugin(pluginName, ElasticsearchPlugin);


```

## Create the PothosSchemaTypes Namespace
Pothos requires that we define the interfaces for our plugin in a namespace called `PothosSchemaTypes`. These are defined in the `global-types.ts` file. Inside this namespace we define the interfaces for our option types, schema builders, and custom types:

```typescript
declare global {
   export namespace PothosSchemaTypes {

	export interface Plugins<Types extends SchemaTypes> {
		// There is a weird circular dependency here. The index.ts 
		// depends on this file, and this file also depends on
		// index.ts.
		elastigraph: ElastigraphPlugin
	}

        // We can add an interface that gives pothos some hints about what kind of 
builder we are creating:  
        export interface PothosKindToGraphQLType {
	  ElastigraphObject: 'Object';
        }

   
   }

}

```






