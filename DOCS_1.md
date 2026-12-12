# Abyssal: User Guide by Claude

Abyssal is a small, template-first UI library with fine-grained signals. You write HTML with directives, keep state in signals, and only the DOM nodes that depend on a changed value are updated. It has no build step and no dependencies: one ES module.

This guide covers Abyssal 0.1.1 (see [Router](#router)). The router is not part of the original file.

- [Quick start](#quick-start)
- [Reactivity](#reactivity): `signal`, `computed`, `effect`, `watch`, `batch`, `untrack`, `store`, `resource`
- [Templates](#templates): interpolation, directives, events, forms, lists
- [Components](#components)
- [Router](#router)
- [Lifecycle and cleanup](#lifecycle-and-cleanup)
- [Custom directives](#custom-directives)
- [Debugging and errors](#debugging-and-errors)
- [Security](#security)
- [Gotchas](#gotchas)
- [API reference](#api-reference)

---

## Quick start

```html
<div id="app" a-cloak>
  <h1>Hello, {{ name }}!</h1>
  <input a-model="name" placeholder="Your name">
  <button @click="count++">Clicked {{ count }} times</button>
  <p a-show="count > 2">You like clicking.</p>
</div>

<style>[a-cloak] { display: none !important; }</style>
<script type="module">
  import { mount, signal } from '/static/abyssal.js'

  mount('#app', () => ({
    name: signal('world'),
    count: signal(0),
  }))
</script>
```

`mount(target, setup)` takes a CSS selector or element. `setup` returns the **scope**: the names the template can use. Anything you want to change over time must be a `signal` (or live in a `store`).

`a-cloak` hides the element until it is compiled; add the CSS rule above so users never see raw `{{ }}`.

`mount` returns `{ el, scope, state, dispose }`. Call `dispose()` to tear everything down.

---

## Reactivity

### signal

```js
const count = signal(0)
count()            // read (and track, inside an effect or computed)
count.peek()       // read without tracking
count.set(5)       // write
count.update(n => n + 1)
```

A write only notifies subscribers if the value changed (`Object.is`). Options:

```js
signal(0, { name: 'count' })              // label shown in debug output
signal(obj, { equals: false })            // always notify, even for the same value
signal(a, { equals: (x, y) => x.id === y.id })
```

Signals hold values; if you put an object or array in a signal and mutate it in place, nothing updates. Use `store` for that, or `set` a new value.

### computed

A cached value derived from other signals. It recomputes lazily when a dependency changes.

```js
const first = signal('Ada'), last = signal('Lovelace')
const full = computed(() => `${first()} ${last()}`)
full()             // "Ada Lovelace"
```

Computeds must be pure. Writing a signal inside one logs a warning in debug mode. Circular dependencies throw.

### effect

Runs now, then again whenever a signal it read changes. Returns a function that stops it.

```js
const stop = effect(() => {
  document.title = `(${count()}) My app`
})
stop()
```

Effects are batched and run in order. An effect that writes a signal it also reads causes an infinite loop; Abyssal stops after 1000 passes and reports which effects were pending.

Cleanup: anything registered with `onCleanup()` inside an effect runs before the next run and when the effect is disposed.

```js
effect(() => {
  const id = setInterval(tick, interval())
  onCleanup(() => clearInterval(id))
})
```

### watch

Like `effect`, but you name the source and get `(value, previous)`. It does not run on creation unless you ask.

```js
watch(() => query(), (value, prev) => search(value))
watch(count, (v) => console.log(v), { immediate: true })
```

The callback is untracked, so reading signals inside it does not add dependencies.

### batch and untrack

```js
batch(() => { a.set(1); b.set(2) })   // effects run once, after the block
untrack(() => other())                // read without subscribing
```

Event handlers in templates are already batched.

### store

A deep reactive object or array. Reads are tracked per key; writes notify only the readers of that key.

```js
const todos = store([{ id: 1, text: 'Write docs', done: false }])

todos.push({ id: 2, text: 'Ship', done: false })   // list updates
todos[0].done = true                                // only that row's bindings update
todos.splice(1, 1)
```

Use a store for lists, forms and records you mutate in place. Replace a whole array's contents with `list.splice(0, list.length, ...items)`. A store is a Proxy: don't compare it with `===` to the raw object you passed in.

### resource

Wraps any promise-returning function (fetch, axios, your own client).

```js
const user = resource(({ signal }) => fetch(`/api/users/${id()}`, { signal }).then(r => r.json()))

user.data       // last result (reactive)
user.loading    // true while a request is in flight
user.error      // last error, or undefined
user.refetch()  // run again
user.mutate(v)  // set data by hand
user.stop()     // stop watching dependencies
```

The fetcher runs inside an effect, so signals it reads **synchronously** become dependencies and re-run it. Stale responses are ignored and the previous request is aborted through the `AbortSignal`.

Expose it in a scope like this, since the getters are reactive only when read inside a template:

```js
mount('#app', () => ({ user }))   // template: {{ user.loading ? '…' : user.data.name }}
```

---

## Templates

### Interpolation

```html
<p>Hello, {{ user.name }}. You have {{ items.length }} items.</p>
<a href="/u/{{ user.id }}">Profile</a>
```

`{{ }}` works in text and in plain attributes. Text is inserted as a text node, so it is HTML-safe. Objects are shown as JSON; `null` and `undefined` as empty text.

Inside `{{ }}` and directive values you write normal JavaScript expressions. Signals in scope are **unwrapped automatically**: write `count`, not `count()`.

Reading a property of `undefined` (for example `user.name` before `user` loads) gives an empty result instead of an error. Debug mode tells you when that happened.

### Directives

| Directive | What it does |
|---|---|
| `a-text="expr"` | Set `textContent` |
| `a-html="expr"` | Set `innerHTML`. **Unsafe with user data.** |
| `a-show="expr"` | Toggle `display: none` |
| `a-if="expr"` | Add or remove the element |
| `a-for="item in items"` | Repeat the element |
| `a-class="expr"` or `:class="expr"` | Classes from a string, array or `{ name: bool }` object |
| `a-style="expr"` or `:style="expr"` | Styles from an object (`{ color: 'red', '--x': 1 }`) |
| `:attr="expr"` (or `a-bind:attr`) | Set an attribute or property. `false`, `null` and `undefined` remove it; `true` sets it empty |
| `@event="statement"` (or `a-on:event`) | Event handler |
| `a-model="name"` | Two-way binding for form fields |
| `a-ref="name"` | Put the element into scope as `name` |
| `a-key="expr"` | Row identity for `a-for` |
| `a-cloak` | Hidden until compiled (needs the CSS rule) |
| `a-ignore` | Abyssal skips this element and its children |

`a-if` removes the element and disposes everything inside it, so effects and listeners do not leak. `a-show` keeps the element and only hides it.

`value`, `checked`, `selected`, `disabled`, `indeterminate` and `hidden` are set as DOM properties, which is what you want for `:disabled="busy"`.

```html
<button :disabled="busy || !text.trim()" :class="{ primary: ok, loading: busy }">Save</button>
<img :src="user.avatar" a-if="user.avatar" alt="">
```

### Events

```html
<button @click="count++">+1</button>
<button @click="save($event)">Save</button>
<form @submit.prevent="login()">…</form>
<input @keydown.enter="add()" @keydown.esc="cancel()">
```

Modifiers: `.prevent`, `.stop`, `.self` (only when the target is the element itself), `.once`, and the keys `.enter .esc .space .up .down .left .right .tab`.

The value is a statement. `$event` is the DOM event. For events emitted by a component (see below), `$event` is the emitted detail instead. Use `save()` with parentheses: `@click="save"` does nothing and debug mode will tell you.

Assigning to a scope name inside a handler works for signals: `@click="open = !open"` calls `open.set(...)`.

### Forms: a-model

```html
<input a-model="email">
<input type="number" a-model="age">          <!-- number, or null when empty -->
<input a-model.number="qty">                 <!-- force number -->
<input a-model.lazy="name">                  <!-- update on change, not on every keystroke -->
<input type="checkbox" a-model="agree">      <!-- boolean -->
<input type="radio" value="a" a-model="pick">
<select a-model="audience"><option value="friends">Friends</option></select>
<textarea a-model="bio"></textarea>
```

`a-model` needs a signal (or store property). File inputs are not supported by `a-model`; use `@change`:

```html
<input type="file" @change="pick($event)">
```
```js
pick(e) { file.set(e.target.files[0] || null) }
```

### Lists: a-for

```html
<li a-for="todo in todos" a-key="todo.id">{{ todo.text }}</li>
<li a-for="(todo, i) in todos" a-key="todo.id">{{ i + 1 }}. {{ todo.text }}</li>
<span a-for="n in 5">{{ n }}</span>        <!-- numbers loop 0..4 -->
```

**Always add `a-key`** when rows can be added, removed or reordered, or hold state (inputs, components). Without it rows are matched by position. Keys must be unique.

If you put `a-if` on the same element as `a-for`, the condition is checked per row.

Inside a row, `todo` is the current item and `$index` is its index.

---

## Components

```js
import { component, signal } from '/static/abyssal.js'

component('x-counter', {
  props: ['start', 'step'],
  template: `
    <button @click="inc()">{{ n }}</button>
  `,
  setup(props, ctx) {
    const n = signal(Number(props.start()) || 0)
    return { n, inc: () => n.update(v => v + (Number(props.step()) || 1)) }
  },
})
```

```html
<x-counter start="10" step="5"></x-counter>
```

- The tag name **must contain a hyphen**.
- Register components **before** `mount()`.
- Component names are lowercase. The element becomes the host; its template goes inside it. Style the host with CSS (`x-counter { display: block }`), since unknown elements are `inline` by default.
- A component has its **own scope**. It does not see the parent's variables; pass data through props.

### Props

`props` is an array of names, or an object with defaults: `props: { size: { default: 'm' } }`.

Pass props three ways:

```html
<k-avatar :user="post.author" :size="'l'"></k-avatar>   <!-- expression: reactive -->
<k-avatar size="l"></k-avatar>                          <!-- plain string -->
<k-avatar size="{{ s }}"></k-avatar>                    <!-- interpolated: reactive -->
```

Camel-case props use kebab-case attributes: prop `userId` is `:user-id`.

In `setup`, each prop is a **read-only signal**: `props.user()`. In the template it is unwrapped, so use `user`. If you return something from `setup` with the same name as a prop, yours wins.

`setup` runs untracked, once. Read props inside `computed`, `effect` or handlers if you want to follow changes. Props that hold store objects give you the store proxy, so `props.post().liked = true` updates the page for every holder.

### The ctx argument

`ctx` gives you `{ el, props, name, emit, onMount, onCleanup, router }`.

### Events from components

```js
setup(props, ctx) {
  return { remove: () => ctx.emit('deleted', props.post().id) }
}
```
```html
<k-post :post="p" @deleted="drop($event)"></k-post>
```

### Slots

```js
component('x-card', { template: `<div class="card"><slot name="title"></slot><slot></slot></div>` })
```
```html
<x-card><h2 slot="title">Hi</h2><p>Body</p></x-card>
```

Slot content is compiled in the **parent's** scope. Content inside `<slot>` in the template is the fallback.

### Templates by id

`template: '#my-template'` uses the `innerHTML` of `<template id="my-template">` in the page.

---

## Router

```js
import { router, mount, component } from '/static/abyssal.js'

const r = router(
  [
    { path: '/',        component: 'k-feed',    meta: { auth: true }, title: 'Home' },
    { path: '/login',   component: 'k-login',   meta: { guest: true } },
    { path: '/u/:id',   component: 'k-profile', meta: { auth: true } },
    { path: '*',        component: 'k-notfound' },
  ],
  {
    title: (t) => `${t} · My app`,
    guard(to, from) {
      if (to.meta.auth && !signedIn()) return '/login'   // return a path to redirect
    },
  },
)

mount('#app', () => ({}))
```

```html
<nav><a href="/">Home</a> <a href="/u/42">Me</a></nav>
<router-view></router-view>
```

- Call `router(...)` **before** `mount()`, and register page components before that.
- `<router-view>` renders the component of the current route. Put it once in the page.
- Routes are tried in order. `:name` matches one segment, `*` matches the rest (`params['*']`). Trailing slashes are ignored. Put `*` last.
- Plain `<a href>` links to the same origin navigate without a reload. The router leaves alone: modified clicks (Ctrl, Cmd, Shift, Alt), non-left clicks, `target` other than `_self`, `download`, `rel="external"`, other origins, and URLs starting with `/api/`, `/static/` or `/uploads/` (change with `{ external: [...] }`).
- Back and forward work.
- Your server must return the same HTML page for every page URL.

### The router object

```js
r.route()        // signal: { path, fullPath, query, hash, params, meta, component, title }
r.navigate('/x') // push
r.replace('/x')  // replace without adding history
r.back()
r.dispose()
```

Inside a component it is `ctx.router`, so a page can read `ctx.router.route().params.id`.

### Behavior to know

- The view **remounts when the path changes**, not when only the query string changes. So `/u/1` to `/u/2` rebuilds the page, but `/search?q=a` to `/search?q=b` keeps it. A page that depends on the query reads `route().query` inside an `effect`:

  ```js
  effect(() => {
    const q = ctx.router.route().query.q
    // fetch results for q
  })
  ```
- `guard` runs for every navigation, including the first one and back/forward. Redirects are replaced in history. More than 8 redirects in a row throws.
- `title` on a route sets `document.title` (passed through the `title` option if you give one).
- Pages scroll to the top when the path changes via a link or `navigate`.
- A route whose `component` is unknown to the registry shows nothing; debug mode warns.

---

## Lifecycle and cleanup

```js
setup(props, ctx) {
  onMount(() => {                      // after the component is in the DOM
    const t = setInterval(tick, 1000)
    return () => clearInterval(t)      // returned function = cleanup
  })
  onCleanup(() => socket.close())      // runs when the component is removed
}
```

`onMount`, `onCleanup`, `ctx.onMount` and `ctx.onCleanup` all work; the `ctx` versions are bound to that component. Components inside `a-if`, `a-for` or `<router-view>` are disposed when they leave, which also stops their effects and listeners.

Use `createRoot(fn)` to make your own disposable scope outside a component. It returns an owner with `dispose()`.

---

## Custom directives

```js
import { directive } from '/static/abyssal.js'

directive('focus', ({ el, effect, get }) => {
  effect(() => { if (get()) el.focus() })
})
```
```html
<input a-focus="editing">
```

The function receives `{ el, expr, arg, mods, scope, get, effect, onCleanup }`: `get()` evaluates the expression (tracked), `effect(fn)` runs a tracked effect owned by the element, `arg` is the part after `:` (`a-tip:top`) and `mods` are the `.modifiers`.

---

## Debugging and errors

Turn on debug mode by adding `?abyssal-debug` to the URL, setting `localStorage['abyssal-debug'] = '1'`, or calling `Abyssal.debug()`.

You get:
- signal writes in the console (`⟳ name prev → next`) and effect re-runs (`↻`)
- DOM nodes flash cyan when they update
- warnings for common mistakes: unknown names, `@click="save"` without `()`, missing `a-key`, assigning to a non-reactive value, an unregistered `<x-tag>`, writes inside a `computed`
- `$abyssal.graph()` (table of live signals and effects), `$abyssal.inspect(el)`, and `el.__abyssal.state` for any element

Name your signals (`signal(0, { name: 'count' })`) for readable output. Signals returned from `setup` are named automatically (`component.key`).

Errors in expressions, setup, handlers and effects are reported with the directive, the expression and the element: `[Abyssal] a-on:click="save()" on <button>: …`. To send them to your own logger:

```js
Abyssal.onError((err, info) => report(err, info))   // info: { el, dir, expr }
```

---

## Security

- `{{ }}` and `a-text` are safe: they insert text, not HTML.
- `a-html` inserts raw HTML. Never pass it user-supplied data.
- Expressions are compiled with `new Function` and `with`. Your page's Content-Security-Policy must therefore allow `'unsafe-eval'` in `script-src`. Never build template expressions from user input.
- `:href`/`:src` bindings accept any string, including `javascript:` URLs. Validate user-supplied URLs before binding them.

---

## Gotchas

1. **Plain values are not reactive.** `return { count: 0 }` renders `0` but never updates. Use `signal(0)` or a `store`. Debug mode warns.
2. **Do not call signals in templates.** Scope names are unwrapped: `{{ count }}`, `a-if="open"`. Writing `count()` calls the unwrapped number and fails. Inside `setup` and handlers you do call `count()` / `count.set()`.
3. **Handlers need parentheses.** `@click="save()"`.
4. **Mutating a signal's object does nothing.** Use `store`, or `sig.set({ ...sig(), x: 1 })`.
5. **Components do not inherit parent scope.** Pass props.
6. **Components are `display: inline`** until you style them.
7. **Add `a-key`** to lists with state.
8. **Register before mount**, in this order: components, `router(...)`, then `mount(...)`.
9. **Top-level names that exist on `window`** (like `name`, `status`, `history`) can clash with scope names; a name you return from `setup` always wins, but an undeclared one falls back to the global.
10. **Arrays from a store:** change them with `push`, `splice`, `unshift` or index assignment. Reassigning the variable does not update the view.

---

## API reference

```js
import {
  signal, computed, effect, watch, batch, untrack, store, resource, isSignal,
  createRoot, onCleanup, onMount,
  component, directive, mount, router,
  Abyssal,             // all of the above on one object, plus debug() and onError(fn)
} from '/static/abyssal.js'
```

| Function | Signature | Notes |
|---|---|---|
| `signal` | `signal(value, { name?, equals? })` | callable; `.set .update .peek` |
| `computed` | `computed(fn, { name? })` | callable, read-only |
| `effect` | `effect(fn, name?)` | returns a stop function |
| `watch` | `watch(source, cb, { immediate?, name? })` | `cb(value, prev)` |
| `batch` | `batch(fn)` | defers effects until the end |
| `untrack` | `untrack(fn)` | read without subscribing |
| `store` | `store(objectOrArray)` | deep reactive proxy |
| `resource` | `resource(fetcher, { initial?, name? })` | `{ data, loading, error, refetch, mutate, stop }` |
| `isSignal` | `isSignal(v)` | true for signals and computeds |
| `createRoot` | `createRoot(fn)` | returns an owner with `dispose()` |
| `onMount` / `onCleanup` | `(fn)` | see Lifecycle |
| `component` | `component(tag, { props?, template, setup? })` | or `component(tag, setupFn)` |
| `directive` | `directive(name, fn)` | adds `a-name` |
| `mount` | `mount(target, setup, { name? })` | `{ el, scope, state, dispose }` |
| `router` | `router(routes, { guard?, title?, external? })` | see Router |
| `Abyssal.debug` | `debug(on = true)` | toggle debug mode |
| `Abyssal.onError` | `onError(fn)` | global error hook |
