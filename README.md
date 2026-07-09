# Nuxt ViewTransition.ready rejection reproduction

Minimal reproduction for an unhandled `ViewTransition.ready` rejection in Nuxt 4.

## Steps to reproduce

1. Install dependencies with `pnpm install`.
2. Start the application with `pnpm dev`.
3. Open the browser console.
4. Navigate between **Home** and **Target**.

The client plugin calls the public `transition.skipTransition()` method from
Nuxt's `page:view-transition:start` hook. The route changes successfully, but
the browser reports an unhandled `AbortError` from `ViewTransition.ready`.

## Expected behavior

Nuxt should treat a skipped visual transition as progressive enhancement. The
route should change without an unhandled promise rejection.

## Actual behavior

The route changes, but the console reports an error similar to:

```text
Uncaught (in promise) AbortError: Transition was skipped
```

Nuxt handles `transition.finished`, but does not mark `transition.ready` as
handled. The View Transitions specification notes that `ready` rejections cause
`unhandledrejection` events unless a handler is attached.

## Environment

- Nuxt 4.4.8
- Vue 3.5.39
- Vue Router 5.1.0
