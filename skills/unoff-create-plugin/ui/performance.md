---
name: performance
description: Performance patterns including PureComponent render optimization, Feature component DOM removal, service singleton pattern, constructor-time computations, and build optimizations (viteSingleFile, CSS stripping, IIFE). Use when optimizing render cycles, reducing bundle size, or improving startup time.
---

# Performance Optimization

## Overview

The plugin optimizes performance through several patterns: `PureComponent` for shallow-comparison render avoidance, conditional service initialization, the `Feature` component for DOM removal (not hiding), sequential async chains to avoid race conditions, Vite's single-file inlining for zero network requests at runtime, and platform-specific CSS stripping. This document catalogs all performance patterns present in the template.

## Render Optimization

### PureComponent

Nearly all components extend `PureComponent` instead of `Component`:

```typescript
export default class MySubcontextA extends PureComponent<
  MySubcontextAProps,
  MySubcontextAState
> { ... }
```

`PureComponent` implements `shouldComponentUpdate()` with a shallow comparison of props and state. This means:
- If props/state references haven't changed, the component skips rendering
- Particularly effective with the `BaseProps` spread pattern where unchanged state slices keep the same references

**One exception**: `App.tsx` extends `Component` (not `PureComponent`) because it's the root component that must re-render on all state changes.

### Feature Component — DOM Removal

The `Feature` component renders `null` when inactive, completely removing children from the DOM:

```tsx
<Feature isActive={condition}>
  <ExpensiveComponent {...this.props} />
</Feature>
```

This is cheaper than `display: none` because:
- No DOM nodes are created
- No event listeners are attached
- No child lifecycle methods run
- Child components don't exist in the component tree

### forceUpdate for Language Changes

When the translation function `t` changes (language switch), components must re-render their translated content. The codebase uses `forceUpdate()` selectively:

```typescript
// MyFirstContext.tsx
componentDidUpdate(previousProps: Readonly<MyFirstContextProps>): void {
  if (previousProps.t !== this.props.t) {
    this.contexts = setContexts(
      ['MY_FIRST_CONTEXT_SUBCONTEXT_A', ...],
      this.props.planStatus,
      this.props.config.features,
      this.props.editor,
      this.props.service,
      this.props.t
    )
    this.forceUpdate()
  }
}
```

This only fires when `t` reference changes (language switch), not on every render.

## State Management Performance

### Nanostores — Minimal Reactivity

Nanostores atoms are lightweight compared to full state management libraries:

```typescript
// 4 bytes of state
export const $creditsCount = atom<number>(0)
```

Subscription pattern with cleanup:

```typescript
componentDidMount = () => {
  this.subscribeCredits = $creditsCount.subscribe((value) => {
    this.setState({ creditsCount: adjustedValue })
  })
}

componentWillUnmount = () => {
  if (this.subscribeCredits) this.subscribeCredits()
}
```

### Dual Update Pattern

One subscription both updates the state and persists to Canvas storage, and skips
the first emission to avoid a redundant render on mount. See
[state-management.md](./state-management.md).

## Build-Time Optimization

Covered in [vite-build.md](../config/vite-build.md). In short:

- **Single-file UI** (`viteSingleFile`): JS and CSS are inlined in `index.html`, so the UI makes no asset request
- **IIFE Canvas bundle**: one self-executing `plugin.js`, no module system in the sandbox
- **Platform CSS stripping** (`excludeUnwantedCssPlugin`): the other platforms' styles are not shipped
- **Tree shaking**: only the `@unoff/ui` and `@unoff/utils` exports you import are bundled
- **Source maps** are generated, uploaded to Sentry, then deleted from the output

## Service Initialization Performance

Each service is initialized only when its config flag is on and its key exists,
and is kept as a module-level singleton. In development a console logger replaces
the Sentry SDK. Session replay records on error only. See
[external-services.md](./external-services.md) and
[app-bootstrap.md](./app-bootstrap.md).

## Canvas-Side Performance

### Sequential Checks with Chaining

The `LOAD_DATA` handler chains promise-based checks sequentially:

```typescript
checkUserConsent(path.data.userConsent)
  .then(() => checkEditor())
  .then(() => checkTrialStatus())
  .then(() => checkCredits())
  .then(() => checkUserLicense())
  .then(() => checkUserPreferences())
```

Each check reads from `figma.clientStorage` and posts a message. Sequential chaining:
- Avoids flooding the UI with simultaneous messages
- Each step can depend on prior state
- Predictable initialization order

### Client Storage Batch Writes

The `SET_ITEMS` handler processes multiple items in a loop:

```typescript
SET_ITEMS: () => {
  path.items.forEach(async (item: { key: string; value: unknown }) => {
    figma.clientStorage.setAsync(item.key, item.value)
  })
}
```

### documentAccess: "dynamic-page"

```json
// manifest.json
"documentAccess": "dynamic-page"
```

The plugin only accesses the current page, not the entire document. This prevents loading all pages' node data into memory.

## UI Rendering Performance

### Constructor-Time Computations

Expensive computations are done in the constructor, not in `render()`:

```typescript
constructor(props: MyFirstContextProps) {
  super(props)
  // Context list computed once in constructor
  this.contexts = setContexts(
    ['MY_FIRST_CONTEXT_SUBCONTEXT_A', ...],
    props.planStatus, props.config.features, props.editor, props.service, props.t
  )
  // Theme read once
  this.theme = document.documentElement.getAttribute('data-theme')
}
```

### Static Features Pattern

Feature checks are computed where they are read, through `this.features`, and are
never stored in state. See [feature-flags.md](../config/feature-flags.md).

### Loading State

The `App` component shows a spinner until `LOAD_DATA` completes:

```tsx
if (this.state.isLoaded)
  return <main className="ui">{ /* full UI */ }</main>
else
  return (
    <main className="ui">
      <div className={layouts.centered}>
        <Icon type="PICTO" iconName="spinner" />
      </div>
    </main>
  )
```

This prevents rendering the full component tree before data is available, avoiding flashes of incomplete content and wasted render cycles.

## Responsive Resize Performance

### Mouse Event Optimization

The resize grip uses direct `window.onmousemove` assignment instead of `addEventListener`:

```typescript
onHold = (e: MouseEvent) => {
  window.onmousemove = (e) => this.onResize(e, shiftX, shiftY)
  window.onmouseup = this.onRelease
}

onRelease = () => (window.onmousemove = null)
```

This ensures only one mousemove handler is active at a time and is automatically cleaned up.

## Best Practices

✅ Extend `PureComponent` for all non-root components  
✅ Use the `Feature` component to remove (not hide) inactive UI  
✅ Initialize services conditionally with config flags  
✅ Do expensive computations in constructors, not render()  
✅ Clean up subscriptions and event listeners in `componentWillUnmount`  
✅ Use sequential promise chains for ordered initialization  

## What to Avoid

❌ Don't extend `Component` unless you need to bypass PureComponent's shallow comparison  
❌ Don't compute feature status in `render()` — use the static features pattern + `this.features` getter  
❌ Don't add event listeners without removing them on unmount  
❌ Don't use `display: none` to hide content — use `Feature` to remove from DOM  
❌ Don't init services without checking their config flag first  
❌ Don't use `replaysSessionSampleRate > 0` — it adds significant overhead  
