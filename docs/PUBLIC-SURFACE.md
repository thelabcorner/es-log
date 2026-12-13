# ESLOG

Bounded structured logging for Adobe ExtendScript. Load ESON first if you use JSONL or quoted field values. The library installs `$.global.ESLOG`.

## Do not

- Do not treat it as a filesystem library. Append sinks only call an `io.append(path, text)` you supply.
- Do not pass objects as field values. Fields are scalars.
- Do not assume disabled levels do work. A level below the threshold returns immediately.

## Create a logger

```jsx
var memory = ESLOG.createMemorySink(256);
var logger = ESLOG.createLogger({
  sinks: [memory, ESLOG.createExtendScriptConsoleSink()],
  threshold: "info",
  format: "jsonl"
});
logger.info("saved", [{ key: "count", value: 12 }]);
```

Levels are `trace`, `debug`, `info`, `warn`, `error`, `fatal`, and `off`.

## Sinks

- `createMemorySink(capacity)` keeps a ring buffer. Capacity is 1 to 4096. The default is 256.
- `createCustomSink(fn)`, `createTextSink(writeFn)`, and `createJsonlSink(writeFn)` call your writer.
- `createExtendScriptConsoleSink()` writes with `$.writeln`.
- `createAppendSink(io, path)`, `createTextAppendSink`, and `createJsonlAppendSink` need an `io` object with `append(path, text)`.

A logger accepts at most 16 sinks. The sink list is copied at creation.

## Bounds

From `src/normalize.ts` and `src/sinks.ts`:

- 16 sinks, 16 fields, 16 format arguments
- field keys at most 64 characters, no U+0000, no duplicates
- field strings truncated at 256 characters
- messages truncated at 8192 characters
- memory sink capacity 1 to 4096

## Formats

Text is `timestamp LEVEL "message" key=value` with a trailing newline. JSONL is one object per line with `timestamp`, `level`, `message`, and `fields`. JSONL needs ESON.

## Errors

Constructor and argument errors throw strings that start with `ESLOG:`. A sink that throws does not fail the log call. `getLastSinkErrors()` returns up to 16 of those failures.

## Commands

`npm run build`, `npm test`, `npm run typecheck`, `npm run fuzz`, `npm run benchmark`, `npm run live-verify`, `npm run composition-live`.
