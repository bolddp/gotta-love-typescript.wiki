```ts
// Simple Declaration
let numbers: number[] = [12, 13, 15];
let impliedNumbers = [13, 14, 16];
let confusionEnsues = [13, 15, 'Wut?'];

interface Person {
    firstName: string;
    lastName: string;
}

const me = {
    firstName: 'Daniel',
    lastName: 'Persson'
}
const stranger: Person = {
    firstName: 'Someone',
    lastName: 'Else'
}

// Declaration with existing objects
let people: Person[] = [me, stranger, { firstName: 'you', lastName: 'ko ono'}];

// Powerful streaming API
const peopleWithEInTheirFirstNameSortedByLastNameWithFirstNameInUppercase = people
    .filter(p => p.lastName.includes('e'))
    .sort((a, b) => a.lastName.localeCompare(b.lastName))
    .map(p => ({
        ...p, // <-- Hey, preview of spreading!!
        firstName: p.firstName.toUpperCase()
    }));

console.log(peopleWithEInTheirFirstNameSortedByLastNameWithFirstNameInUppercase);
```