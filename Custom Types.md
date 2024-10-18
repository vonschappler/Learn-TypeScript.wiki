## Creating custom types

After having a basic idea on how to properly use basic types on a TypeScript codebase, it's time to have a glance on how to create custom types to be used on your code.

By convention those are created using the `type` keyword and the name given to type should always start with a capital leterm just like provide in the snippet below.

```ts
type CustomType = string;
```

By doing this, we can use the `CustomType`created above to declare other variables, like so:

```ts
let text: CustomType = 'Some text';
```

Keep in mind though that creating custom types over basic types can not comy handy, those are more useful when creating "union types" (more about this later) and objects.

<hr>

## Custom types on objects

For the sake of exemplification lets assume that we are working with a person object, fored by 3 properties: **name**, **age** and **isAdult**.

```ts
let person1 = {
  name: 'Joe',
  age: 18,
  isAdult: true,
};
```

The question is, how would we create a type that describes the person object? The anwser to that relies on working with custom types.

To create a custom type for the person object referenced above, we should add the following type definition on our code and then use it when declaring variables that are of the type person:

```ts
type Person = {
  name: string;
  age: number;
  isAdult: boolean;
};

let person1: Person = {
  name: 'Joe',
  age: 18,
  isAdult: true,
};

let person2: Person = {
  name: 'Mary',
  age: 18,
  // the line below will trigger a potential error, because the type Person does not expect isadult as a property, but isAdult
  isadult: true,
};
```

<hr>

## Using custom types on the Pizza App

To talk briefely about this, let's moveback to our pizza application and "shape" the type declaration of your `menu` variable.

To proceed with this, let's understand how each pizza object is constructed:

- Is should  have two properties, **name** as a string and **price** as a number.

With this in mind, it's time then to create our Pizza type:

```ts
type Pizza = {
  name: string;
  price: number;
};
```

Also, after defining the types above, do not forget to add the appropriated type definitions on other parts of the code that may use them.

Just by doing this we are now capable of looking though the code and we notice that there were some other potential TypeScript warnings which are related to the use of `cost` property when trying to add new Pizzas to your menu.

Fixing this is easy: it's just a matter of replacing `cost` by `price`!
