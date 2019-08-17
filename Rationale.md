Let's say you have a simple interface:

```ts
interface IData {
   value: string;
}
```

And you want to extend it, and make `value` asynchronous, so you change the declaration to this:

```ts
interface IData {
   value: string | Promise<string>;
}
```

So if you have a `data: IData` object, you can get the value like this:

```ts
let value: string;
try {
    value = await data.value;
} catch(e) {
    // - handle the error;
    // - maybe set value to something else.
}

// use the value here
```

However, this is simplified, because you also need to handle
