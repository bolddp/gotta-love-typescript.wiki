Carry on from optionals...
```ts

class Service {
    private config?: ServiceConfig;

    constructor(config?: ServiceConfig) {
        this.config = config;
    }

    doSomething() {
        if (!this.config) {
            console.log(`Cannot do important work!`);
            return; // <-- Error goes away!
        }
        // Logging an important value!
        console.log(this.config.importantValue);
    }
}
```
