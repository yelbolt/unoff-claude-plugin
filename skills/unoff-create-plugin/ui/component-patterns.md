---
name: component-patterns
description: PureComponent class pattern with WithConfig and WithTranslation HOCs, BaseProps spread, platformMessage event handling, and createPortal for modals/toasts. Always import from preact/compat (or preact for type-only imports) — never import React from 'react' in plugin source files. Use when writing new UI components, composing HOCs, or handling Canvas→UI messages in a component.
---

# Component Patterns

## Overview

See [core.md](../core.md) for the Preact/PureComponent stack facts. This file covers the concrete implementation: class component structure, the `WithConfig`/`WithTranslation` HOCs, `BaseProps`, and `platformMessage` handling.

> **Nuance core.md doesn't cover**: the React → Preact build-level alias exists only for third-party libraries (e.g. `@tolgee/react`). Application code must still import from `preact/compat` (or `preact` for type-only imports) directly — never `import React from 'react'`.

## Class Component Pattern

### Basic Structure

```typescript
import { PureComponent } from 'preact/compat'

interface MyComponentProps {
  // Props definition
}

interface MyComponentState {
  // State definition
}

class MyComponent extends PureComponent<MyComponentProps, MyComponentState> {
  state: MyComponentState = {
    // Initial state
  }

  // Event handlers as arrow functions (auto-bound)
  handleAction = () => {
    this.setState({ /* ... */ })
  }

  render() {
    return <div>{/* JSX */}</div>
  }
}

export default MyComponent
```

### PureComponent vs Component

- **`PureComponent`**: Implements `shouldComponentUpdate` with shallow prop/state comparison. Use for most components.
- **`Component`**: No automatic optimization. Use when you need custom update logic or when the component handles complex state (like `App.tsx`).

```typescript
// ✅ Most components — use PureComponent
class MyService extends PureComponent<Props, State> { ... }
class Feature extends PureComponent<FeatureProps> { ... }

// ✅ Root App component — uses Component (complex state)
class App extends Component<AppProps, AppState> { ... }
```

## Higher-Order Components (HOCs)

### WithConfig

Injects the `config` prop (type `ConfigContextType = Config`) from `ConfigContext`:

```typescript
// /src/app/ui/components/WithConfig.tsx
import { ComponentType, PureComponent } from 'preact/compat'
import { ConfigContext, ConfigContextType } from '../../config/ConfigContext'

export interface WithConfigProps {
  config: ConfigContextType
}

export const WithConfig = <P extends WithConfigProps>(
  WrappedComponent: ComponentType<P>
) => {
  return class WithConfigComponent extends PureComponent<
    Omit<P, keyof WithConfigProps>
  > {
    render() {
      return (
        <ConfigContext.Consumer>
          {(config) => {
            if (!config) throw new Error('Config context is undefined')
            return <WrappedComponent {...(this.props as P)} config={config} />
          }}
        </ConfigContext.Consumer>
      )
    }
  }
}
```

### WithTranslation

Injects the `t` translation function from Tolgee's `useTranslate` hook:

```typescript
// /src/app/ui/components/WithTranslation.tsx
import { useTranslate } from '@tolgee/react'
import type { ComponentType } from 'preact'

export interface WithTranslationProps {
  t: (key: string, params?: Record<string, any>) => string
}

export const WithTranslation = <P extends WithTranslationProps>(
  WrappedComponent: ComponentType<P>
): ComponentType<Omit<P, keyof WithTranslationProps>> => {
  const WithTranslationComponent = (
    props: Omit<P, keyof WithTranslationProps>
  ) => {
    const { t } = useTranslate()
    return <WrappedComponent {...(props as P)} t={t} />
  }
  return WithTranslationComponent
}
```

> Note: `WithTranslation` is a functional wrapper (uses a hook internally) while `WithConfig` is a class component wrapper. This is because Tolgee requires the `useTranslate` hook. `ComponentType` is imported as a type from `preact` (not `preact/compat`) since only the type is needed here.

### HOC Composition

HOCs are composed from inner to outer. The **export** line applies them:

