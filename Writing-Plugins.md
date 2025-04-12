## The Basics

A Holz plugin is a function that takes a log and does something with it:

```ts
const myPlugin = (log) => {
  // ...
}
```

```ts
const logger = createLogger(myPlugin)
```

There's no magic. That's all there is.

## Guidelines

- Avoid mutation. If you must change a log, clone it first ([structuredClone](https://developer.mozilla.org/en-US/docs/Web/API/Window/structuredClone)).

## Accepting Configuration

If it takes configuration or needs to pass the log to the next in a pipeline, it's conventional to wrap it in another function:

```ts
const createMyPlugin = (config) => {
  return (log) => {
    // ...
  }
}
```
```ts
const logger = createLogger(
  createMyPlugin({
    // ... config ...
  })
)
```

By convention, if your config takes a log processor (the next plugin in the flow), name it `processor`.

## Advanced: Custom Log Attributes

By default, the logger requires attributes to be JSON serializable with one exception, `error`, which it expects to be an `Error` instance. This is encoded in the types.

```ts
logger.warn('Request failed. Retrying...', {
  requestId: request.id, // Must be a primitive
  error: errorResponse, // Must be `Error`
})
```

You can augment the context to support other special fields:

```ts
declare module '@holz/core' {
  export interface CustomContext {
    foo: URL;
  }
}
```

Now any attribute with the name `foo` is enforced to be type `URL`. Note that this applies **globally**.

```ts
logger.info('event', {
  foo: 'not a url', // Type 'string' is not assignable to type 'URL'.
})
```

But please, don't do this. Custom types may interact poorly with other plugins which expect a specific kind of context and the more you add, the more likely it is to cause errors and conflicts.

Instead, consider using a `Symbol()`.

```ts
export const FOO = Symbol('my-plugin')

declare module '@holz/core' {
  export interface CustomContext {
    [FOO]: URL;
  }
}
```

Symbols are preferred for a number of reasons:

- They are not enumerable by default, meaning other plugins won't break unless they explicitly support your extension.
- It's immediately clear that `FOO` is associated with your plugin making debugging significantly easier.
- There's no risk conflicting with existing log conventions.

Bringing it all together, here's an example of a plugin that adds the current page URL to log context and supports an override:

```ts
import type { Log, LogProcessor } from '@holz/core'

export const PAGE_URL = Symbol('holz-url-context')

declare module '@holz/core' {
  export interface CustomContext {
    [PAGE_URL]: URL;
  }
}

export const createUrlContextPlugin = (config: { processor: LogProcessor }) => (log: Log) => {
  const { [PAGE_URL]: url = new URL(location) } = log.context
  const logWithPageUrl = structuredClone(log)

  logWithPageUrl.context.url = {
    origin: url.origin,
    pathname: url.pathname,
    hash: url.hash,
  }

  config.processor(logWithPageUrl)
}
```