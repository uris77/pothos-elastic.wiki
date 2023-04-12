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

Elastigraph will have a few custom field builders for convenience. These will allow users to specify if a field is a `keyword`, a `text`, an int etc. Elastigraph will use this knowledge to generate the appropriate queries and input types. For example, if a fields is a `text`, Elastigraph can generate the text match input types for all text match queries.