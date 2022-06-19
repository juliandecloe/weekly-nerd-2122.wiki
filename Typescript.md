# What is Typescript?
During the minor I've seen a lot of people/companies use typescript. I never really understood what it was and what it can do. Luckily a one of the companies I visited gave a small typescript workshop. This gave me a good opportunity to learn more about Typescript.

## What is it?
Typescript is a programming language that is an addition to javascript. Typescript is created by Microsoft and mostly used for its early on error detection. It gives you the opportunity to use a type system. This can give you great tooling without additional code. Javascript doesn't check if you use for example a string or a number. Typescript does. This can prevent errors later on.

## How does it work?
If you want to use Typescript you have to use Node.js to install it to your project:
```
npm i -g typescript
```
Now you can start defining types in your script file:
```
let object: { 
    id: number;
    name: string;
  };
```

### Types
There are a few different types that can be used:
| Type          | Explanation                                                             |
|---------------|-------------------------------------------------------------------------|
| String        | Represents string values like "Hello world"                             |
| Number        | Is for numbers like 42                                                  |
| Boolean       | Is for the two values true and false                                    |
| Any & Unknown | Is type can by anything                                                 |
| Void          | This returns nothing                                                    |
| Never         | This is something that should never occur                               |
| Intersection  | This has more types in one type -> both are correct                     |
| Union         | This can be different types but can not contain multiple types at once  |

### Arrays
There are multiple ways to define an array in Typescript:
- `type[]` is an array that can only exist out of specific type.
- `[type]` is an array that can only have one specific type.

### Functions
If you want to return a function in a specific type, you can use:
```
function plusSum():string {
    return "hello world";
}
```
If you want to return multiple different types you can use:
```
function plusSum(a: number, b: string) {
    return a + b;
}
```
And if you want to return nothing you can use:
```
function plusSum():void {
    return a + b;
}
```

## Sources
- https://www.typescriptlang.org/docs/handbook/2/everyday-types.html
- https://nodejs.dev/learn/nodejs-with-typescript
- Label A Typescript course during the Weekly Mingle