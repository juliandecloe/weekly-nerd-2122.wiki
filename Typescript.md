# What is Typescript?
During the minor I've seen a lot of people/companies use typescript. I never really understood what it was and what it can do. Luckily a one of the companies I visited gave a small typescript workshop. This gave me a good opportunity to learn more about Typescript.

## What is it?
Typescript is a programming language that is an addition to javascript. Typescript is created by Microsoft and mostly used for its type system. This can give you great tooling without additional code. Also it detects errors early on. This can be helpful when coding a lot without testing.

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

There are a few different types that can be used:
| Type     | Explanation                                               |
|----------|-----------------------------------------------------------|
| String   | Represents string values like "Hello world"               |
| Number   | Is for numbers like 42                                    |
| Boolean  | Is for the two values true and false                      |
| _type_[] | This is an array that can only exist out of specific type |
| [_type_] | This is an array that can only have one specific type     |
