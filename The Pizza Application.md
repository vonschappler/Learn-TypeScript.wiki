## Creating the application

For this course, the main goal is to show the benefits of using TypeScript in development by creating a simple restaurant application.

This application will have a basic strucure formed by the following variables:

- **menu** - an array with pizzas with their names and prices;
- **cashInRegister**, which will keep track for money movementation - declared as a **constant** variable
- **ordersQueue** - an array to store the order in which cusotmer orders were taken
- **orderId** - a number variable that will store the ID in which an order was created - declared as a const

The application will also hold a few helper functions:

- **addNewPizza** - a function that takes a pizza object and adds it to the menu
- **placeOrder** - a function that takes a pizza name and after finding the pizza from the menu, adds the pizza prize to the cash register and adds the new order to the orderQueue as an object with the format `{pizza: foundPizza, status: 'ordered'}`, while returning the newly created order
- **completeOrder** - a function that will take the id of an ordered pizza (as a string) and change the status of the order selected order as completed

The starting code provided would introduce some bugs, but that were placed there in purpose so we would be able to start working with TypeScript and understand how TypeScript would help us into avoiding these bugs while writing it.
