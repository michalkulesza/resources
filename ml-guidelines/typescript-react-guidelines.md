# TypeScript + React Engineering Guidelines

This document is a portable default for writing readable, predictable React
applications in TypeScript. Copy it into a new repository as `AGENTS.md`,
`CLAUDE.md`, or a contributor guide, then replace the values in the
**Project decisions** section.

The rules use the architecture and tooling proven in Carrot's `apps/web` as
their baseline: React, strict TypeScript, Vite, React Query, Tailwind CSS,
ESLint flat config, and Prettier. Product-specific names are intentionally not
part of the rules.

**Instruction for AI/ML coding assistants:** Whenever you are asked to fix or
change TypeScript, JavaScript, React, CSS, Tailwind, responsive layout, or any
other web UI or styling code, check the work against these guidelines and
consider whether the change reveals a reusable rule that should be added here
for future work; update this guide when it does, but do not add project-specific
details or duplicate an existing rule.

Normative words have their usual meaning:

- **must**: required unless a documented project constraint prevents it;
- **should**: the default, with exceptions allowed when the code explains why;
- **may**: optional.

## Project decisions

Fill these in before using the guide in another project. Do not leave multiple
competing choices for contributors to guess between.

```md
- Package manager: pnpm
- Runtime/package versions: defined in package.json and the lockfile
- App directory: apps/web
- Shared package directory: none yet
- Server-state library: TanStack React Query
- Router: React Router framework mode
- Styling: Tailwind CSS
- Component library: none
- Internationalization: i18next
- Supported locales: English (`en`)
- Unit/component tests: Vitest + React Testing Library
- Browser tests: none yet
- Error reporting: none yet
```

The lockfile is authoritative. Use one package manager throughout the
repository and pin a `packageManager` version in the root `package.json`.

## Core principles

1. Optimize for the next reader. Prefer explicit names, small modules, and
   unsurprising control flow over clever compression.
2. Keep one source of truth for each fact. Derive values instead of copying
   them into another state variable.
3. Put behavior at the narrowest sensible layer. UI components render and
   coordinate; API clients transport data; hooks own reusable stateful logic;
   pure helpers transform values.
4. Make invalid states difficult to represent with narrow types, discriminated
   unions, and boundary validation.
5. Treat loading, empty, error, retry, success, and permission states as part
   of the feature.
6. Every user action must remain correct when clicked or tapped rapidly.
7. Accessibility, responsive layout, localization, and failure handling are
   acceptance criteria, not later cleanup.
8. Automate style. Formatting and lint rules must be runnable locally and in
   CI; reviews should focus on behavior and design.

## Recommended repository layout

```text
apps/
  web/
    src/
      api/                 # app-specific client setup and transport adapters
      components/          # reusable application UI
      context/             # truly app-wide client state/providers
      hooks/               # reusable web-only hooks
      pages/               # route-level features
        FeatureName/
          index.tsx        # route/container entry point
          FeatureRow.tsx   # focused feature components
          helpers.ts       # pure feature-local transformations
          useFeature.ts    # feature-local hook
      routing/             # routes and URL-state parsing/building
      utils/               # reusable pure web utilities
      App.tsx               # provider and route composition
      main.tsx              # browser bootstrap only
      index.css             # global tokens and rare global utilities
packages/
  shared/
    src/
      api/                 # platform-neutral client factory
      hooks/               # reusable query/mutation hooks
      locales/             # translation resources
      utils/               # platform-neutral pure functions
      types.ts             # shared domain and transport types
```

Start a feature locally under its page or feature directory. Promote code to a
top-level `components`, `hooks`, or `utils` directory only after it has a real
second consumer. Cross-application code belongs in a shared package only when
it is platform-neutral and has a stable public API.

Treat the application layout as an exception to the second-consumer rule. Keep
the layout, sidebar, and top bar in separate app-level components rather than
inside a page feature. Keep the app-wide sidebar identity, navigation, and
account content with the sidebar. Derive its active section from the URL and
its badges from shared query state instead of passing page-specific copies.
Use compound sections when sidebar or top-bar content needs to vary. Keep
page-specific top-bar controls in the page feature.

