---
title: How to migrate to v6 from v5
description: How to migrate a Zustand app from v5 to v6, covering new requirements, packaging changes, and the removal of zustand/traditional
---

# How to migrate to v6 from v5

Zustand v6 modernizes the package and removes `zustand/traditional`. The other APIs are the same as in v5.

If you don't use `zustand/traditional`, you don't need to change how you create or use stores. Check the requirements and the packaging changes for your tools.

## Changes in v6

- Make TypeScript 5.5 the minimum required version (v5 supports 4.5 and newer)
- Make Node.js 22.12 the minimum required version (v5 supports 12.20 and newer)
- Drop CommonJS files
- Raise the build target from ES2018 to ES2020
- Use `process.env.NODE_ENV` in the `devtools` middleware
- Drop `zustand/traditional`, with `createWithEqualityFn` and `useStoreWithEqualityFn`
- Drop the optional peer dependency on `use-sync-external-store`

React 18 is still the minimum required version.

## Migration guide

### ES modules only

The package only has ES modules. Current bundlers need no change, and the supported Node.js versions can also load Zustand with `require()`. These tools may need a setting or a newer version:

- **Jest** doesn't transform packages in `node_modules` by default, so it fails on the ES modules. Let it transform Zustand with [`transformIgnorePatterns`](https://jestjs.io/docs/configuration#transformignorepatterns-arraystring), or use Jest's [ES modules support](https://jestjs.io/docs/ecmascript-modules).

  ```js title="jest.config.js"
  module.exports = {
    transformIgnorePatterns: ['/node_modules/(?!(.pnpm|zustand)/)'],
  }
  ```

  This setting needs a transformer that converts JavaScript files to CommonJS, such as `babel-jest` with [`@babel/preset-env`](https://jestjs.io/docs/getting-started#using-babel).

- **React Native** resolves the `exports` field of a package by default from version 0.79. On 0.72 to 0.78, turn it on. Older versions don't have this setting, so update React Native first. Without `exports` support, only `zustand` resolves, and other entry points such as `zustand/middleware` don't.

  ```js title="metro.config.js"
  config.resolver.unstable_enablePackageExports = true
  ```

- **TypeScript** reports error TS1479 in a file that compiles to CommonJS if `module` is `node16` or `node18`, or `nodenext` before TypeScript 5.8. Use `nodenext` from TypeScript 5.8, `node20` from TypeScript 5.9, or `commonjs`.

### ES2020 syntax

The published files use ES2020 syntax, such as `??` and `?.`. If you support older browsers, or your bundler can't parse this syntax, transpile Zustand in your build.

webpack 4 can't parse it, and doesn't support the `exports` field either. Use webpack 5 or newer.

### The default of `enabled` in the `devtools` middleware

`devtools` is still off by default in production, but it now reads `process.env.NODE_ENV` to detect it. The ES modules in v5 read `import.meta.env.MODE`. The default can change in these cases:

- **Vite with a custom mode**: `vite build --mode staging` still uses `production` as `NODE_ENV` by default, so `devtools` is now off. To keep the v5 behavior, set `enabled`:

  ```js
  devtools(stateCreatorFn, { enabled: import.meta.env.MODE !== 'production' })
  ```

- **Bundlers that don't define `import.meta.env`**, such as esbuild: `devtools` was on even in production builds in v5, and is now off there. To keep it on, set `enabled` to `true`.
- **No bundler**: `process` isn't defined in browsers, so `devtools` is now off. To use it in development, define `process` before you create the store. Leave this out in production, because it lets Redux DevTools read your state:

  ```js
  globalThis.process = { env: { NODE_ENV: 'development' } }
  ```

### `zustand/traditional` is removed

Replace `createWithEqualityFn` with `create`, and `useStoreWithEqualityFn` with `useStore`. What to do with the equality function depends on which one you use.

#### Using `shallow`

Wrap the selector in the [`useShallow`](https://zustand.docs.pmnd.rs/reference/hooks/use-shallow) hook:

```js
// v5
import { createWithEqualityFn } from 'zustand/traditional'
import { shallow } from 'zustand/shallow'

const useCountStore = createWithEqualityFn((set) => ({
  count: 0,
  text: 'hello',
  // ...
}))

const Component = () => {
  const { count, text } = useCountStore(
    (state) => ({
      count: state.count,
      text: state.text,
    }),
    shallow,
  )
  // ...
}
```

```js
// v6
import { create } from 'zustand'
import { useShallow } from 'zustand/react/shallow'

const useCountStore = create((set) => ({
  count: 0,
  text: 'hello',
  // ...
}))

const Component = () => {
  const { count, text } = useCountStore(
    useShallow((state) => ({
      count: state.count,
      text: state.text,
    })),
  )
  // ...
}
```

If you passed `shallow` to `createWithEqualityFn` as the default, wrap each selector that returns an object or an array.

#### Using another equality function

Define `useStoreWithEqualityFn` in your project, with the hook that Zustand used in v5:

```bash
npm install use-sync-external-store
npm install --save-dev @types/use-sync-external-store # TypeScript only
```

```ts title="src/use-store-with-equality-fn.ts"
import { useSyncExternalStoreWithSelector } from 'use-sync-external-store/with-selector'
import type { StoreApi } from 'zustand'

export function useStoreWithEqualityFn<T, U>(
  store: Pick<StoreApi<T>, 'subscribe' | 'getState' | 'getInitialState'>,
  selector: (state: T) => U,
  equalityFn?: (a: U, b: U) => boolean,
): U {
  return useSyncExternalStoreWithSelector(
    store.subscribe,
    store.getState,
    store.getInitialState,
    selector,
    equalityFn,
  )
}
```

It takes a store from `createStore`, or a hook from `create`:

```js
// v5
const treats = useBearStore((state) => state.treats, compare)

// v6
const treats = useStoreWithEqualityFn(
  useBearStore,
  (state) => state.treats,
  compare,
)
```

If you passed the function to `createWithEqualityFn` as the default, pass it in each call instead.

#### Using no equality function

With `create` and `useStore`, a selector that returns a new reference each time may cause infinite loops. See [Requiring stable selector outputs](https://zustand.docs.pmnd.rs/reference/migrations/migrating-to-v5#requiring-stable-selector-outputs) in the v5 migration guide.

## Links

- https://github.com/pmndrs/zustand/pull/3624
