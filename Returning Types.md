## What are returning types?

Even though TypeScript is able to ALSO infer the data type to be returned out of a function, and still considering the previous discussion about narrowing types AND being as explicity as we can, it's always a good practice to declare also the the data type expected to be returned out of a function.

Take for example the snippet of code below: type script will already infer that the `sum` function should be return a number

```ts
const sum = (a: number, b: number) => {
  return a + b;
};
```

but we can be more explicity if we add the type declaration for what we expect to be returned:

```ts
const sum = (a: number, b: number): number => {
  return a + b;
};
```

This is really handy (and more useful) when we are working with objects/nested object type declarations, because that can prevent hard code breaking changes, like the one displayed below:

```ts
type Person = {
  name: string;
  age: number;
};

const people = [
  {
    name: 'Person 1',
    age: 10,
  },
  {
    name: 'Person 2',
    age: 20,
  },
];

// this will triger a typecheking error, becase we are expeting to return the whole Person object and not just a single property of it
const getPerson = (name: string): Person => {
  const person = persons.find((person) => person.name === name);
  if (!person) throw new Error(`There is no person with such name here`);
  return person.name;
};
```