Avoid catch-all files such as `misc.ts`, `common.ts`, or an unbounded
`utils.ts`. Name a module after the concept it owns.

## Files, names, and exports

- Use `.tsx` only when a file contains JSX; otherwise use `.ts`.
- Use `PascalCase.tsx` for components and providers, `useCamelCase.ts` for
  hooks, and descriptive `camelCase.ts` names for utilities.
- Separate function declarations, multiline function-valued constants, hook
  calls, and control-flow blocks from surrounding statements with a blank
  line. Put a blank line before `return` statements.
- Declare functional components as `const` arrow functions.
- Give every component its own named directory with an `index.tsx` entry point.
  Place child components in their own nested named directories; for example,
  `Sidebar/index.tsx` and `Sidebar/SidebarLink/index.tsx`.
- Do not define multiple components in one file. Extract nested UI into its own
  component directory instead of growing a parent component file.
- Keep a private SVG or icon component in the directory of the component that
  owns it. When sibling components share icons, place them in an
  `Icons/index.tsx` directory under their common parent; never leave separate
  icon components in a page or unrelated parent component file.
- A feature directory may use `index.tsx` as its public entry point. Do not
  create wide barrel files that hide dependencies or introduce cycles.
- Prefer named exports for reusable hooks, utilities, types, and constants.
  A route or component file may default-export its primary component when that
  is the established app convention.
- Use `SCREAMING_SNAKE_CASE` for module-level constants and magic thresholds.
- Name booleans as facts (`isLoading`, `hasAccess`, `canSubmit`) and event
  handlers by intent (`handleSubmit`, `handleRecipeDeleted`).
- When behavior branches on a finite value such as a tab or status, prefer a
  `switch` with one case per value over a long chain of boolean conditions.
  Keep each case's rule visible and return its result directly.

### Splitting large files

- Keep every source file at or under 450 lines. Treat the limit as a trigger
  to split by responsibility, not as a target to squeeze under.
- Move each independent concern (tags, notes, deletion, shopping actions) into
  a `useThing` hook, and each mode or branch of JSX (a tab panel, an edit vs
  view layout) into its own component. Leave orchestration that touches most
  of the state in the parent.
- Hooks must run before any early `return null`, so hooks extracted from a
  component accept nullable inputs and guard internally.
- Before extracting, merge near-identical handlers, duplicated JSX (banners,
  notices), and repeated inline SVGs into one runner, component, or icon.
- If an extracted component needs more than about 15 props, bundle related
  handlers into a typed object or split it further instead of threading
  everything through.
- When two layouts differ only in a detail such as spacing, expose a prop
  rather than forking the component.
- Run Prettier only on the files you changed so the diff stays reviewable.

## Imports

Keep imports easy to scan in this order, separated by blank lines when groups
are non-trivial:

1. React and framework imports;
2. third-party packages;
3. workspace/shared-package imports;
4. app-absolute or relative imports;
5. styles and other side-effect imports.

Use `import type` for type-only imports. Import from a package's documented
public exports, not its private source paths. Prefer short feature-local
relative paths; add a single app alias such as `@/` when upward traversal has
become noisy. Do not create several aliases for the same directory.

## TypeScript rules

### Compiler baseline

New browser applications must enable strict type checking and emit through the
bundler, not TypeScript:

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "isolatedModules": true,
    "moduleDetection": "force",
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "skipLibCheck": true
  },
  "include": ["src"]
}
```

Consider enabling `noUncheckedIndexedAccess` and
`exactOptionalPropertyTypes` at project creation. Turning them on later can be
a large migration, so decide early.

### Everyday type design

- Never introduce implicit `any`. Prefer `unknown` at untrusted boundaries and
  narrow it before use.
- Give every component a narrow, explicit props `interface` or `type` close to
  the component.
- Reuse domain types from their owning package. Do not recreate API response
  shapes inside components.
- Model finite values as unions (`'idle' | 'saving' | 'saved'`) or enums owned
  by the domain, not arbitrary strings.
- Prefer discriminated unions to several related booleans when only certain
  combinations are valid.
- Use `T | null` when absence is an intentional state. Use an optional field
  when the field itself may be omitted. Do not alternate without meaning.
- Let TypeScript infer obvious local values. Add explicit return types to
  exported utilities, public hooks, context methods, and async boundaries when
  they clarify the contract.
- Avoid non-null assertions. They are acceptable only at a proven bootstrap
  invariant, such as a statically present root DOM element.
- Do not use `as` to silence uncertainty. Parse or validate external data, and
  keep unavoidable assertions next to the boundary that justifies them.

Example:

```tsx
interface RecipeRowProps {
  recipe: Recipe
  isBusy: boolean
  onOpen: (recipeId: string) => void
}