```typescript
// Pattern: export default WithTranslation(WithConfig(MyComponent))

// Execution order:
// 1. WithConfig wraps MyComponent → adds `config` prop
// 2. WithTranslation wraps the result → adds `t` prop
// 3. Final component receives both `config` and `t`

class MyComponent extends PureComponent<MyComponentProps> {
  render() {
    // Both props are available
    const { config, t } = this.props
    return <div>{t('key', { name: config.information.pluginName })}</div>
  }
}

export default WithTranslation(WithConfig(MyComponent))
```

### Props Interface with HOCs

When defining component props, extend HOC interfaces:

```typescript
import { WithConfigProps } from '../components/WithConfig'
import { WithTranslationProps } from '../components/WithTranslation'
import { BaseProps } from '../../types/app'

// Full props include HOC injections
interface MyComponentProps extends WithConfigProps, WithTranslationProps, BaseProps {
  // Component-specific props
  customProp: string
}

// When using the component, you only pass non-HOC props:
// <MyComponent customProp="value" service={...} editor={...} ... />
// config and t are injected by HOCs
```

## BaseProps Pattern

The `BaseProps` type defines the common props passed down from `App.tsx` via spread:

```typescript
// /src/app/types/app.ts
export interface BaseProps {
  service: Service
  userSession: UserSession
  userIdentity: UserIdentity
  userConsent: Array<ConsentConfiguration>
  plans: Plans
  planStatus: PlanStatus
  trialStatus: TrialStatus
  trialRemainingTime: number
  creditsCount: number
  creditsRenewalDate: number
  editor: Editor
  documentWidth: number
}
```

In `App.tsx`, state is spread into child components:

```typescript
// App.tsx render()
<MyService
  {...this.props}   // config, t (from HOCs)
  {...this.state}   // All AppState fields (includes BaseProps)
/>
```

Child services/contexts receive everything they need via spread.

## Static Features Pattern

A component that gates features declares a `static features` method and a
`private get features()` getter, then reads `this.features.X` everywhere. The full
pattern is in [feature-flags.md](../config/feature-flags.md).

## Preact Event Handling — `e.currentTarget` Not `e.target`

In Preact, `e.target` is typed as `EventTarget | null` (not narrowed to `HTMLInputElement` etc.), unlike React. Always use `e.currentTarget` to access element properties.

```typescript
// ❌ WRONG — e.target is EventTarget | null in Preact
handleChange = (e: JSX.TargetedEvent<HTMLInputElement>) => {
  this.setState({ value: e.target.value }) // TypeScript error
}

// ✅ CORRECT — e.currentTarget is properly typed
handleChange = (e: JSX.TargetedEvent<HTMLInputElement>) => {
  this.setState({ value: e.currentTarget.value })
}
```

This applies to all event handlers: `onChange`, `onBlur`, `onInput`, `onFocus`, etc.

## platformMessage Event Handling

### Subscribing to Messages

Components listen for Canvas → UI messages via the `platformMessage` CustomEvent:

```typescript
class App extends Component<AppProps, AppState> {
  componentDidMount = () => {
    window.addEventListener(
      'platformMessage',
      this.handleMessage as EventListener
    )
    window.addEventListener('resize', this.handleResize)
  }

  componentWillUnmount = () => {
    window.removeEventListener(
      'platformMessage',
      this.handleMessage as EventListener
    )
    window.removeEventListener('resize', this.handleResize)
  }

  handleMessage = (e: CustomEvent<PluginMessageData>) => {
    const path = e.detail

    try {
      const actions: { [action: string]: () => void } = {
        SWITCH_SERVICE: () => this.setState({ service: path.data.service }),
        SET_THEME: () => {
          document.documentElement.setAttribute('data-mode', path.data.theme)
        },
        CHECK_PLAN_STATUS: () =>
          this.setState({ planStatus: path.data.planStatus }),
        POST_MESSAGE: () =>
          this.setState({
            isNotificationDisplayed: true,
            notification: {
              type: path.data.type,
              message: path.data.message,
              timer: path.data.timer ?? 5000,
            },
          }),
        DEFAULT: () => null,
      }

      return actions[path.type ?? 'DEFAULT']?.()
    } catch (error) {
      console.error(error)
    }
  }
}
```

