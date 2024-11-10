## Narrowing types in on Pizza App

Instead of having a theorical introduction to to the concept of narrowed types, let's take a practical approcah on how to work with it.

In order to do so, let's think about creating a helper function what would allow us to get any pizza detail, given either the pizza id or its name.

Because `id` property on pizza is a number and `name`is a string, what happens is that TypeScript expect us to narrow types - being as explicity as possible - in the body of the function, while hadling each type:

- by adding if-elseif statements for each type
- by adding if-elseif-else statements for each type and specifying what would happen by default (in case a wrong type is used)

<hr>

## Creating the `getPizzaDetail` helper function:

The way in which that function could be created is presented on the code below:

```typescript
const getPizzaDetail = (identifier: string | number) => {
  if (typeof identifier === 'string') {
    return menu.find(
      (pizza) => pizza.name.toLowerCase() === identifier.toLowerCase()
    );
  } else {
    return menu.find((pizza) => pizza.id === identifier);
  }
};
```

There will be cases in which this typescript function may be used inside plain javascript code, and because Javascript won't handle type cheking, it's totally normal (and accecptible) that someone using the function `getPizzaDetail` write something like this

```js
const pizza = getPizzaDetail(true);
```

What happens in this case is that because we were not explicity as we should, the line of code above will be executed normally and it can return unwanted / unexpected results to the user (in this case, this returns `undefined`).

So to prevent this from happning, the best approach is then to add a "default" clause to the function we added to the code, as follows:

```ts
const getPizzaDetail = (identifier: string | number) => {
  if (typeof identifier === 'string') {
    return menu.find(
      (pizza) => pizza.name.toLowerCase() === identifier.toLowerCase()
    );
  } else if (typeof identifier === 'number') {
    return menu.find((pizza) => pizza.id === identifier);
  } else {
    throw new TypeError(
      'Parameter `identifier`  must be of type string or number'
    );
  }
};
```

This will then throw an error to the user, and enforce the correct use of the types on the external JavaScript file created by the user who's trying to get the pizza detail using an invalid type of argument.
