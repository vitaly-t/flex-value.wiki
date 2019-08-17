Let's say you have a simple interface:

```ts
interface IData {
   value: string;
}
```

And you want to allow setting `value` asynchronously, you change the declaration to this:

```ts
interface IData {
   value: string | Promise<string>;
}
```

So if you have a `data: IData` object, you can get the value like this:

```ts
const value: string = await data.value;
```

