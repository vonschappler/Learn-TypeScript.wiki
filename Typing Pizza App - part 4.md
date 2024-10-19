## Adding array type definitions to Pizza App

After reviewing our Pizza Application, we can see there are still a few TypeScript warnings that need to be fixed.

One of those warnings is related to the correct type declaration for the **orderQueue** variable.

This is easy to solve using array types.

<hr>

## Using array types on the Pizza App

As mentioned above, to fix the orderQueue warning, all that is required is to apply the knowlege attained about array types and change add the correct type to the variable declaraltion, like so:

```ts
const orderQueue: Order[] = [];
```

<hr>

## The final TypeScript warning

There is one small thin that needs to be fixed on the Pizza Application and that is dealing with the possibility where an order may not exist when we try to find a given order to set that as completed.

This can easyly be solved by adding an if clause, similar to the one we added to the function **placeOrder**, returning out from it in case there is not order with the specified id.

```ts
if (!order) {
  console.error(`There is no order with the id ${orderId}`);
  return;
}
```

By doing this - there will be no more warnings coming from TypeScript.

> [!important]
> Keep in mind that having no more warnings from TypeScript is not the same as our code not having any errors. It just boosts our confidence des developers that we minimized the possible errors in the code.