const RecipeRow = ({ recipe, isBusy, onOpen }: RecipeRowProps) => {
  const handleOpen = () => onOpen(recipe.id)

  return (
    <button type="button" disabled={isBusy} onClick={handleOpen}>
      {recipe.title}
    </button>
  )
}
```

## React components

- A component should have one recognizable job. Split it when independent
  sections have their own state, effects, event handling, or reusable UI.
- Keep render bodies declarative. Move complex transformations into named pure
  helpers and reusable stateful behavior into hooks.
- Extract domain-to-display transformations from JSX callbacks when they map
  stored identifiers, apply fallback rules, or combine multiple fields. Give
  the pure formatter a domain-specific name and cover its edge cases directly.
- Use early returns for whole-component loading, error, authorization, and
  empty states. Avoid nested ternary trees.
- Keep JSX nesting shallow. Extract repeated list rows, modal bodies, and
  substantial responsive variants.
- Use stable domain identifiers as React keys. Never use an array index when
  items can be inserted, deleted, sorted, filtered, or reordered.
- Do not mutate props, query data, or state. Produce a new value.
- Do not copy props into state unless the component deliberately owns an
  editable draft and defines how that draft resets or reconciles.
- Prefer controlled form fields when validation, submission, or reset behavior
  matters.
- Use fragments only when no semantic wrapper is appropriate.

### Hooks

- Call hooks unconditionally and only at component or custom-hook top level.
- A custom hook begins with `use` and exposes behavior/state, not JSX.
- Use `useState` for local independent values and `useReducer` for related
  transitions that form a state machine.
- Compute cheap derived values during render. Use `useMemo` only for expensive
  work or when referential stability is required by a dependency/consumer.
- Use `useCallback` when callback identity matters to a memoized child, an
  effect, a context value, or an external subscription. Do not wrap every
  handler automatically.
- Do not add `useMemo`, `useCallback`, or `memo` merely to avoid recreating a
  value or function during render. Each adds comparison, closure, dependency,
  and readability costs; use one only when it prevents measured expensive work
  or satisfies a real identity requirement.
- List complete hook dependencies. A warning from `exhaustive-deps` requires a
  design fix or a narrowly documented exception, not a casual disable comment.
- Context providers should memoize object values and callbacks when consumers
  depend on stable identity.
- A context hook must fail clearly outside its provider:

```tsx
const SessionContext = createContext<SessionContextValue | null>(null)

