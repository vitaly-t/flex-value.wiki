Let's say you have a simple interface:

```ts
interface IData {
   value: string;
}
```

And you want to allow setting `value` asynchronously, you change its declaration to `value: string | Promise<string>`.
