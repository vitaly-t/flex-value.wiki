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
