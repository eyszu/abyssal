# Abyssal — User Guide by Deepseek

**Version 0.1.0** · Template-first UI with fine-grained signals.

Abyssal is a small (~1 kLOC) reactive UI library. You write normal HTML with a few `a-*` attributes, wire it to `signal()`s in JavaScript, and Abyssal keeps the DOM in sync — surgically, per binding, with no virtual DOM.

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Signals](#signals)
3. [Computed Values](#computed-values)
4. [Effects](#effects)
5. [Batching & Untracking](#batching--untracking)
6. [Reactive Stores](#reactive-stores)
7. [Async Resources](#async-resources)
8. [Components](#components)
9. [Directives Reference](#directives-reference)
10. [Expressions in Templates](#expressions-in-templates)
11. [Lifecycle Hooks](#lifecycle-hooks)
12. [Custom Directives](#custom-directives)
13. [Debug Mode](#debug-mode)
14. [Common Pitfalls](#common-pitfalls)

---

## Getting Started

The smallest possible app:

```html
<div id="app">
  <button @click="count.set(count() + 1)">Clicked {{ count() }} times</button>
</div>

<script type="module">
  import { mount, signal } from './abyssal.js';

  mount('#app', () => ({
    count: signal(0, { name: 'count' }),
  }));
</script>
```

That's it — click the button, the text updates.

### Key concepts

| Concept | What it is |
|---|---|
| **Signal** | A reactive value. Read it as `s()`, write it with `s.set(v)`. |
| **Computed** | A signal derived from other signals. Cached, lazy, auto-tracking. |
| **Effect** | A function that re-runs whenever the signals it reads change. Bindings in templates are effects. |
| **Store** | A deep reactive `Proxy` — nested object/array access is tracked per-key. |
| **Scope** | The bag of values (signals, functions, refs) available in a template. |
| **Component** | A custom element (`x-thing`) with a `setup()` and a `template`. |

---

## Signals

A **signal** is the atomic unit of reactivity. Create one with `signal(initial, options)`:

```js
import { signal } from './abyssal.js';

const count = signal(0);
const user  = signal({ name: 'Ada' });
const tags  = signal(['a', 'b']);
```

### Reading & writing

```js
count()             // → 0  (reading inside an effect/computed tracks it)
count.peek()        // → 0  (reads WITHOUT tracking — use in event handlers)
count.set(5)        // → 5  (writes notify subscribers)
count.update(n => n + 1)   // sugar for count.set(count.peek() + 1)
count.toJSON()      // → 5 (for JSON.stringify)
```

> **Tip:** Always use `.peek()` when you need a signal's current value *outside* of a reactive context (inside event handlers, plain functions, etc.). Reading `count()` also works, but inside an effect it would create an unwanted dependency.

### Options

```js
signal(0, {
  name: 'count',                         // shows up in debug logs & graphs
  equals: (a, b) => a === b,             // custom equality (default: Object.is)
  // equals: false,                      // → every .set() notifies, even if equal
});
```

### Ways to use a signal

| Where | Syntax |
|---|---|
| Template expression | `{{ count() }}` |
| Assignment (`a-model`, `a-on`) | `count = 5` (auto-unwrapped) |
| Inside `computed` / `effect` | `count()` |
| Inside `store` cell | read the property |
| Passing to a component prop | `:value="count()"` |

> **Automatic unwrapping:** Anywhere inside `with(scope)` (which is every template expression), a *direct reference* to a signal (e.g. `count` in `a-on:click="count.set(1)"`) is **not** auto-unwrapped — you must call it: `count.set(1)`. But `{{ count() }}` works because `{{ }}` interpolations are value expressions.
> Actually, Abyssal *does* auto-unwrap signals in plain variable reads inside `a-on`/`a-model` scopes via the Proxy's `get` trap. So `a-on:click="count = 5"` and `a-on:click="count.set(5)"` both work.

### `isSignal()`

```js
import { isSignal } from './abyssal.js';

isSignal(count)      // true
isSignal(computed)   // true
isSignal(42)         // false
```

---

## Computed Values

A **computed** derives a value from other reactive sources. It's lazy and cached — it only re-runs when a dependency changes *and* someone reads it.

```js
import { signal, computed } from './abyssal.js';

const price = signal(10);
const qty   = signal(3);

const total = computed(() => price() * qty());
const label = computed(() => `$${total().toFixed(2)}`);
```

Read it just like a signal:

```js
total()              // 30
total.peek()         // 30 without tracking
price.set(20)        // next read of total() re-computes → 60
```

### Rules

- **Computeds must be pure.** No `.set()` inside a computed. Abyssal warns you in debug mode if you try.
- **Circular dependencies throw** a clear error at read time.
- **Computed signals can be created inside `setup()`** and they're automatically disposed with the owning root/component.

### When to use `computed` vs `effect`

- Use **`computed`** when you need a *value* derived from other signals (formatting, filtering, summation).
- Use **`effect`** when you need a *side effect* (log, fetch, imperative DOM, subscribe to a store).

---

## Effects

An **effect** is a function that runs immediately and re-runs whenever any signal it read during its previous run changes.

```js
import { signal, effect } from './abyssal.js';

const count = signal(0);

const stop = effect(() => {
  console.log('count is', count());
});
// logs "count is 0"

count.set(1);          // logs "count is 1"
count.set(2);          // logs "count is 2"

stop();                // stops the effect, no more logs
```

### Options

```js
effect(fn, 'my-effect')                    // named (shows in debug logs)
effect(fn, { name: 'my-effect' })          // object form
const stop = effect(fn);                   // returns a disposer
```

### Auto-cleanup

Effects created inside a component's `setup()`, an `a-if` block, an `a-for` row, or a `createRoot` are automatically disposed when their owner is disposed.

### `watch()`

A convenience wrapper for "run `cb` whenever `source()` changes":

```js
import { signal, watch } from './abyssal.js';

const count = signal(0);

watch(count, (next, prev) => {
  console.log(`${prev} → ${next}`);
});

count.set(1);   // "0 → 1"
count.set(2);   // "1 → 2"
```

`watch(source, cb, { immediate: true })` fires immediately on first run.

### `onCleanup()`

Register a cleanup function for the current owner (effect, component, root):

```js
effect(() => {
  const id = setInterval(() => console.log('tick'), 1000);
  onCleanup(() => clearInterval(id));
});
```

Inside an effect, cleanup runs **before** the next re-run and once on disposal.

---

## Batching & Untracking

### `batch(fn)`

Defer all effect notifications until `fn` completes. Ideal for multi-signal writes:

```js
import { signal, batch } from './abyssal.js';

const x = signal(0);
const y = signal(0);

batch(() => {
  x.set(10);
  y.set(20);
}); // subscribers run once, not twice
```

Templates and directives already batch for you. You only need `batch()` in imperative code.

### `untrack(fn)`

Run `fn` without registering dependencies on the calling effect:

```js
const name = signal('Ada');
const age  = signal(36);

effect(() => {
  console.log(name());              // dependency
  const a = untrack(() => age());   // no dependency — won't re-run when age changes
});
```

### `createRoot(fn)`

Start a fresh owner scope whose lifetime you control:

```js
const root = createRoot((dispose) => {
  const s = signal(0);
  effect(() => console.log(s()));
  s.set(1);                          // "1"
  dispose();                        // tears down the effect
});
```

`mount()` and `component()` use `createRoot` internally.

---

## Reactive Stores

For deep objects and arrays, wrap them with `store()`. Reads are tracked per key (and per iteration), writes notify per key.

```js
import { store } from './abyssal.js';

const todos = store([
  { text: 'Write guide', done: false },
  { text: 'Ship it', done: false },
]);

// Reads
todos[0].text              // tracked
todos.length               // tracked

// Writes — reactive
todos[0].done = true;      // re-renders anything reading todos[0].done
todos.push({ text: 'New', done: false });   // reactive push
todos[1].text = 'Updated'; // reactive
```

### In a template

```html
<ul>
  <li a-for="t in todos" a-key="t.text">
    <input type="checkbox" a-model="t.done">
    <span a-text="t.text"></span>
  </li>
</ul>
<button @click="todos.push({ text: 'New', done: false })">Add</button>
```

### Store options

```js
store(initial, { name: 'todos' });   // name appears in debug logs
```

### What's tracked?

| Operation | Tracked keys |
|---|---|
| `obj.foo` | `foo` |
| `'foo' in obj` | `foo` |
| `Object.keys(obj)` | `ITER` |
| `for (const k in obj)` | `ITER` |
| `arr[0]` | `0` |
| `arr.length` | `length`, `ITER` |
| `arr.push(x)` | `length`, `ITER`, new index |

### Tips

- **Replace the whole object** only when needed: `store.set` isn't available on a store proxy. Create a new store or mutate in place.
- For *replaceable* single values, use a `signal`. For *mutating* trees, use a `store`.

---

## Async Resources

`resource(fetcher)` wraps a promise into signals: `data`, `loading`, `error`, plus `refetch`, `mutate`, and `stop`.

It works with **any** promise source — `fetch`, `axios`, your own client:

```js
import { resource } from './abyssal.js';

const user = resource(
  ({ signal }) => fetch('/api/user/1', { signal }).then(r => r.json()),
  { name: 'user', initial: null }
);

user.loading   // boolean
user.data      // current value
user.error     // Error | undefined
user.refetch() // re-fetch
user.mutate(x) // optimistically set data
user.stop()    // stop reacting / dispose
```

### In a template

```html
<div a-if="user.loading()">Loading…</div>
<div a-if="user.error()">Error: {{ user.error().message }}</div>
<div a-if="user.data()">{{ user.data().name }}</div>
```

### Re-fetching when inputs change

A `resource` becomes reactive if you call it inside an effect... but usually you want the *fetcher* to read reactive inputs:

```js
const userId = signal(1);

const user = resource(
  ({ signal }) => fetch(`/api/user/${userId()}`, { signal }).then(r => r.json())
);
```

Changing `userId` alone **won't** trigger a re-fetch — call `user.refetch()` after setting it, or wrap in an effect:

```js
effect(() => {
  userId();          // dependency
  user.refetch();
});
```

The `AbortController` signal passed to the fetcher is automatically aborted for stale requests.

---

## Components

Components are custom-element style: a tag with a hyphen, a `setup()`, and a `template`. They are **not** web components — no shadow DOM, no `customElements.define`.

### Register

```js
import { component, signal } from './abyssal.js';

component('x-counter', {
  props: {
    start: { default: 0 },
    label: { default: 'Count' },
  },
  setup(props, ctx) {
    const count = signal(props.start());
    return {
      count,
      inc: () => count.set(count() + 1),
    };
  },
  template: `
    <div>
      <button @click="inc()">{{ label() }}: {{ count() }}</button>
    </div>
  `,
});
```

### Use

```html
<x-counter start="10" label="Clicks"></x-counter>
<x-counter :start="parentCount()" label="Bound"></x-counter>
```

### Props

Declared as either an object (with `default`) or an array of names:

```js
component('x-btn', {
  props: ['variant', 'disabled'],        // no defaults
  // OR
  props: { variant: { default: 'primary' }, disabled: { default: false } },
});
```

Inside `setup`, each prop is a **read-only signal**:

```js
setup(props) {
  const variant = props.variant;      // computed-ish signal
  return { variant };                 // expose to template
}
```

Template reads `props` automatically because they're merged into scope.

### Binding props

| Syntax | Meaning |
|---|---|
| `start="10"` | Literal `"10"` (string) |
| `:start="value()"` or `a-bind:start="value()"` | Expression, evaluated in the parent scope |
| `start="{{ parentValue }}"` | Interpolated string |

### Slots

Any content inside `<x-thing>…</x-thing>` is compiled in the **parent** scope, then projected into the component template at `<slot>` (or `<slot name="x">`):

```html
<x-card>
  <h2 slot="title">Hello</h2>
  <p>Body content</p>
</x-card>
```

```js
component('x-card', {
  template: `
    <div class="card">
      <header><slot name="title">Default title</slot></header>
      <main><slot></slot></main>
    </div>
  `,
});
```

### Emitting events

```js
setup(props, ctx) {
  return {
    save() {
      ctx.emit('save', { ok: true });    // CustomEvent on host, detail = payload
    },
  };
}
```

```html
<x-form @save="onSave($event)"></x-form>
```

Inside `a-on`, `$event` is the `event.detail` for component-emitted events (Abyssal flags them with `__abyssal`), and the actual `Event` for DOM events.

### Component context (`ctx`)

| Field | Description |
|---|---|
| `el` | The host element |
| `props` | The props object (signals) |
| `name` | Tag name |
| `emit(name, detail)` | Dispatch a custom event |
| `onMount(fn)` | Run after the template mounts |
| `onCleanup(fn)` | Run on dispose |

### Template from `<template>`

```js
component('x-heavy', {
  template: '#x-heavy-tpl',   // selector
  setup() { /* … */ },
});
```

```html
<template id="x-heavy-tpl">
  <p>...</p>
</template>
```

### How mounting works

1. Children of the host element are **removed and compiled in the parent scope** first (so props/slots are evaluated against the parent's signals).
2. Props are set up as signals/computeds.
3. `setup()` runs under a new owner — anything it registers is auto-disposed.
4. The template is compiled in the component's own scope.
5. `onMount` callbacks run in a microtask.

---

## Directives Reference

All directives begin with `a-`. `@event` is shorthand for `a-on:event` and `:prop` is shorthand for `a-bind:prop`.

### Content

| Directive | Description | Example |
|---|---|---|
| `a-text` | Sets `textContent`. | `a-text="msg()"` |
| `a-html` | Sets `innerHTML` (no sanitization — trust your data). | `a-html="rawHtml()"` |

### Visibility

| Directive | Description | Example |
|---|---|---|
| `a-show` | Toggles `display: none`. Element stays in DOM. | `a-show="visible()"` |
| `a-if` | Conditionally mounts/remounts the subtree. **Removes** nodes when false. | `a-if="ready()"` |

```html
<div a-if="loggedIn()">Welcome back!</div>
<div a-show="hovered()">Tooltip</div>
```

### Classes & styles

```html
<div a-class="'active'" [class.bg-red]="hasError()"></div>
```

```js
// Actually, use:
```

```html
<div a-class="{ active: selected(), disabled: !enabled() }"></div>
<div a-class="['always', 'sometimes']"></div>
<div a-bind:class="{ active: selected() }"></div>
```

Style object or string:

```html
<div a-style="{ color: 'red', fontSize: size() + 'px' }"></div>
<div a-bind:style="{ opacity: visible() ? 1 : 0 }"></div>
```

### Attributes

```html
<a a-bind:href="'/user/' + id()">Profile</a>
<img :src="avatarUrl()" :alt="name()">
```

Boolean properties like `checked`, `disabled`, `selected`, `indeterminate`, `hidden` are set as **properties** for reliability.

### Events

```html
<button a-on:click="save()">Save</button>
<button @click="save()">Save</button>
```

**Modifiers** (`.mod`):

| Modifier | Effect |
|---|---|
| `.prevent` | `event.preventDefault()` |
| `.stop` | `event.stopPropagation()` |
| `.self` | Only fires if `event.target === el` |
| `.once` | `{ once: true }` |
| `.enter`, `.esc`, `.space`, `.up`, `.down`, `.left`, `.right`, `.tab` | Key filter |

```html
<form @submit.prevent="save()">
  <input @keydown.enter="submit()" @keydown.esc="cancel()">
  <div @click.self="close()">…</div>
</form>
```

Inside the handler, `$event` is available:

```html
<input @input="query.set($event.target.value)">
```

### Two-way binding

```html
<input a-model="name">
<input type="checkbox" a-model="enabled">
<select a-model="color">...</select>
<textarea a-model="bio"></textarea>
```

`a-model` handles:

- Text inputs: `input` event (or `change` with `.lazy`).
- `checkbox` / `radio`: `change`.
- `select` / `textarea`: `change`.
- `type=number` and `type=range` (or `.number`): coerces to `Number`.
- Writing to a signal, `obj.prop`, or a `store` cell.

**Modifiers:** `.lazy`, `.number`.

### Iteration

```html
<ul>
  <li a-for="item in items" a-key="item.id">
    {{ item.name }} — {{ $index }}
  </li>
</ul>
```

Signature: `a-for="item in list"` or `a-for="(item, index) in list"`.

- `list` can be an array, any iterable, a number, or a signal returning one of those.
- `a-key` (recommended for anything non-trivial) keeps row instances stable across reorders.
- `$index` is always available inside the row.
- Rows re-evaluate `item` and `index` as **signals** if the array changes.

> **Without `a-key`**, rows are matched by index. That's fine for static lists but causes wrong state to "stick" to rows on reorder/insert.

### References

```html
<input a-ref="emailInput">
<button @click="emailInput.focus()">Focus</button>
```

`a-ref="name"` puts the element into the current scope as `name`.

### Cloak & ignore

- `a-cloak` — removed once the element is compiled (use it with CSS `[a-cloak] { display: none }` to prevent FOUC).
- `a-ignore` — skip compilation of this subtree (useful for elements that contain `{{ }}` you don't want parsed, e.g. server-rendered content).

### Slots

`<slot>` and `<slot name="...">` placeholders are replaced by projected content during component mount.

---

## Expressions in Templates

All expressions are compiled with `new Function('$s', '$event', 'with($s){…}')`. That means **any JavaScript expression works** — function calls, ternaries, arithmetic, array methods, etc.

```html
<p>{{ items.filter(i => i.done).length }} done</p>
<p>{{ greeting.toUpperCase() }}</p>
<button @click="count.set(count.peek() + 1)">+1</button>
<button @click="list.push({ id: nextId++, text: 'x' })">Add</button>
```

### Interpolation `{{ }}`

`{{ expr }}` is a *value expression*: Abyssal reads it, formats the result, and replaces `textContent`. Multiple interpolations in one text node are supported:

```html
<p>Hello, {{ firstName() }} {{ lastName() }}!</p>
```

Everything else (attributes, events) uses `a-*` directives.

### `with(scope)` unwrapping

Inside expressions, any **signal** in the scope can be read *either* by name (auto-called) or by `.set()`:

- `count` → auto-called → current value (returned from the Proxy `get` trap).
- `count.set(5)` → setter access, works normally.
- `count.peek()` → works normally.

Plain functions are *not* auto-called (`inc()` needs parentheses).

### `$event`

Only available in `a-on` handlers. For component-emitted custom events (`ctx.emit(...)`), `$event` is the `detail` payload; for DOM events, it's the actual event.

```html
<x-search @search="onSearch($event)"></x-search>
<!-- onSearch receives { query: '...' } if x-search emits with a payload -->
```

---

## Lifecycle Hooks

| Hook | Where you can call it | Runs |
|---|---|---|
| `onMount(fn)` | component `setup`, `mount()` setup | After template is mounted (microtask). Return value may be a cleanup. |
| `onCleanup(fn)` | anywhere inside an owner | On owner disposal, or before effect re-run |
| `effect(fn)` | anywhere | Immediately, and on signal changes |
| `watch(src, cb)` | anywhere | On source changes |

### `onMount` inside a component

```js
component('x-chart', {
  setup(props, ctx) {
    let el = null;
    ctx.onMount(() => {
      // DOM exists now
      el = ctx.el.querySelector('canvas');
      return () => el.removeEventListener('resize', onResize);  // cleanup
    });
  },
});
```

---

## Custom Directives

Register a directive once:

```js
import { directive } from './abyssal.js';

directive('focus', ({ el, effect }) => {
  effect(() => el.focus());
});
```

Use it:

```html
<input a-focus>
<input a-focus="shouldFocus()">
```

### Directive callback arguments

```ts
directive(name, (api) => {
  api.el           // the element
  api.expr         // raw attribute value string
  api.arg          // for a-foo:bar → 'bar'
  api.mods         // for a-foo.a.b → ['a', 'b']
  api.scope        // the template's reactive scope proxy
  api.get()        // eval the expression → current value (tracked)
  api.effect(fn)   // create a reactive effect tied to this element
  api.onCleanup(fn)
});
```

Example — a `a-tooltip` directive:

```js
directive('tooltip', ({ el, expr, get, effect, onCleanup }) => {
  const tip = document.createElement('div');
  tip.className = 'tooltip';
  effect(() => { tip.textContent = get(); });
  el.appendChild(tip);
  onCleanup(() => tip.remove());
});
```

---

## Debug Mode

Enable it programmatically or via URL/storage:

```js
import { Abyssal } from './abyssal.js';
Abyssal.debug(true);
```

Or:

- Append `?abyssal-debug` to the page URL, or
- `localStorage.setItem('abyssal-debug', '1')` then reload.

### What you get

- **Color-coded console output** for signal writes (`⟳`), effect runs (`↻`), model updates, emits, events.
- **Cyan flash** on elements that update, so you can *see* what's reactive.
- **Warnings** for common mistakes:
  - Writing signals inside a computed.
  - Referencing undefined variables in templates (with an "Available:" list).
  - Assigning to undeclared scope variables.
  - Bare references in events (`@click="save"` where you meant `save()`).
  - Unkeyed `a-for` loops.
  - Duplicate `a-key` values.
  - Unknown component tags & directives.
- **`window.$abyssal`** with:
  - `$abyssal.graph()` — console table of every live signal/computed/effect with subscriber & dependency counts. Dead refs are pruned.
  - `$abyssal.inspect(el)` — for the given element (or nearest bound ancestor), shows the plain-value snapshot of its scope and its bindings.
  - `$abyssal.history` — last 500 write/effect/event events.
- **`$0.__abyssal.state`** — snapshot of scope values for the inspected element in DevTools.

Example session:

```js
$abyssal.graph()
// ┌─────────┬──────────────┬──────────┬─────────────┬──────────────┬──────┐
// │ (idx)   │ kind         │ name     │ subscribers │ dependencies │ runs │
// ├─────────┼──────────────┼──────────┼─────────────┼──────────────┼──────┤
// │ 0       │ signal       │ count    │ 2           │              │      │
// │ 1       │ computed     │ double   │ 1           │ 1            │ 3    │
// │ 2       │ effect       │ watch    │             │ 1            │ 4    │
// └─────────┴──────────────┴──────────┴─────────────┴──────────────┴──────┘
```

> **Turn it off in production.** Debug mode is verbose and slightly slower.

### Global error handler

```js
Abyssal.onError((err, info) => {
  // info: { el?, dir?, expr? }
  myLogger.captureException(err, info);
});
```

When set, `Abyssal` calls this instead of `console.error` for template, effect, and setup errors.

---

## Common Pitfalls

### Reading a signal instead of `.peek()` inside an effect

```js
// ❌ re-runs every time count changes — maybe unintended
effect(() => {
  const initial = count();       // dependency
  doSomethingOneTime(count());
});

// ✅ read without tracking
effect(() => {
  doSomethingOneTime(count.peek());
});
```

### Writing a signal inside a computed

```js
// ❌ throws a warning in debug and can loop
const bad = computed(() => { other.set(foo()); return foo(); });

// ✅ use effect for side effects
effect(() => other.set(foo()));
```

### Effect writes a signal it reads

```js
// ❌ may loop; Abyssal throws after 1000 passes with a clear message
effect(() => { count.set(count() + 1); });

// ✅ derive with computed, or write elsewhere
const next = computed(() => count() + 1);
```

### Missing `a-key` in `a-for` on dynamic lists

```html
<!-- ❌ insert at top → wrong input values stick to wrong rows -->
<li a-for="t in todos">{{ t.text }} <input a-model="t.text"></li>

<!-- ✅ -->
<li a-for="t in todos" a-key="t.id">…</li>
```

### Reassigning a plain local variable

```js
mount('#app', () => {
  let name = 'Ada';           // plain, not reactive
  return { name };
});
// Later: `name = 'Grace'` won't update the view.
```

Use `signal('Ada')` and return it.

### Not unwrapping signals in props

```html
<!-- ❌ passes a function into the child -->
<x-thing :value="count"></x-thing>

<!-- ✅ passes the value -->
<x-thing :value="count()"></x-thing>
```

### Circular computed

```js
const a = computed(() => b());
const b = computed(() => a());   // throws "Circular dependency in computed"
```

### Component names need hyphens

```js
component('button', …)     // ❌ throws
component('x-button', …)   // ✅
```

The hyphen rule prevents clashes with native HTML tags.

### `a-if` vs `a-show` performance

- `a-if` **destroys and re-creates** the subtree each toggle — cheap for small subtrees, expensive for huge ones.
- `a-show` just toggles `display` — cheap to toggle, but the subtree stays alive and reactive.

Choose based on toggle frequency × subtree cost.

---

## API Cheat Sheet

```js
import Abyssal, {
  // core
  signal, computed, effect, watch, batch, untrack,
  createRoot, onCleanup, onMount,
  // state containers
  store, resource, isSignal,
  // app & components
  mount, component, directive,
  // debug
  debug,
} from './abyssal.js';
```

| Export | Signature | Notes |
|---|---|---|
| `signal` | `(initial, { name?, equals? })` | Returns callable signal with `.peek()`, `.set()`, `.update()`, `.toJSON()` |
| `computed` | `(fn, { name? })` | Lazy, cached, must be pure |
| `effect` | `(fn, nameOrOpts?)` | Returns dispose fn |
| `watch` | `(source, cb, { name?, immediate? })` | Returns dispose fn |
| `batch` | `(fn)` | Coalesces notifications until fn returns |
| `untrack` | `(fn)` | Prevents dependency tracking |
| `createRoot` | `(fn(dispose))` | Returns root owner |
| `onCleanup` | `(fn)` | Adds cleanup to current owner |
| `onMount` | `(fn)` | Microtask after mount |
| `store` | `(initial, { name? })` | Deep reactive proxy |
| `resource` | `(fetcher({ signal }), { name?, initial? })` | `{ data, loading, error, refetch, mutate, stop }` |
| `isSignal` | `(v)` | `true` for signal/computed |
| `mount` | `(selectorOrEl, setup, { name? })` | Returns `{ el, scope, state, dispose }` |
| `component` | `(tag, def)` | `def = { setup, template, props }` |
| `directive` | `(name, fn)` | Custom directive |
| `debug` | `(on?)` | Toggles debug mode |
| `Abyssal.onError` | `(fn(err, info))` | Global error handler |

---

*Happy building. 🌊*