export const useSession = () => {
  const value = useContext(SessionContext)
  if (!value) throw new Error('useSession must be used within SessionProvider')

  return value
}
```

### Effects

Use an effect only to synchronize React with something outside React: network
subscriptions, timers, browser APIs, storage, analytics, or imperative widgets.
Do not use effects to calculate render data or mirror one state value into
another.

Every effect that acquires a resource must release it. Guard async completion
when an old request can resolve after dependencies change or the component
unmounts. Prefer `AbortController` when the API supports cancellation; a stale
flag is acceptable for browser APIs that do not.

```tsx
useEffect(() => {
  const controller = new AbortController()

  void loadPreview(id, controller.signal).then(setPreview).catch((error) => {
    if (!controller.signal.aborted) reportError(error)
  })

  return () => controller.abort()
}, [id])
```

Do not silently swallow unexpected errors. An empty `catch` is reserved for a
truly best-effort capability whose failure has no user impact; add a short
comment explaining why.

## State ownership

Choose state by its meaning:

| State kind | Owner |
| --- | --- |
| Server data and request status | React Query |
| Shareable/bookmarkable view state | URL path, query, or hash |
| Component interaction and draft input | Local React state |
| Small app-wide client concern | A focused context |
| Persisted user/domain setting | Server, surfaced through React Query |
| Short-lived navigation payload | Router state only when refresh need not preserve it |

Do not place fetched data in context merely to make it global. Do not maintain
a second local copy of query data unless implementing a named draft or
optimistic override with reconciliation rules.

Contexts must remain focused. Separate authentication, notifications, timers,
and other independent concerns instead of creating one application-state
provider.

## Server data and API boundaries

### API client

- Centralize base URL, credentials/auth headers, JSON parsing, error mapping,
  and unauthorized behavior in one client.
- UI code must not scatter raw `fetch` calls. A specialized transport such as
  a file download may use `fetch` behind a named API function.
- Export domain request/response types from the domain or shared package.
- Keep secrets and server-only configuration out of client-exposed environment
  variables. Browser code can never safely contain a secret.
- Prefer same-origin `/api` calls in the browser and proxy them during local
  development. This keeps cookies and production routing consistent.
- Convert non-success responses into useful typed errors at the client
  boundary. Components should not know transport response formats.

### React Query

- Use React Query for remote data, caching, retries, invalidation, and mutation
  status.
- Query keys are stable arrays ordered from broad to specific, for example
  `['recipes', householdId, filters]`. Centralize key factories as the feature
  grows.
- Include every input that changes the result in the query key.
- Use `enabled` when required input is absent; do not send placeholder requests.
- Mutation success should update known cache data directly or invalidate the
  narrowest affected keys.
- Keep optimistic behavior explicit: snapshot, optimistic update, rollback on
  error, then reconcile with the server.
- Do not hide business workflows inside generic presentational components.

### Repeated and concurrent actions

Every user-triggered async action must define what happens on rapid repetition.
Choose the mechanism that matches the operation:

- disable/block while pending for one-shot form submissions;
- debounce replaceable search or filter requests;
- serialize ordered preference writes;
- deduplicate identical in-flight requests;
- use a stable idempotency key for retryable create/import/payment operations;
- use an optimistic override for responsive toggles, then reconcile with the
  latest server result.

The backend must also tolerate duplicate requests. A disabled button improves
the interface but is not a correctness guarantee.

Always restore pending state in `finally`. Scope busy state to the smallest
useful action; if rows act independently, track the busy row ID instead of
locking the entire page.

```tsx
const handleSubmit = async () => {
  if (isSaving) return

  setIsSaving(true)
  setError(null)
  try {
    await saveItem({ ...draft, idempotencyKey: crypto.randomUUID() })
    onSaved()
  } catch (error) {
    setError(toUserMessage(error))
  } finally {
    setIsSaving(false)
  }
}
```

For retries of the same logical operation, retain the same idempotency key;
generate a new one only for a new operation.

## Routing and URL state

- Put identity and durable navigation state in the URL when users should be
  able to refresh, bookmark, share, or use browser back/forward.
- Treat path parameters, query parameters, hashes, and router state as
  untrusted input. Parse into a typed value and provide safe defaults.
- Pair parsers with path builders so serialization rules live in one module.
- Canonicalize URL values where useful: remove empty defaults, deduplicate and
  sort set-like values, and encode path segments.
- Preserve unrelated query/hash state deliberately rather than accidentally.
- Validate return URLs as same-origin and against known routes before
  navigating. Reject protocol-relative values beginning with `//`.
- Use replace navigation for transient filter edits that should not create a
  browser-history entry per keystroke.

## Forms, errors, and feedback

- Use semantic `<form>` submission so keyboard and assistive technology work.
- Give every input a visible label or an accurate localized accessible name.
- Validate at the boundary and show actionable field or form errors.
- Preserve user input after a recoverable failure.
- Disable submission while pending and communicate progress in the control or
  an `aria-live="polite"` region.
- Confirm destructive actions when they are hard to undo.
- Surface expected failures to the user. Send unexpected failures to the
  configured error reporter with useful context, but never secrets or tokens.
- In React Router framework mode, export a route `ErrorBoundary` from the root
  route and from routes that need a distinct fallback. Use the framework-provided
  error prop to distinguish response errors from unexpected errors. The router
  renders the nearest route boundary for loader, action, and route-render errors.
