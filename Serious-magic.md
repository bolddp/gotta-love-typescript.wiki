## Mapped types
```ts
interface AppConfiguration {
    dbUrl: string;
    poolSize: number;
}

type ConfigurationValueProvider<T> = () => T;

type ConfigurationProvider<TConfiguration> = {
  [TKey in keyof TConfiguration]: ConfigurationValueProvider<TConfiguration[TKey]>
}

export const config: ConfigurationProvider<AppConfiguration> = {
    dbUrl: () => 'this is the url',
    poolSize: () => 12 + 12
}

// Nested variant!
type NestedConfigurationProvider<TConfiguration> = {
  [TKey in keyof TConfiguration]: TConfiguration[TKey] extends string | number | boolean
    ? ConfigurationValueProvider<TConfiguration[TKey]>
    : NestedConfigurationProvider<TConfiguration[TKey]>;
};

interface NestedConfiguration {
    db: {
        url: string;
        username: string;
        password: string;
    };
    apiKey : string;
}

export const nestedConfig: NestedConfigurationProvider<NestedConfiguration> = {
    db: {
        url: () => 'theUrl',
        username: () => 'username',
        password: () => 'password'
    },
    apiKey: () => 'we get the API key'
}
```