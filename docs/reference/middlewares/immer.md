---
title: immer
description: How to perform immutable updates in a store without boilerplate code
nav: 31
---

# immer

`immer` middleware lets you perform immutable updates.

> [!IMPORTANT]
> In order to use `immer` from `zustand/middleware/immer` you need to install
> `immer` library.

```js
const nextStateCreatorFn = immer(stateCreatorFn)
```

- [Types](#types)
  - [Signature](#signature)
  - [Mutator](#mutator)
- [Reference](#reference)
- [Usage](#usage)
- [Troubleshooting](#troubleshooting)

## Types

### Signature

```ts
immer<T>(stateCreatorFn: StateCreator<T, [], []>): StateCreator<T, [['zustand/immer', never]], []>
```

### Mutator

```ts
;['zustand/immer', never]
```

## Reference

### `immer(stateCreatorFn)`

#### Parameters

- `stateCreatorFn`: A function that takes `set` function, `get` function and `store` as arguments.
  Usually, you will return an object with the methods you want to expose.

#### Returns

`immer` returns a state creator function.

## Usage

### Updating state without boilerplate code

In the next example, we're going to update the `person` object. Since it's a nested object, we need
to create a copy of the entire object before making the update.

```ts
import { createStore } from 'zustand/vanilla'

type PersonStoreState = {
  person: { firstName: string; lastName: string; email: string }
}

type PersonStoreActions = {
  setPerson: (
    nextPerson:
      | PersonStoreState['person']
      | ((person: PersonStoreState['person']) => PersonStoreState['person']),
  ) => void
}

type PersonStore = PersonStoreState & PersonStoreActions

const personStore = createStore<PersonStore>()((set) => ({
  person: {
    firstName: 'Barbara',
    lastName: 'Hepworth',
    email: 'bhepworth@sculpture.com',
  },
  setPerson: (nextPerson) =>
    set((state) => ({
      person:
        typeof nextPerson === 'function'
          ? nextPerson(state.person)
          : nextPerson,
    })),
}))

const $firstNameInput = document.getElementById(
  'first-name',
) as HTMLInputElement
const $lastNameInput = document.getElementById('last-name') as HTMLInputElement
const $emailInput = document.getElementById('email') as HTMLInputElement
const $result = document.getElementById('result') as HTMLDivElement

function handleFirstNameChange(event: Event) {
  personStore.getState().setPerson((person) => ({
    ...person,
    firstName: (event.target as any).value,
  }))
}

function handleLastNameChange(event: Event) {
  personStore.getState().setPerson((person) => ({
    ...person,
    lastName: (event.target as any).value,
  }))
}

function handleEmailChange(event: Event) {
  personStore.getState().setPerson((person) => ({
    ...person,
    email: (event.target as any).value,
  }))
}

$firstNameInput.addEventListener('input', handleFirstNameChange)
$lastNameInput.addEventListener('input', handleLastNameChange)
$emailInput.addEventListener('input', handleEmailChange)

const render: Parameters<typeof personStore.subscribe>[0] = (state) => {
  $firstNameInput.value = state.person.firstName
  $lastNameInput.value = state.person.lastName
  $emailInput.value = state.person.email

  $result.innerHTML = `${state.person.firstName} ${state.person.lastName} (${state.person.email})`
}

render(personStore.getInitialState(), personStore.getInitialState())

personStore.subscribe(render)
```

Here's the `html` code

```html
<label style="display: block">
  First name:
  <input id="first-name" />
</label>
<label style="display: block">
  Last name:
  <input id="last-name" />
</label>
<label style="display: block">
  Email:
  <input id="email" />
</label>
<p id="result"></p>
```

To avoid manually copying the entire object before making updates, we'll use the `immer`
middleware.

```ts
import { createStore } from 'zustand/vanilla'
import { immer } from 'zustand/middleware/immer'

type PersonStoreState = {
  person: { firstName: string; lastName: string; email: string }
}

type PersonStoreActions = {
  setPerson: (
    nextPerson:
      | PersonStoreState['person']
      | ((person: PersonStoreState['person']) => void),
  ) => void
}

type PersonStore = PersonStoreState & PersonStoreActions

const personStore = createStore<PersonStore>()(
  immer((set) => ({
    person: {
      firstName: 'Barbara',
      lastName: 'Hepworth',
      email: 'bhepworth@sculpture.com',
    },
    setPerson: (nextPerson) =>
      set((state) => {
        if (typeof nextPerson === 'function') {
          nextPerson(state.person)
        } else {
          state.person = nextPerson
        }
      }),
  })),
)

const $firstNameInput = document.getElementById(
  'first-name',
) as HTMLInputElement
const $lastNameInput = document.getElementById('last-name') as HTMLInputElement
const $emailInput = document.getElementById('email') as HTMLInputElement
const $result = document.getElementById('result') as HTMLDivElement

function handleFirstNameChange(event: Event) {
  personStore.getState().setPerson((person) => {
    person.firstName = (event.target as any).value
  })
}

function handleLastNameChange(event: Event) {
  personStore.getState().setPerson((person) => {
    person.lastName = (event.target as any).value
  })
}

function handleEmailChange(event: Event) {
  personStore.getState().setPerson((person) => {
    person.email = (event.target as any).value
  })
}

$firstNameInput.addEventListener('input', handleFirstNameChange)
$lastNameInput.addEventListener('input', handleLastNameChange)
$emailInput.addEventListener('input', handleEmailChange)

const render: Parameters<typeof personStore.subscribe>[0] = (state) => {
  $firstNameInput.value = state.person.firstName
  $lastNameInput.value = state.person.lastName
  $emailInput.value = state.person.email

  $result.innerHTML = `${state.person.firstName} ${state.person.lastName} (${state.person.email})`
}

render(personStore.getInitialState(), personStore.getInitialState())

personStore.subscribe(render)
```

## Troubleshooting

### Exporting a store fails with `TS2742`, `TS4023`, or `TS7056`

When `declaration` is enabled in your `tsconfig.json`, TypeScript has to write the inferred type of every exported value into a `.d.ts` file. For a store created with `immer`, that type includes `WritableDraft` and the types of your state. TypeScript may fail if it cannot name one of those types from the exporting file (common with pnpm's non-hoisted `node_modules`) or if the type is too large to serialize:

```plaintext
TS2742: The inferred type of 'useStore' cannot be named without a reference to '.pnpm/...'. This is likely not portable. A type annotation is necessary.
TS4023: Exported variable 'useStore' has or is using name 'WritableDraft' from external module "..." but cannot be named.
TS7056: The inferred type of this node exceeds the maximum length the compiler will serialize. An explicit type annotation is needed.
```

#### Fix

Give the exported store an explicit type, so TypeScript does not have to infer and serialize it. Also add a side-effect import of `zustand/middleware/immer` in the file that exports the store:

```ts
import 'zustand/middleware/immer'
import { create, type StoreApi, type UseBoundStore } from 'zustand'
import { immer } from 'zustand/middleware/immer'
import type { Mutate } from 'zustand/vanilla'

type State = {
  count: number
  increment: () => void
}

export const useStore: UseBoundStore<
  Mutate<StoreApi<State>, [['zustand/immer', never]]>
> = create<State>()(
  immer((set) => ({
    count: 0,
    increment: () =>
      set((state) => {
        state.count += 1
      }),
  })),
)
```

Without the side-effect import, TypeScript drops the `immer` import from the emitted `.d.ts` (it is only used as a value), so code that imports `useStore` from your package sees its type as `never`. The bare import is kept in the declaration file and brings the `zustand/immer` mutator into scope for consumers.

The `[['zustand/immer', never]]` tuple is the [mutator](#mutator) listed above. If you combine `immer` with other middlewares, see the [mutators reference](../../learn/guides/advanced-typescript.md#middlewares-and-their-mutators-reference).
