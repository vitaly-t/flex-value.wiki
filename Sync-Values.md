When the value type must be either direct or a function to return value, you can declare it like this:

```ts
import {Flex, FlexValueSync} from 'flex-value';

interface IData {
    value: FlexValueSync<string>; // string | () => string
}
```

And then for a `data: IData` object, you can get the value like this:

```ts
const value: string = Flex.getSync(data.value);
```

The difference from `FlexValue` is that you do not use `await`, and when `getSync` detects a promise or a function that returns one, it throws an error (or calls `onError` when specified):

```ts
const onError = e => {
    // e = Error('Value cannot be asynchronous.')
}

const value: string = Flex.getSync(Promise.resolve('test'), {onError});
```

The same, but with option `name`:

```ts
const onError = (e: any, name?: string) => {
    // e = Error('Value "myVal" cannot be asynchronous.')
    // name = 'myVal'
}

const myVal: string = Flex.getSync(Promise.resolve('test'), {onError, name: 'myVal'});
```

In all, method `Flex.getSync` is there to handle values that cannot be asynchronous, i.e. must be either a simple (non-promise) value, or a function that returns a simple (non-promise) value. And when encountering anything asynchronous, the method reports it as an error.

