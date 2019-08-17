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

Now what if the value also needs to support a callback function to return the value? Or even more interesting, let it support a function that returns a promise. Then your declaration becomes:

```ts
interface IData {
   value: string | Promise<string> | (() => string | Promise<string>);
}
```

Handling such flexible type becomes quite complex. Not only you need to verify the type and execute the correct action, but for each case you need to handle errors differently. This will result in a fairly large block of code, to handle all situations, and can be quite error prone.

This is what this library solves. It lets you declare and use flexible, fully dynamic types, while handling them along with errors in a very simple, generic way.
