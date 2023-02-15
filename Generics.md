## Singleton factory

```ts
interface Provider<T> {
    get: () => T;
}

class Singleton<T> implements Provider<T> {
    private instance?: T;
    private creator: () => T;

    constructor(creator: () => T) {
        this.creator = creator;
    }

    get() {
        if (!this.instance) {
            this.instance = this.creator();
        }
        return this.instance;
    }
}

// Usage
const aSingleTimestampFactory = new Singleton<string>(() => new Date().toISOString());
console.log(aSingleTimestampFactory.get());
```