### Sending Messages to Canvas

```typescript
import { sendPluginMessage } from '../utils/pluginMessage'

// sendPluginMessage dispatches a 'pluginMessage' CustomEvent
// The bridge in index.tsx catches it and calls parent.postMessage()
sendPluginMessage(
  {
    pluginMessage: {
      type: 'SET_ITEMS',
      items: [{ key: 'credits_count', value: 42 }],
    },
    pluginId: this.props.config.env.pluginId,
  },
  this.props.config.urls.platformUrl
)
```

## Modal / Portal Pattern

Modals and notifications use `createPortal` to render outside the main component tree:

```typescript
import { createPortal } from 'preact/compat'

// In App.tsx render()
<Feature isActive={this.state.modalContext !== 'EMPTY'}>
  {document.getElementById('modal') &&
    createPortal(
      <Modal
        {...this.props}
        {...this.state}
        rawData={this.state}
        context={this.state.modalContext}
        onClose={() => this.setState({ modalContext: 'EMPTY' })}
      />,
      document.getElementById('modal') ?? document.createElement('app')
    )}
</Feature>

// Toast notifications use a separate portal target
<Feature isActive={this.state.isNotificationDisplayed}>
  {document.getElementById('toast') &&
    createPortal(
      <Modal
        {...this.props}
        {...this.state}
        rawData={this.state}
        context="NOTIFICATION"
        onClose={() => this.setState({ isNotificationDisplayed: false })}
      />,
      document.getElementById('toast') ?? document.createElement('app')
    )}
</Feature>
```

Portal targets are defined in `index.html`:
```html
<div id="app"></div>
<div id="modal"></div>
<div id="toast"></div>
```

## State Lifting via Callbacks

Child components communicate state changes upward via callback props:

```typescript
// App.tsx passes state-updating callbacks
<Shortcuts
  {...this.props}
  {...this.state}
  onReOpenAnnouncements={(e) => this.setState({ ...e })}
  onReOpenAbout={(e) => this.setState({ ...e })}
  onReOpenPreferences={(e) => this.setState({ ...e })}
  onUpdateConsent={(e) => this.setState({ ...e })}
  onUpdateLanguage={(e) => this.setState({ ...e })}
/>

// Child component triggers partial state update:
this.props.onReOpenAbout({ modalContext: 'ABOUT' })
```

## Component File Organization

```
/src/app/ui/
  App.tsx                    # Root component (Component, not PureComponent)
  components/
    Feature.tsx              # Conditional rendering wrapper
    WithConfig.tsx           # Config injection HOC
    WithTranslation.tsx      # Translation injection HOC
  contexts/
    Modal.tsx                # Modal routing component
    MyFirstContext.tsx        # Context-level views
    MySecondContext.tsx
    MyThirdContext.tsx
  modules/
    Icon.tsx                 # Custom icon module
    LangPreferences.tsx      # Language settings
    PlanControls.tsx         # Plan/subscription UI
    Shortcuts.tsx            # Keyboard shortcuts panel
    modals/
      About.tsx              # About dialog
      Announcements.tsx      # Announcements dialog
  services/
    MyService.tsx            # Main service view
  subcontexts/
    MySubcontextA.tsx        # Sub-context views
    MySubcontextB.tsx
    MySubcontextC.tsx
  stylesheets/
    app.css                  # Global styles
```

## Best Practices

✅ Import from `preact/compat` (runtime) or `preact` (types), never from `react`  
✅ Extend `PureComponent` by default, `Component` only for `App.tsx`  
✅ Write handlers as arrow functions, so `this` is bound  
✅ Export as `WithTranslation(WithConfig(MyComponent))`  
✅ Spread `{...this.props} {...this.state}` to children instead of passing each prop  
✅ Gate with the `Feature` component, not with a raw `&&` condition  
✅ Remove every listener and subscription in `componentWillUnmount`
