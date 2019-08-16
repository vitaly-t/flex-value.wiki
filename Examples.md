We can provide a value in case of an error, simply by returning it from `onError`:

```ts
const val = await Flex.get(Promise.reject('ops'), {onError: ()=> 123});
// val = 123
```
