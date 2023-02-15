## Pretty straightforward

```ts
interface Person {
    firstName: string;
    lastName: string;
    address?: Address;
}

export interface Address {
    streetName: string;
    houseNumber: string;
}

export const me: Person = {
    firstName: 'Daniel',
    lastName: 'Persson',
    address: {
        streetName: 'Hemmavägen',
        houseNumber: '9'
    }
}
```