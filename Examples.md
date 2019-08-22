To provide a special value in case of an error, simply return it from `onError`:

```ts
const val = await Flex.get(Promise.reject('ops'), {onError: () => 123});
// val = 123
```

You can provide value context within `onError` via option `name`:

```ts
const onError = (err: any, name?: string) => {
    // err = 'ops'
    // name = 'value'
};

const value = await Flex.get(Promise.reject('ops'), {onError, name: 'value'});
```

When the value is presented by a function, we can specify its calling context via option `cc`:

```ts
const cc = {}; // calling context;

function getValue() {
    // this = cc
}

const value = await Flex.get(getValue, {cc});
// which is equivalent to direct function usage like this:
const value = await Flex.get(getValue.bind(cc));
// i.e. it is optional function type versus forced one
```

### complete example

A practical example of resolving values for an interface that's filled by the client, while strongly-typed, and in `strict` mode.

```ts
interface IDriver {
    config: FlexValue<IConfig>; // complex type
    user: FlexValue<string>; // simple type
    password?: FlexValue<string|void>; // simple optional type
}
```

And when you want to get all the latest values, from `driver: IDriver`:

```ts
const onError = (err: any, name?: string) => {
    console.log(`Failed to resolve "${name}":`, err);
};

const config = await Flex.get(driver.config, {onError, name: 'config'});
const user = await Flex.get(driver.user, {onError, name: 'user'});
const password = await Flex.get(driver.password, {onError, name: 'password'});
```

This approach saves on a lot of extra lines of code you would otherwise need, in order to handle all the value-type cases and the error-handling logic for each type. And we keeps all errors traceable, with the help of `name` property for each value resolution.
