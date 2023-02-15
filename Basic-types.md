Welcome to the gotta-love-typescript wiki!

* Basic types
```ts
// Let's declare a byte variable
let aByte: number = 12;
// and an int
let anInt: number = 12;
// and an inferred long (with enhanced readability)
let aLong = 10_000_000_000;
// and a float
let aFloat: number = 12.5;

console.log(aLong - anInt)

// There are limits to the madness
aLong = '123';

let aStringNumber = "13";
let aString: string = "Hellooo!";
let anInferredString = "Also a string";

// Look out!
aNumber = aStringNumber;

let aBoolean: boolean = true;
let anInferredBoolean = false;
```