- Wrap an independently useful component or widget in a class-based React error
  boundary when its render failure should leave the rest of the route usable.
  Give that subtree a local fallback and a way to retry. Do not wrap every
  component by default; place boundaries at meaningful recovery points.
- Handle expected request failures, event-handler errors, and asynchronous
  failures in their own flows. React component boundaries do not catch those
  errors automatically.
- Remove temporary `console.log` calls before merging. Keep intentional
  `console.error` calls only at an error-reporting boundary.

## Styling and responsive UI

- Use Tailwind utility classes for component styling.
- Avoid inline `style` unless a value is genuinely runtime-computed and cannot
  be expressed safely as a class.
- Keep global CSS limited to design tokens, resets, third-party integration,
  and utilities Tailwind cannot express cleanly.
- Prefer semantic tokens (`primary`, `danger`, `background`) over repeated raw
  colors. Define tokens once and verify foreground/background contrast.
- Use the component library consistently for primitives such as buttons,
  dialogs, toasts, and inputs. Wrap it when the app needs one stable local API.
- Design mobile-first. Add larger breakpoints as enhancements and verify both
  narrow and wide layouts.
- Account for mobile safe areas where controls touch viewport edges.
- Prevent accidental overflow with `min-w-0`, wrapping, truncation, and
  scrollable regions where content can be long or translated.
- Keep touch targets comfortable and do not make hover the only way to reveal
  essential behavior.
- Use `dvh` where browser chrome makes `vh` unsuitable for full-height dialogs.
- Respect reduced-motion preferences for non-essential animation.

Class strings should remain readable. Extract a component or use a class-name
composition helper when variants create repeated conditional class blocks; do
not invent an abstraction for a single short class list.

### Popup components and transitions

- Reuse existing dialog, sheet, popover, and menu primitives. When multiple
  features share popup behavior, extract a shared component for the shell,
  backdrop, transitions, and dismissal lifecycle. Keep feature content and
  actions in callers; use props or composition for layout variants.
- Animated popups must animate both opening and closing. Keep the surface,
  backdrop, and displayed content mounted until the exit finishes, including
  when a parent conditional or route change removes the popup.
- Use the animation library's presence or completion API to coordinate
  unmounting. Avoid guessed timeouts and clearing content or resetting the
  displayed mode before the exit completes.
- Apply the same lifecycle to every dismissal path: close controls, Escape,
  backdrop clicks, and navigation. Prevent actions on exiting surfaces and
  preserve the primitive's focus management.
- Handle reopening during an exit: cancel stale completion, restore the open
  visual state and focus, and ensure the old exit cannot unmount the reopened
  popup. When reduced motion skips animation, removal must still complete.

## Accessibility

- Prefer native semantic elements before ARIA: `button`, `nav`, `main`,
  `label`, headings, lists, and forms.
- Every interactive element must be keyboard reachable and have a visible
  focus state.
- Icon-only controls need a localized accessible name. Decorative icons use
  `aria-hidden="true"`.
- Dialogs must manage focus, expose a name, support Escape, and return focus on
  close. Prefer an accessible component-library primitive.
- Communicate busy, validation, and live update states without relying only on
  color.
- Images need meaningful localized alt text, or `alt=""` when decorative.
- Maintain logical heading order and DOM order across responsive layouts.
- Test common flows by keyboard and run an automated accessibility check.

## Internationalization

- Do not introduce user-facing text directly in components. Use translation
  keys for labels, placeholders, errors, empty states, toasts, accessibility
  labels, and confirmation copy.
- Add each new key to every supported locale in the same change.
- Use interpolation and pluralization instead of concatenating translated
  fragments.
- Store stable machine values in state and APIs; translate only for display.
- Format dates, times, numbers, and units with locale-aware APIs.
- Expect translations to be longer than the source language and ensure layouts
  wrap or truncate intentionally.
- Code running outside the React tree, such as a service worker, needs an
  explicit localization strategy rather than access to React hooks.

## Performance

Correctness and clarity come first. Measure before adding memoization.

- Avoid duplicate network requests and accidental query-key churn.
- Keep state local so unrelated sections do not rerender.
- Memoize expensive derived collections, such as filtered, grouped, or sorted
  lists, when renders can reuse the same inputs. Include every value read by
  the calculation in its dependencies. Do not memoize simple arithmetic or
  property access.
