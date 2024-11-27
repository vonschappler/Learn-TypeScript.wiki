## Using utility classes on Pizza App

Now that we know what utility types are, it's time for us to refactor our code by fixing some type warnings as well as also making use of the utility types we learnt previsouly to make a more appropriate type checking.

This consists into:

1. Fixing the function `addNewPizza` by setting the correct return type

## Applying the solution

In order to fix the warning we have currecntly, the best way is to make use of the utility type **Omit** in our code, like so:

```typescript
type NewPizza = Omit<Pizza, 'id'>;
// rest of the code

const addNewPizza = (newPizzaObj: NewPizza): Pizza => {
  const newPizza: Pizza = { id: pizzaId++, ...newPizzaObj };
  menu.push(newPizza);
  return newPizza;
};

// rest of the code
```
