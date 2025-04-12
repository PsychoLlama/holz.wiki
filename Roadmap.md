## Better filter patterns in `@holz/pattern-filter`

The initial implementation was based on `debug` filters. The debug package doesn't support log levels. Ideally a pattern could set a default level and set overrides per-namespace.

- Move the existing debug-style filter to another plugin.
- Repurpose this plugin to support [tracing-subscriber](https://docs.rs/tracing-subscriber/latest/tracing_subscriber/filter/struct.EnvFilter.html#example-syntax) style filters, or something near to it.

## Remove default `logger` export from `@holz/logger`

In all projects, this is the first thing I've had to change: create a `logging.ts` entrypoint that sets the default namespace for the library or app.

Exposing a pre-constructed logger encourages logging without a namespace and confuses TypeScript's auto-import even if you have a logging entrypoint.

If this exposed two functions:

- `createLogger`: Create an opinionated logger
- `createBackend`: Return the default plugin set

I think that would solve most of the issues.

## Examples folder supporting faster testing

Currently I'm testing changes with RC releases and temporary files. A better approach would be an `examples/` directory. Bonus points if I can use this for smoke tests in an automated fashion.