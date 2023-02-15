Turns into 0 (zero) lines of code, they're only contracts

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

// Inline is fine if it suits the situation
interface PersonWithInlineAddress {
    firstName: string;
    lastName: string;
    address: {
        streetName: string;
        houseNumber: string;
    }
}
```