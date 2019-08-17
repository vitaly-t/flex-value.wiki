When the value type must be either direct or a function to return value, you can declare it like this:

```ts
import {Flex, FlexValueSync} from 'flex-value';

interface IData {
    value: FlexValueSync<string>;
}
```

And then for a `data: IData` object, you can get the value like this:

```ts
const value = Flex.getSync(data.value);
```

The difference from `FlexValue` and `Flex.get` is that first, you do not use `await`, and when `Flex.getSync` detects a promise or function that returns one, it throws an error (on calls `onError` when specified).
