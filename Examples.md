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
// which is equivalent to this:
const value = await Flex.get(getValue.bind(cc));
// except via option we allow optional function type, while direct bind means forced type
```
