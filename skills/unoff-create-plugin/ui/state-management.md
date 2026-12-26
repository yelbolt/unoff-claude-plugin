---
name: state-management
description: State management using Nanostores atoms ($prefix, subscribe, dual update), PureComponent class state, and Canvas storage sync (figma.clientStorage on Figma, penpot.localStorage on Penpot). Use when adding shared state, managing user preferences across sessions, or syncing state between Canvas and UI.
---

# State Management

## Where State Lives

| State                                               | Mechanism                                            |
| --------------------------------------------------- | ---------------------------------------------------- |
| Local to one component (form input, loading, error) | `this.state` in a `PureComponent`                    |
| App-wide session state (plan, user, editor, modal)  | `App.tsx` state, spread to children as `BaseProps`   |
| Shared across unrelated components                  | Nanostores atom in `src/app/stores/`                 |
| Persisted across runs                               | Canvas storage, through `SET_ITEMS` / `DELETE_ITEMS` |
| Static configuration and theme                      | `ConfigContext` / `ThemeContext`, read-only          |

For `BaseProps` and the HOCs, see [component-patterns.md](./component-patterns.md).

## Atoms

Atoms are prefixed with `$`. Keep them small, one concern per file:

```typescript
// src/app/stores/preferences.ts
import { atom } from 'nanostores'

export const $isSuggestedLanguageDisplayed = atom<boolean>(false)
export const $pluginWindowWidth = atom<number>(640)
export const $pluginWindowHeight = atom<number>(400)
```

| Store            | Exports                                                                                  |
| ---------------- | ---------------------------------------------------------------------------------------- |
| `consent.ts`     | `$userConsent`, `getUserConsent`, `updateUserConsent`, `updateUserConsentWithData`       |
| `credits.ts`     | `$creditsCount`                                                                          |
| `features.ts`    | `featuresScheme`, `doSpecificMode` — see [feature-flags.md](../config/feature-flags.md)  |
| `history.ts`     | `$itemsHistory`, `$canUndo`, `$canRedo`, `pushItems`, `undoItems`, `redoItems`           |
| `preferences.ts` | the three atoms above                                                                    |

Read with `$atom.get()`, write with `$atom.set(value)`. Always set a new
reference for arrays and objects, never mutate the current value.

## Subscribing in a Class Component

`.subscribe()` fires immediately with the current value, then on every change. It
returns an unsubscribe function: store it and call it on unmount.

```typescript
class MyComponent extends PureComponent<Props, State> {
  private subscribeUserConsent: (() => void) | undefined

  componentDidMount = () => {
    this.subscribeUserConsent = $userConsent.subscribe((value) => {
      this.setState({ userConsent: [...value] })
    })
  }

  componentWillUnmount = () => {
    if (this.subscribeUserConsent) this.subscribeUserConsent()
  }
}
```

## Dual Update: State + Canvas Storage

When an atom must also persist, do both in the same subscription. Skip the first
emission, otherwise the atom's default overwrites the stored value on startup:

```typescript
// App.tsx
private isFirstCreditCountSubscription = true

this.subscribeCreditCount = $creditsCount.subscribe((value) => {
  if (this.isFirstCreditCountSubscription) {
    this.isFirstCreditCountSubscription = false
    return
  }

  const adjustedValue = value < 0 ? 0 : value
  this.setState({ creditsCount: adjustedValue })

  sendPluginMessage(
    {
      pluginMessage: {
        type: 'SET_ITEMS',
        items: [{ key: 'credits_count', value: adjustedValue }],
      },
      pluginId: this.props.config.env.pluginId,
    },
    this.props.config.urls.platformUrl
  )
})
```

Reading back goes the other way: `LOAD_DATA` runs the Canvas checks, each posts a
`CHECK_*` message, and `App.handleMessage` sets the atom and the state. The UI
side is identical on both platforms; only the Canvas storage call differs. See
[Figma](../bridge/figma/bridge-functions.md) and
[Penpot](../bridge/penpot/bridge-functions.md) bridge functions.

## Undo/Redo History

For a view whose changes must be undoable, keep **past / present / future** in one
atom and derive the flags:

```typescript
// src/app/stores/history.ts
import { atom, computed } from 'nanostores'

interface ItemsHistoryState {
  past: string[][]
  present: string[]
  future: string[][]
}

export const $itemsHistory = atom<ItemsHistoryState>({
  past: [],
  present: [],
  future: [],
})

export const $canUndo = computed($itemsHistory, (h) => h.past.length > 0)
export const $canRedo = computed($itemsHistory, (h) => h.future.length > 0)

export const pushItems = (newPresent: string[]): void => {
  const { past, present } = $itemsHistory.get()
  $itemsHistory.set({
    past: [...past, present],
    present: newPresent,
    future: [], // any new action clears the future
  })
}

export const undoItems = (): void => {
  const { past, present, future } = $itemsHistory.get()
  if (past.length === 0) return
  $itemsHistory.set({
    past: past.slice(0, -1),
    present: past[past.length - 1],
    future: [present, ...future],
  })
}

export const redoItems = (): void => {
  const { past, present, future } = $itemsHistory.get()
  if (future.length === 0) return
  $itemsHistory.set({
    past: [...past, present],
    present: future[0],
    future: future.slice(1),
  })
}
```

Mutations always go through `pushItems`. Subscribe to `$itemsHistory`, `$canUndo`
and `$canRedo` as above, then pass the actions directly to the buttons:

```tsx
<Button type="icon" icon="undo" isDisabled={!this.state.canUndo} action={undoItems} />
<Button type="icon" icon="redo" isDisabled={!this.state.canRedo} action={redoItems} />
```

For another data type, replace `string[]` with your own item type.

## What to Avoid

❌ Don't add another state library or hooks-based stores  
❌ Don't write to browser `localStorage`: persist through the Canvas  
❌ Don't leave a subscription without its unsubscribe in `componentWillUnmount`  
❌ Don't put component-only UI state in an atom
