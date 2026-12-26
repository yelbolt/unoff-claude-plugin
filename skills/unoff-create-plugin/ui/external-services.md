---
name: external-services
description: Integration patterns for Supabase (auth), Sentry (error monitoring with replay), Mixpanel (analytics, EU cookie-less), Tolgee (i18n), and Notion CMS (announcements, onboarding via Cloudflare Worker). Use when integrating, configuring, or initializing external services in the plugin.
---

# External Services Integration

All services live in `src/app/external/` and run on the **UI side** only.

| Folder         | Service                         | Exports                                                                              |
| -------------- | ------------------------------- | ------------------------------------------------------------------------------------ |
| `auth/`        | Supabase + auth worker          | `initSupabase`, `getSupabase`, `signIn`, `signOut`, `checkConnectionStatus`          |
| `cms/`         | Notion, via announcements worker | `initNotion`, `buildHeaders`, `getAnnouncements`, `getOnboarding`, `checkAnnouncementsVersion` |
| `license/`     | Lemon Squeezy, via CORS worker  | See [payment-systems.md](../externals/payment-systems.md)                            |
| `monitoring/`  | Sentry                          | `initSentry`, `getSentry`                                                            |
| `tracking/`    | Mixpanel                        | `initMixpanel`, `getMixpanel`, `setMixpanelEnv`, `setEditor`, `track*Event`          |
| `translation/` | Tolgee                          | See [i18n.md](./i18n.md)                                                             |

## The Singleton Pattern

The SDK is configured **once** in `src/app/index.tsx`, behind its config flag and
an env variable check, then handed to an `init*` function. Everything else calls
`get*`, which returns `null` when the service is disabled:

```typescript
// src/app/external/auth/index.ts
let supabaseInstance: SupabaseClient | null = null

export const initSupabase = (url: string, key: string) => {
  if (!supabaseInstance) supabaseInstance = createClient(url, key)
  return supabaseInstance
}

export const getSupabase = () => supabaseInstance
```

```typescript
// src/app/index.tsx
if (globalConfig.env.isSupabaseEnabled && supabaseAnonKey !== undefined)
  initSupabase(globalConfig.urls.databaseUrl, supabaseAnonKey)
```

For the full init code of each SDK and the startup order, see
[app-bootstrap.md](./app-bootstrap.md). For the env variables, see
[global-config.md](../config/global-config.md). To add a service, follow the same
three steps: singleton module, `is{Service}Enabled` flag, guarded init.

## Authentication (Supabase)

The plugin iframe cannot host an OAuth redirect, so sign-in goes through the
browser and a worker:

1. `signIn({ authWorkerUrl, authUrl, platformUrl, pluginId })` asks the worker for a passkey
2. `OPEN_IN_BROWSER` opens the auth page with that passkey
3. The UI polls the worker every 5 seconds, and rejects after 2 minutes
4. Tokens are saved with `SET_ITEMS` (`supabase_access_token`, `supabase_refresh_token`)
5. `checkConnectionStatus(accessToken, refreshToken)` calls `supabase.auth.setSession`

On the next run, `CHECK_USER_AUTHENTICATION` brings the stored tokens back and
`checkConnectionStatus` restores the session. `App.tsx` listens to
`onAuthStateChange` and stores the new tokens on `TOKEN_REFRESHED`.

`signOut({ authUrl, platformUrl, pluginId })` signs out with `scope: 'local'`,
deletes both tokens with `DELETE_ITEMS`, then sends `SIGN_OUT`.

## Monitoring (Sentry)

Enabled in production only. In development a console logger takes its place. See
[error-handling.md](./error-handling.md).

## Analytics (Mixpanel)

The package is `mixpanel-figma` on Figma and `mixpanel-browser` on Penpot. It runs
on the EU host, without cookies or persistence.

Never call `mixpanel.track` from a component: add a typed function to
`eventsTracker.ts`. Each one follows this shape, and stops without **user consent**:

```typescript
export const trackLanguageEvent = (
  isEnabled: boolean,
  userSessionId: string,
  userIdentityId: string,
  planStatus: PlanStatus,
  consent: boolean,
  options: LanguageEvent
) => {
  const mixpanel = getMixpanel()
  const id = getOptimizedUserId(userSessionId, userIdentityId)

  if (!consent || !isEnabled) return
  if (mixpanel)
    mixpanel.track('Language Updated', {
      Env: getMixpanelEnv(),
      Editor: getEditor(),
      Plan: planStatus,
      Lang: options.lang,
    })

  if (id === '') return
  if (mixpanel) mixpanel.identify(id)
}
```

Call site:

```typescript
trackLanguageEvent(
  this.props.config.env.isMixpanelEnabled,
  this.props.userSession.id,
  this.props.userIdentity.id,
  this.props.planStatus,
  this.props.userConsent.find((consent) => consent.id === 'mixpanel')
    ?.isConsented ?? false,
  { lang: lang }
)
```

Declare the options type in `src/app/types/events.ts`. A new vendor that needs
consent is added to `getUserConsent` in `src/app/stores/consent.ts`.

## Content (Notion CMS)

Announcements and onboarding live in Notion databases. The plugin never calls the
Notion API directly, only the announcements worker.

- `getAnnouncements(workerUrl, dbId, platform)` filters on the `Platforms` property
- `getOnboarding(workerUrl, dbId, platform, editor)` filters on `Platforms` **and**
  `Editors` (`dev` and `dev_vscode` both map to `Dev`)
- `checkAnnouncementsVersion(workerUrl, dbId)` returns the current version string

```typescript
getAnnouncements(
  this.props.config.urls.announcementsWorkerUrl,
  this.props.config.env.announcementsDbId,
  this.props.config.env.platform
)
  .then((announcements) => this.setState({ announcements, status: 'LOADED' }))
  .catch(() => this.setState({ status: 'ERROR' }))
```

The remote version is compared with the stored one by `checkAnnouncementsStatus`
on the Canvas side:

| Condition                      | Outcome                              |
| ------------------------------ | ------------------------------------ |
| Both versions empty, or equal  | `NO_ANNOUNCEMENTS`                   |
| Local empty, onboarding unread | `DISPLAY_ONBOARDING_DIALOG`          |
| Local empty, onboarding read   | `DISPLAY_ANNOUNCEMENTS_DIALOG`       |
| Major version changed          | `DISPLAY_ANNOUNCEMENTS_DIALOG`       |
| Minor version changed          | `DISPLAY_ANNOUNCEMENTS_NOTIFICATION` |

**The Notion key stays out of production builds.** Vite embeds every `VITE_*`
variable in the bundle, so the key is set only in the local environment file, for development.
In production it is a secret of the worker, and `buildHeaders()` returns `{}`.
When the header is sent, the worker must answer the CORS preflight and allow
`Authorization`.

## What to Avoid

❌ Don't initialize a service in a component  
❌ Don't call a `get*` singleton without handling `null`  
❌ Don't leave a service promise without `.catch()`  
❌ Don't put a secret in a `VITE_*` variable
