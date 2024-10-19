## Adding nested type definitions to Pizza App

With the knowledge attained in the previous lectures it's now time to add the type definition to the our orders.

To do so, let's study the order object and understahd what it needs:

- Order is an object
- This object has 3 required properties:
  - id (which is number)
  - pizza (which is a Pizza object)
  - status (which is a string)

This quick overview on order, allows us to quickly reference the object type to a nested object type.

<hr>

## Using nested types on the Pizza App

After reaching the conclusion that our order type is a nested object, this type definition can be easly declared as:

```ts
type Order = {
  id: number;
  pizza: Pizza;
  status: string;
};
```
