What `onError` returns, `Flex.get` resolves with:

```ts
const val = await Flex.get(Promise.reject('ops'), {onError: ()=> 123});
// val = 123
```
