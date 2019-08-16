We can provide a value in case of an error, simply by returning it from `onError`:

```ts
const val = await Flex.get(Promise.reject('ops'), {onError: () => 123});
// val = 123
```

We can receive more error detail inside `onError`, by providing a value name:

```ts
const onError = (err: any, name: string) => {
    // err = 'ops'
    // name = 'val'
};

const val = await Flex.get(Promise.reject('ops'), {onError, name: 'val'});
```
