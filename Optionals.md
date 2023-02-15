## Properties and functions
```ts
// Properties

interface Person {
    firstName: string;
    lastName: string;
    address?: {
        street?: string;
        nr: string;
    }
}

const printStreetOfPerson = (person: Person) => {
    console.log(person.address?.street ?? 'no street');
}

// Functions as well!
interface ServiceConfig {
    log?: (msg: string) => void;
}

class Service {
    private config?: ServiceConfig;

    constructor(config?: ServiceConfig) {
        this.config = config;
    }

    doSomething() {
        this.config?.log?.('doing something!');
        console.log('hard at work');
    }
}
```