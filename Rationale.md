Suppose your module exposes a simple interface:

```ts
export interface IData {
   value: string;
}
```

And you want to add asynchronous support for some clients, so you extend the type to this:

```ts
export interface IData {
   value: string | Promise<string>;
}
```

So when the client provides a `data: IData` object, you can retrieve the actual value like this:

```ts
let value: string;
try {
    value = await data.value;
} catch(e) {
    // - handle the error;
    // - maybe even set value to something else.
}
```

Now what if the value also needs to support a callback function to return the value? Or even more interesting, let it support a function that returns a promise. Then your declaration becomes:

```ts
interface IData {
   value: string | Promise<string> | (() => string | Promise<string>);
}
```

Handling such flexible type becomes quite complex: not only you need to verify the type and execute the correct action, but for each case you need to handle errors differently. This will result in a fairly large block of code, to handle all situations, and can be quite error-prone.

And this is what this library solves. It lets you declare and use flexible, fully dynamic values, as shown above, while handling them as well as any errors in a very simple, generic way.

Using this library, we change the last declaration to the following:

```ts
interface IData {
  value: FlexValue<string>; // string | Promise<string> | (() => string | Promise<string>)
}
```

And then the actual value can be resolved like this:

```ts
const value = await Flex.get(data.value);
```

And you can use a unified error handler, to handle errors of all types:

```ts
const onError = e => {
    // any error thrown or promise reject ends up here
};

const value = await Flex.get(data.value, {onError});
```

You can even provide a same-type value from `onError`, to be used when in error:

```ts
const value = await Flex.get(data.value, {onError: () => 'err-value'});
```

See also [Sync Values] - for handling strictly synchronous values.

[Sync Values]:https://github.com/vitaly-t/flex-value/wiki/Sync-Values
