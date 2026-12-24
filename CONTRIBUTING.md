# Contributing

## General Guideline

### Reporting Issues

If you have found what you think is a bug, please [start a discussion](https://github.com/pmndrs/zustand/discussions/new?category=bug-report).

For any usage questions, please [start a discussion](https://github.com/pmndrs/zustand/discussions/new?category=q-a).

### Suggesting New Features

If you are here to suggest a feature, first [start a discussion](https://github.com/pmndrs/zustand/discussions/new?category=ideas) if it does not already exist. From there, we will discuss use-cases for the feature and then finally discuss how it could be implemented.

### Committing

We are applying [conventional commit spec](https://www.conventionalcommits.org/en/v1.0.0/) here. In short, that means a commit has to be one of the following types:

Your commit type must be one of the following:

- **feat**: A new feature.
- **fix**: A bug fix.
- **refactor**: A code change that neither fixes a bug nor adds a feature.
- **chore**: Changes to the build process, configuration, dependencies, CI/CD pipelines, or other auxiliary tools and libraries.
- **docs**: Documentation-only changes.
- **test**: Adding missing or correcting existing tests.

If you are unfamiliar with the usage of conventional commits,
the short version is to simply specify the type as a first word,
and follow it with a colon and a space, then start your message
from a lowercase letter, like this:

```
feat: add a 'foo' type support
```

You can also specify the scope of the commit in the parentheses after a type:

```
fix(react): change the 'bar' parameter type
```

### Development

If you would like to contribute by fixing an open issue or developing a new feature you can use this suggested workflow:

#### General

1. Fork this repository.
2. Create a new feature branch based off the `main` branch.
3. Follow the [Core](#Core) and/or the [Documentation](#Documentation) guide below and come back to this once done.
4. Run `pnpm run fix:format` to format the code.
5. Git stage your required changes and commit (review the commit guidelines below).
6. Start or continue the relevant discussion, share your fork branch, and wait for maintainer guidance. We don't accept direct PRs, but a maintainer may open a PR from your fork branch for review.

##### Core

1. Run `pnpm install` to install dependencies.
2. Create failing tests for your fix or new feature in the [`tests`](./tests/) folder.
3. Implement your changes, following the [Coding Style](#coding-style).
4. Run `pnpm run build` to build the library. _(Pro-tip: `pnpm run build-watch` runs the build in watch mode)_
5. Run the tests by running `pnpm run test` and ensure that they pass.
6. You can use `pnpm link` to sym-link this package and test it locally on your own project. Alternatively, you may use CodeSandbox CI's canary releases to test the changes in your own project. (requires a PR to be created first)
7. Follow step 4 and onwards from the [General](#General) guide above to bring it to the finish line.

### Coding Style

These rules apply to the code you change. Please don't clean up existing code or comments only to match them.

#### Scope and Design

- Keep changes focused. Don't combine a bug fix with an unrelated refactor.
- Fix behavior in the layer that owns it: the vanilla store, the React bindings, or a middleware. The vanilla store and the middleware must not depend on React.
- Prefer fewer concepts. Every new name, type, or file should represent a distinction the code needs.
- Don't add a public option or an abstraction for one exceptional case. A little repetition is fine.
- Preserve observable behavior, such as the order of listener calls, unless changing it is the purpose of the change.
- Validate external input at its boundary. Don't add guards for states that internal types already rule out.

#### Implementation

- Prefer direct control flow, early returns, and native platform APIs.
- Prefer plain functions and objects to classes.
- Extract a helper when it owns a meaningful operation, not only to shorten the caller.
- Don't add a wrapper that only supplies fixed arguments to another function.

#### Naming

- Give one concept one name. Don't introduce a synonym for an existing term.
- Name operations and results, not steps in the control flow.
- Import a binding under its exported name, unless it collides with another one.
- Export a binding only when another module or the public API needs it.

#### TypeScript

- Write explicit types for public APIs, and rely on inference for local details.
- Prefer `unknown` to `any`, unless inference or a cast needs `any`.
- Keep casts narrow and close to the code that needs them.
- Use `import type` for type-only imports.

#### Comments

Before adding a comment, look for a better home, in this order:

1. A name: rename the variable or function, or split the function.
2. A test: an edge case that a test covers needs no comment.
3. The docs: usage and design belong there.
4. The commit message: anything about how the code changed belongs there.

If none of these works, add a comment that explains why the code is needed, such as an invariant or a workaround for external behavior.

- Keep a comment to one line.
- Describe the code as it stands, not what it replaced or what was removed.
- Don't restate a name or a type.
- `TODO`, `FIXME`, and `HACK` are fine for unresolved issues.
- Use JSDoc only for public APIs. It can take several lines. Cover what a caller must know, not how the implementation works.
- Tests can have more comments, for example to explain a scenario.

#### Tests

- Test observable behavior through the public API. For a change to public types, add a type test.
- Make sure that a regression test fails without the fix.
- Prefer a few cases at important boundaries to one case for every branch in the implementation.
- Don't change an existing assertion only to make a new case pass.

### Pull Requests

We don't accept direct pull requests from contributors. Please use a discussion to report bugs, ask questions, or propose features, and share a branch from your fork when a maintainer asks for code.

If a maintainer opens a pull request from your fork branch, please try to keep it focused in scope and avoid including unrelated commits.

When a pull request is opened from your fork branch, we'll try to get back to you as soon as possible. We may suggest some changes or request improvements, therefore, please check ✅ ["Allow edits from maintainers"](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork) on your PR.

## Zustand-specific Guideline

##### Documentation

Our [docs](https://zustand.docs.pmnd.rs) are based on [`pmndrs/docs`](https://github.com/pmndrs/docs).

1. Separately, clone the `pmndrs/docs`. (you don't need to fork it).
2. Inside the `pmndrs/docs` directory:
   1. Create a `.env` file in the root directory with the next environment variables: `MDX=docs/zustand/docs` and `HOME_REDIRECT=/getting-started/introduction`.
   2. Run `npm install` to install dependencies.
   3. Run `npm run dev` to start the dev server.
   4. Navigate to [`http://localhost:3000`](http://localhost:3000) to view the documents.
3. Go Back to the forked repository:
   1. Run `pnpm install` to install dependencies.
   2. Navigate to the [`docs`](./docs/) folder and make necessary changes to the documents.
   3. Add your changes to the documents and see them live reloaded in the browser. (if you don't see changes, try `control + c`, then run `npm run dev` in the cloned `pmndrs/docs` repository)
4. Follow step 4 and onwards from the [General](#General) guide above to bring it to the finish line.

Thank you for contributing! :heart:
