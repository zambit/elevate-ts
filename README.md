# elevate-ts

[![Coverage](https://img.shields.io/badge/coverage-96.27%25-brightgreen)](./coverage/index.html)
[![npm](https://img.shields.io/badge/npm-0.9.1-lightgrey)](https://npmjs.com/package/@zambit/elevate-ts)
[![License: AGPL%20v3%2B](https://img.shields.io/badge/license-AGPL%20v3%2B-green.svg)](https://github.com/zambit/elevate-ts/blob/main/LICENSE)

Point-free, data-last functional programming for TypeScript. Fantasy Land 5 compliant. Zero dependencies. Cloudflare Workers ready.

## Install

```bash
pnpm add @zambit/elevate-ts
```

## Philosophy

- **Point-free**: Functions are composed by shape, not by naming intermediate values
- **Data-last**: Configuration arguments precede the data being transformed
- **Pure**: No classes, no mutations, ≤15 lines per function
- **Cloudflare Workers**: No Node.js built-ins, no DOM APIs
- **Fantasy Land 5**: All applicable types implement the spec
- **Zero runtime dependencies**: Ship only pure TypeScript

See [docs/CURRYING_AND_POINT_FREE.md](./docs/CURRYING_AND_POINT_FREE.md) for how the curried, data-last, point-free style works and how to read it.

## Quick Start

```typescript
import { pipe } from '@zambit/elevate-ts/Function';
import { Just, Nothing, map, chain } from '@zambit/elevate-ts/Maybe';

// When condition is met
const result1 = pipe(
  Just(5),
  map((a) => a * 2), // Just(10)
  chain((b) => (b > 5 ? Just(b) : Nothing)) // Just(10)
);

// When condition fails
const result2 = pipe(
  Just(2),
  map((a) => a * 2), // Just(4)
  chain((b) => (b > 5 ? Just(b) : Nothing)) // Nothing
);
```

## Modules

| Module                 | Description                                                                          |
| ---------------------- | ------------------------------------------------------------------------------------ |
| Maybe                  | Optional values; Functor, Applicative, Monad, Alt, Filter                            |
| Either                 | Values with a Left error branch; Bifunctor, Monad, Alt                               |
| Validation             | Functor for collecting all errors during applicative (not short-circuit)             |
| Reader                 | Dependency injection / environment access; Functor, Applicative, Monad               |
| State                  | Pure stateful computation; Functor, Applicative, Monad                               |
| Tuple                  | Immutable 2-tuple; Functor, Bifunctor                                                |
| NonEmptyList           | Guaranteed-nonempty array; Functor, Applicative, Monad, Monoid                       |
| List                   | Utilities over plain readonly arrays; map, filter, partition, zip, etc.              |
| Function               | Function composition and utilities; pipe, flow, curry, memoize, once, tap            |
| MaybeAsync             | Lazy async Maybe; rejects or throws become Nothing; never rejects                    |
| EitherAsync            | Lazy async Either; rejects become Left; never throws                                 |
| ReaderEitherAsync      | Lazy async Either with dependency injection; `(env: R) => Promise<Either<L, A>>`     |
| CancellableEitherAsync | Lazy async Either with `AbortSignal` cancellation; `withTimeout`, `race`, `onCancel` |
| Audit                  | Operation tracking with time-travel replay; configurable ID generation               |
| HTTP                   | CloudFlare Workers & Web Fetch API helpers; safe JSON, env, error mapping            |
| Schema                 | Declarative parsers over Validation; tree-shakable; accumulated errors with paths    |

## Quick API Reference

Browse the [complete API reference →](./docs/API.md) for all functions and types.

### Maybe

```typescript
Just(value) | Nothing
map(f) | chain(f) | getOrElse(default)
fromNullable(a) | filter(predicate) | fold(onNothing, onJust)
```

### Either

```typescript
Left(error) | Right(value)
map(f) | mapLeft(f) | bimap(f, g) | chain(f)
getOrElse(default) | fold(onLeft, onRight)
fromPredicate(p, onFalse) | tryCatch(f, onError)
```

### Validation

```typescript
Failure(errors) | Success(value);
ap(vf) | chain(f) | fold(onFailure, onSuccess);
fromEither(ea) | sequence(validations);
```

`ap` is function-first (`ap(vf)(va)`). See [docs/STATE_AND_VALIDATION.md](./docs/STATE_AND_VALIDATION.md) for when to use the `ap` chain vs. `sequence` / `traverse` and why there is no value-first
`ap`.

### Reader

```typescript
Reader(run) | ask() | asks(f) | local(f);
map(f) | chain(f) | runReader(env);
```

### State

```typescript
State(run) | get() | put(s) | modify(f) | gets(f);
map(f) | chain(f);
runState(s) | evalState(s) | execState(s);
```

`runState` returns `[value, state]`, `evalState` the value, `execState` the state. See [docs/STATE_AND_VALIDATION.md](./docs/STATE_AND_VALIDATION.md) for which to reach for.

### Tuple

```typescript
Tuple(fst, snd);
fst | snd | mapFst(f) | mapSnd(f) | bimap(f, g) | swap();
fanout(f, g);
```

### NonEmptyList

```typescript
fromArray(arr) | fromArrayUnsafe(arr);
head(nel) | tail(nel) | last(nel) | init(nel);
map(f) | chain(f) | concat(nel2);
```

### List

```typescript
head(arr) | tail(arr) | take(n) | drop(n);
partition(p) | groupBy(eq) | sortBy(ord);
zip(arr2) | zipWith(f) | flatten();
```

### Function

```typescript
identity | constant(a) | flip(f)
pipe(a, f1, f2, ...) | flow(f1, f2, ...)
curry2(f) | curry3(f) | curry4(f)
memoize(f) | once(f) | tap(f)
```

### MaybeAsync

```typescript
MaybeAsync(run) | liftMaybe(ma)
of(value) | nothing()
map(f) | chain(f) | getOrElse(default)
fromPromise(p) | tryCatch(f)
fold(onNothing, onJust) | toEitherAsync(onNothing)
```

### EitherAsync

```typescript
EitherAsync(run) | liftEither(ea)
of(value) | right(value) | left(error)
map(f) | mapLeft(f) | chain(f)
getOrElse(default) | fold(onLeft, onRight)
fromPromise(p, onError) | tryCatch(f, onError)
toMaybeAsync(ea)
```

### ReaderEitherAsync

```typescript
ReaderEitherAsync(run) | of(value) | right(value) | left(error)
liftEither(ea) | liftEitherAsync(ea) | liftReader(r)
ask() | asks(f) | asksEither(f) | asksEitherAsync(f) | local(f) | provide(env)
map(f) | mapLeft(f) | bimap(f, g) | chain(f) | chainLeft(f) | ap(rf)
fromPromise(p, onError) | tryCatch(f, onError)
runReaderEitherAsync(env) | getOrElse(default) | fold(onLeft, onRight)
all(reas)
```

### CancellableEitherAsync

```typescript
CancellableEitherAsync(run) | of(value) | right(value) | left(error) | cancelled(reason);
liftEither(ea) | fromEitherAsync(ea) | toEitherAsync(cea, onCancel);
fromPromise(p, onError) | fromAbortable(f, onError) | tryCatch(f, onError);
map(f) | mapLeft(f) | bimap(f, g) | chain(f) | chainLeft(f) | chainCancelled(f) | ap(cf);
withTimeout(ms) | race(ceas) | onCancel(handler);
fold(onLeft, onRight, onCancelled) | all(ceas);
```

`chainLeft` does **not** recover from `Cancelled` — use `chainCancelled` for that. See [docs/CANCELLABLE_DESIGN.md](./docs/CANCELLABLE_DESIGN.md) for the design rationale and v2 follow-ups.

### Audit

```typescript
createSession(opts) | withEnabled(bool) | withCaptureInputs(bool);
track(op, fn) | record(op, result) | getLog() | replay(index);
filterByOperation(op) | filterByMonadType(monad) | entryAt(index);
```

See [docs/AUDIT.md](./docs/AUDIT.md) for comprehensive guide with worked examples (simple, medium, complex scenarios).

### HTTP

```typescript
jsonResponse(status) | parseJSON(raw) | askEnv(key) | requireEnv(key);
withStatusCode(codes) | handleEither(onL, onR) | handleEitherAsync(onL, onR);
```

See [docs/HTTP.md](./docs/HTTP.md) for comprehensive guide with CloudFlare Workers examples (simple, medium, complex scenarios).

### Schema

```typescript
string() | number() | boolean() | literal(v) | null_() | undefined_() | unknown_();
object(shape) | array(item) | union(...ss) | discriminatedUnion(key, branches) | optional(s) | nullable(s);
refine(pred, msg) | minLength(n) | maxLength(n) | regex(pattern, msg?);
transform(decodeFn, encodeFn?) | serialize(s, v) | deserialize(s, raw);
type InferOutput<S> = S extends Schema<infer T> ? T : never;
```

Inspired by valibot — function-based, data-last, tree-shakable. Schemas return `Validation<Issue, T>` so errors accumulate across object keys and array indices, each tagged with a `path` like
`['users', 3, 'email']`. See [docs/Schema.md](./docs/Schema.md) for the full guide and design rationale (including why v1 is decode-only with an opt-in encode half on `transform`).

## Learning & Examples

- **[elevate-ts-learning](https://github.com/zambit/elevate-ts-learning)** - Comprehensive tutorial with interactive todo app and 4 learning guides
- **[elevate-ts-samples](https://github.com/zambit/elevate-ts-samples)** - Production-ready examples (form validation, state management, list operations, workers)

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md) for details on how to contribute. Non-trivial contributions must be covered by the applicable contributor license agreement:
[CLA-INDIVIDUAL.md](./CLA-INDIVIDUAL.md) or [CLA-CORPORATE.md](./CLA-CORPORATE.md).

## License

Dual-licensed:

- Public license: GNU Affero General Public License v3.0 or later (`AGPL-3.0-or-later`). See [LICENSE](./LICENSE).
- Commercial license: available from Zambit for customers who want to use `elevate-ts` in closed-source products or services. See [COMMERCIAL-LICENSE.md](./COMMERCIAL-LICENSE.md).
