## Adding return types to our functions

In the previous lecture we covered how to declare return types. It's now time to put this into practice by adding the correct return types to our pizza application.

We need to keep in mind though, that some functions do not return any value. The returned type for those functions is called **void type**.

One example of a **void type** return can be found on the function `addNewPizza`:

```typescript
const addNewPizza = (newPizza: Pizza) => {
  menu.push(newPizza);
};
```

Well, with that said, we can then add more explicity to our code by adding the **void type** to the function above, aswell as adding the appropriated type declarations to the oter functions:

```typescript
const addNewPizza = (newPizza: Pizza): void => {
  menu.push(newPizza);
};
/* ... */

const placeOrder = (pizzaName: string): Order | undefined => {
  /* ... */
};
const completeOrder = (pizzaName: string): Order | undefined => {
  /* ... */
};
const getPizzaDetail = (identifier: string | number): Pizza | undefined => {
  /* ... */
};
```