- Trace memoized values back to their source. If a parent transforms stable
  data into an array or object prop, memoize that transformation in the parent;
  recreating the prop on each render invalidates the child's memoized work.
  `React.memo` on the child alone does not stabilize a newly created prop.
- Lazy-load genuinely large route or editor bundles when startup cost warrants
  it.
- Avoid rendering unbounded lists; paginate or virtualize once data size can
  affect responsiveness.
- Give images dimensions or aspect ratios to prevent layout shift.
- Clean up timers, listeners, object URLs, subscriptions, observers, and browser
  locks.

## Security and privacy

- Treat all browser input and persisted browser storage as untrusted.
- Never put credentials, private keys, or server secrets in source code or
  client-exposed environment variables.
- Prefer secure, HTTP-only cookies for browser sessions when the backend
  supports them.
- Encode URL segments and validate redirects.
- Do not render untrusted HTML. If a product requirement needs HTML, sanitize
  it with a reviewed boundary before using `dangerouslySetInnerHTML`.
- Do not log authentication tokens, personal content, or entire API payloads.
- Revoke object URLs and clear sensitive temporary state when finished.

## Tests

Carrot's current web app does not yet include a browser test stack, so this
section is the recommended baseline for new projects rather than a description
of existing coverage.

Use Vitest and React Testing Library for unit/component tests and Playwright for
a small number of critical browser flows.

Test behavior, not implementation details:

- pure parsers, builders, formatters, reducers, and sort/filter helpers;
- loading, empty, error, success, and permission UI;
- form validation and keyboard submission;
- duplicate/rapid actions, pending guards, optimistic rollback, and stale
  responses;
- query invalidation or cache updates after mutations;
- URL parsing, canonicalization, refresh, and back/forward behavior;
- accessible names and keyboard interaction;
- at least one narrow and one wide viewport for layout-critical flows.

Co-locate focused tests as `Name.test.ts(x)` or use a consistent parallel test
directory. Mock the network boundary with request-level handlers rather than
mocking component internals. A bug fix should include a regression test when a
stable automated reproduction is practical.

## Formatting and linting baseline

Use ESLint's flat configuration and make Prettier violations fail lint. The
following reproduces the lightweight `apps/web` baseline:

```js
// eslint.config.js
import js from '@eslint/js'
import prettierConfig from 'eslint-config-prettier'
import prettierPlugin from 'eslint-plugin-prettier'
import reactHooks from 'eslint-plugin-react-hooks'
import reactRefresh from 'eslint-plugin-react-refresh'
import ts from 'typescript-eslint'

export default ts.config(
  { ignores: ['dist', 'coverage', 'node_modules'] },
  js.configs.recommended,
  ...ts.configs.recommended,
  prettierConfig,
  {
    files: ['**/*.{js,jsx,ts,tsx}'],
    plugins: {
      prettier: prettierPlugin,
      'react-hooks': reactHooks,
      'react-refresh': reactRefresh,
    },
    rules: {
      'prettier/prettier': 'error',
      semi: ['error', 'never'],
      'padding-line-between-statements': [
        'error',
        { blankLine: 'always', prev: '*', next: 'return' },
      ],
      ...reactHooks.configs.recommended.rules,
      'react-hooks/exhaustive-deps': 'warn',
      'react-hooks/set-state-in-effect': 'off',
      'react-refresh/only-export-components': [
        'warn',
        { allowConstantExport: true },
      ],
    },
  }
)
```

The `set-state-in-effect` exception permits legitimate synchronization with
browser/external state, but it is not permission to derive render state in an
effect. Review those cases manually.

```json
// .prettierrc
{
  "semi": false,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 80,
  "arrowParens": "always"
}
```

Install the matching development dependencies in the app or shared tooling
package:

```sh
pnpm add -D eslint @eslint/js typescript-eslint \
  eslint-plugin-react-hooks eslint-plugin-react-refresh \
  prettier eslint-config-prettier eslint-plugin-prettier typescript
```

