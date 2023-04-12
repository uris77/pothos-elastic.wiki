# What is a Custom Field Builder?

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