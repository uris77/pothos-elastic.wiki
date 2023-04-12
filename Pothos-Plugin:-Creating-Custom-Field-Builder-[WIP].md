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
Create the following files: `index.ts`, `global-types.ts`, `types.ts`, `field-builder.ts` and `schema-builder.ts`.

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
       //builder we are creating:  
        export interface PothosKindToGraphQLType {
	  ElastigraphObject: 'Object';
        }


      // The `SchemaBuilder` allows us to create our custom builders. If we want to a
      // custom builder called `elastigraphObject`, we could define it as:

      export interface SchemaBuilder<Types extends SchemaTypes> {
	elastigraphObject: <
		Interfaces extends InterfaceParam<Types>[],
		Fields extends FieldMap,
		Shape extends Normalize<
			OutputShapeFromFields<Fields> &
			ParentShape<Types, Interfaces>
		>,
	>(
		name: string,
		options: ElastigraphTypeOptions<Types, Interfaces, Fields, Shape>
	) => ObjectRef<Types>;			

     }


     // The `ElastigraphTypeOptions` and the `ElastigraphObjectRef` are doing a lot of heavy lifting
    // for us. We should define all our type options in `global-types.ts`. If we have multiple
    // builders, we could have a type option for each builder. In this example, we can define the type
    // option we need as:
     export type ElasticsearchTypeOptions<
	Types extendds SchemaTypes,
	Interfaces extends InterfaceParam<Types>[],
	Fields extends FieldMap,
	Shape> = Omit<
		PothosSchemaTypes.ObjectTypeOptions<Types, Shape> |
			ObjectTypeWithInterfaceOptions<
				Types, 
				Shape, 
				Interfaces>, 
		'fields'> // Omit the default `fields` so we can overwrite 
		& {
			fields?: ElastigraphObjectFieldsShape<Types, Field, Shape>;
		};

   
   }

}

```

## Define Utility Types used inside `global-types.ts`

The `elastigraphObject` builder we defined requires that we define an `OutputShapeFromFields` type. The  `ElasticsearchTypeOptions` also requires that we define an `ElastigraphObjectFieldsShape` type. These "utility types" are by convention defined inside a `types.ts` file:

```typescript

export type OutputShapeFromFields<Fields extends FieldMap> =
  NullableToOptional<{
    [K in keyof Fields]: Fields[K] extends FieldRef<infer T> ? T : never;
 }>;

// ElastigraphObjectFieldsShape is a type that will allow us to define our custom field builder.
export type ElastigraphObjectFieldsShape<
	Types extends SchemaTypes,
	Fields extends FieldMap,
	Shape
> = (t: ElastigraphFieldBuilder<Types, Shape>) => Fields;	
```

## Implement the Custom Field Builder

The `ElastigraphObjectFieldsShape` overwrites the default pothos field builder with our custom one (ElastigraphFieldBuilder). But we have not implemented it yet. We implement this in the `field-builder.ts` file:

```typescript
import { FieldBuilder, NormalizeArgs, SchemaTypes } from '@pothos/core';  
  
type KeywordFieldOptions<  
	Types extends SchemaTypes,  
	ParentShape,  
	Nullable extends boolean,  
	IsList extends boolean,  
	ResolveReturnShape  
> = Omit<  
	PothosSchemaTypes.ObjectFieldOptions<  
		Types,  
		ParentShape,  
		IsList extends true ? ['String'] : 'String',  
		Nullable,  
		{},  
		ResolveReturnShape  
>	,  
	'resolve' | 'args' | 'type'  // These will be implemented in our custom field builder
> 	& { list: IsList };  
  
export class ElasticsearchFieldBuilder<  
	Types extends SchemaTypes,  
	Shape = {}  
> extends FieldBuilder<Types, Shape, 'Object'> {  
	constructor(name: string, builder: PothosSchemaTypes.SchemaBuilder<Types>) {  
		super(name, builder, 'Object', 'Object');  
	}  
	  
	keyword<
		Nullable extends boolean, 
		IsList extends boolean, 
		ResolveReturnShape>(  
		...args: NormalizeArgs<  
		[  
			options: KeywordFieldOptions<  
			Types,  
			Shape,  
			Nullable,  
			IsList,  
			ResolveReturnShape  
        >	
	]  
  >	 
) {  
	const [{ list, ...options }] = args;  
	  
	return this.field({  
			...options,  
			type: list ? ['String'] : 'String',  
			resolve: () => 'test' as never,  
		});  
	}  
}

```

This __adds__ a `keyword` field builder but does not remove any of the default ones. With this plugin we can do:

```typescript
const builder = new SchemaBuilder(
      {plugins: [ElastigraphPlugin]}
    );

    builder.elastigraphObject('Movie', {
      fields: (t) => ({
        title: t.keyword({ list: true, nullable: true }),
      })
    });
```