Add consistent scripts:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "typecheck": "tsc --noEmit",
    "lint": "eslint src",
    "lint:fix": "eslint src --fix",
    "format": "prettier --write src",
    "format:check": "prettier --check src",
    "test": "vitest run"
  }
}
```

If the repository contains several TypeScript/React apps, do not copy drifting
configs indefinitely. Put the shared ESLint and TypeScript defaults in a
workspace tooling package, then keep a small per-app config for environment
globals, ignores, and framework-specific rules. Run each app's `lint`,
`typecheck`, `test`, and `build` from root CI.

Useful stricter additions for a new project are:

- type-aware `typescript-eslint` rules once parser project configuration is in
  place;
- `eslint-plugin-jsx-a11y` for browser accessibility checks;
- an import-order plugin if the team wants ordering enforced rather than
  reviewed;
- rules preventing floating promises and unsafe `any` use.

Add stricter rules deliberately and fix the repository before making them CI
errors. Do not normalize existing warnings by ignoring them.

## Vite and environment baseline

Keep `main.tsx` limited to bootstrapping global integrations, importing global
styles/localization, and mounting `App`. Keep `App.tsx` focused on providers,
error boundaries, and routes.

Example same-origin development proxy:

```ts
import react from '@vitejs/plugin-react'
import { defineConfig, loadEnv } from 'vite'

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, process.cwd(), '')

  return {
    plugins: [react()],
    server: {
      host: true,
      port: 5173,
      proxy: {
        '/api': {
          target: env.API_PROXY_TARGET || 'http://localhost:8080',
          changeOrigin: true,
        },
      },
    },
  }
})
```

`API_PROXY_TARGET` is intentionally not exposed to browser code. Reserve the
bundler's public prefix (for example `VITE_`) for values that are safe to ship
to every user.

Commit an `.env.example` containing names and safe placeholders, never real
credentials. Document which variables are build-time browser values and which
are local tooling/server values.

## Change workflow

For each change:

1. Read the nearest repository instructions and the feature's existing code.
2. Identify the data owner, failure states, repeated-action behavior, and
   responsive/accessibility impact before editing.
3. Reuse established primitives and patterns. Do not add a dependency for a
   small behavior the platform or current stack already provides.
4. Keep the diff scoped. Do not reformat or refactor unrelated files.
5. Add or update all supported translations with user-facing strings.
6. Add focused tests for new logic and regressions where practical.
7. Run formatting, lint, type checking, tests, and a production build for the
   affected workspace.
8. Review the diff for debug logging, dead code, unsafe assertions, missing
   cleanup, unhandled errors, secrets, and unrelated edits.
9. Report what changed, what was verified, and any remaining risk.

## Definition of done

A TypeScript/React change is complete when all applicable checks below are true:

- [ ] The behavior matches the requirement, including loading, empty, error,
      success, and permission states.
- [ ] Rapid/repeated actions cannot create duplicate or conflicting work, and
      the server operation is safe to retry where necessary.
- [ ] State has one clear owner; derived values are not duplicated.
- [ ] Public inputs (API data, storage, URL, files, messages) are validated or
      safely narrowed.
- [ ] Components and hooks are focused, clearly named, and free of unrelated
      responsibilities.
- [ ] Effects clean up resources and cannot apply stale results.
- [ ] Interactive UI works with keyboard and assistive technology.
- [ ] Narrow and wide layouts handle long and translated content.
- [ ] All supported locale files contain new user-facing strings.
- [ ] Errors are visible or intentionally reported; no unexpected failure is
      silently swallowed.
- [ ] No secrets, personal data, temporary logs, or dead code were added.
- [ ] Formatting, lint, type checking, tests, and production build pass for the
      affected app/package.
- [ ] Documentation and `.env.example` reflect new setup or configuration.

When a rule needs an exception, keep the exception narrow and leave a comment
that explains the constraint and the invariant preserving correctness. The
goal is consistent reasoning, not mechanical uniformity.

## Styling rules

- Use Tailwind CSS exclusively.
- Use theme tokens instead of arbitrary values.
- Do not use inline styles.
- Do not create new CSS files unless Tailwind cannot express the requirement.
- Extract repeated UI into components.
- Use CVA for components with multiple variants.
- Reuse components from `components/ui`.
- Support mobile layouts and dark mode.
- Do not introduce a new component library without approval.
