<img width="332" height="452" alt="abyssal" src="https://github.com/user-attachments/assets/79610484-20c4-4bbe-89a2-604d6cad96ee" />

# Abyssal

Front-end javascript framework using signals. No build step, no virtual DOM, one ES module.

```html
<div id="app" a-cloak>
  <input a-model="name">
  <button @click="count++">Clicked {{ count }}</button>
  <p>Hello {{ name }}, double is {{ double }}</p>
</div>
<script type="module">
  import { signal, computed, mount } from './abyssal.js';
  mount('#app', () => {
    const count = signal(0);
    return { name: signal('World'), count, double: computed(() => count() * 2) };
  });
</script>
```

Expressions are plain JS, evaluated against the scope. Signals are **auto-unwrapped** in templates, and assigning to them (`count++`, `a-model`) calls `.set()`. In script code you call them: `count()`, `count.set(1)`, `count.update(n => n + 1)`.

Only the exact text node or attribute that depends on a signal is updated when it changes. There is no digest cycle and no dirty checking.

## Reactivity

| API | Use |
|---|---|
| `signal(v, {name})` | Writable value. `s()` read, `s.set(v)`, `s.update(fn)`, `s.peek()` read without tracking |
| `computed(fn, {name})` | Lazy, cached, auto-tracked derived value |
| `effect(fn)` | Re-runs when its dependencies change. Returns a disposer. `onCleanup` inside works |
| `watch(src, (new, old) => …)` | Effect with old/new values; `{immediate:true}` to fire first run |
| `store(obj)` | Deep reactive object or array (Proxy). Mutate naturally: `s.items.push(x)`, `s.user.name = 'a'` |
| `batch(fn)` | Group writes into one update. Event handlers are batched automatically |
| `untrack(fn)` | Read without subscribing |
| `resource(fetcher)` | Async state: `.data .loading .error .refetch() .mutate()` |
| `createRoot`, `onCleanup`, `onMount` | Ownership and lifecycle |

## Template directives

| | |
|---|---|
| `{{ expr }}` | Text and attribute interpolation: `<a href="/u/{{ id }}">` |
| `a-text`, `a-html` | Set text or innerHTML |
| `a-show` | Toggle `display` |
| `a-if` | Add/remove element (real teardown of its effects) |
| `a-for="item in items"` / `"item, i in items"` / `"n in 5"` | Lists. Add `a-key="item.id"` for keyed reordering that preserves DOM nodes |
| `a-model` | Two-way binding. Modifiers: `.number`, `.lazy`. Works on text, number, checkbox, radio, select, textarea |
| `a-on:evt` or `@evt` | Events. Modifiers: `.prevent .stop .once .self .enter .esc .space .up .down .left .right .tab`. `$event` is available |
| `a-bind:attr` or `:attr` | Dynamic attribute or property. `:class` takes string, array or `{cls: bool}`; `:style` takes an object |
| `a-ref="name"` | Puts the element in scope |
| `a-cloak` | Hidden until compiled (add `[a-cloak]{display:none}`) |
| `a-ignore` | Skip compiling this subtree |

Custom directives:

```js
Abyssal.directive('focus', ({ el, effect, get }) => {
  effect(() => { if (get()) el.focus(); });
});
```

## Components

```js
component('x-counter', {
  props: ['label', 'start'],              // or { label: { default: 'x' } }
  template: `<button @click="n++">{{ label }}: {{ n }}</button><slot></slot>`,
  setup(props, { emit, onMount, onCleanup, el }) {
    const n = signal(Number(props.start()));
    return { n };
  },
});
```

```html
<x-counter label="Stars" :start="initial" @change="log($event)">Slot content</x-counter>
```

- Names need a hyphen, so they can never clash with a native tag.
- `props.x` is a read-only signal, so call it: `props.start()`.
- Template props resolve by name; reading `label` in the template just works.
- `emit('change', detail)` dispatches an event; the parent receives `detail` as `$event`.
- Slot content is compiled in the **parent's** scope. Named slots use `<slot name="x">` and `slot="x"`.
- Templates can come from `<template id="tpl">` with `template: '#tpl'`.
- Scopes are isolated. A child can't reach parent values except through props.

## Using axios, fetch, or anything else

Abyssal has no HTTP layer and no opinions about one. Use your library as normal and put results in signals, or let `resource()` manage loading/error/cancellation:

```js
const user = resource(({ signal: abort }) =>
  axios.get(`/api/users/${id()}`, { signal: abort }).then(r => r.data));
// template: {{ user.data.name }}  a-show="user.loading"  a-if="user.error"
```

It re-runs when any signal read inside the fetcher changes, aborts the superseded request, and ignores late responses. The same works with Chart.js, date libraries, or anything else. Put the widget in `onMount`, destroy it in `onCleanup`, and use `a-ignore` on its container.

## Debugging

Enable with `Abyssal.debug()`, `?abyssal-debug` in the URL, or `localStorage['abyssal-debug']='1'`. It is off by default and costs nothing when off.

- **Every signal write is logged:** `⟳ todos.items[…] old → new`, with names. Pass `{name}` to signals, or they take their variable name from the object returned by `setup()`.
- **Every effect re-run is logged:** `↻ a-show="user.loading" (run #3)`. You can see exactly what updated and why.
- **DOM flashes cyan** when a binding updates.
- **Errors say where:** `[Abyssal] a-on:click="save()" on <button>: save is not a function`, with the element and the original stack.
- **Helpful warnings** for the classic mistakes:
  - undefined names, listing what *is* available in scope
  - `@click="save"` missing parentheses
  - `a-for` without `a-key`, and duplicate keys
  - unknown directives and unregistered `<x-tags>`
  - writing a plain non-signal value from a template, which would never update the view
  - writing a signal inside a `computed`
  - infinite update loops, which are detected and named
- **Inspect from the console:**
  - `$0.__abyssal.state` gives plain values in scope for the selected element
  - `$0.__abyssal.bindings` lists the bindings on it
  - `$abyssal.inspect(el)` finds the nearest bound ancestor
  - `$abyssal.graph()` tables all live signals, computeds and effects with subscriber counts
  - `$abyssal.history` holds the last 500 writes, events and emits
- `Abyssal.onError((err, info) => …)` routes errors to Sentry or similar.

Reading `a.b.c` where `a` is undefined renders empty, and warns in debug mode. Real errors still surface.

## Data flows

 Data flows down by props and up by events. Scopes are lexical (a child scope can read its parents) except across component boundaries. State is explicit: if it's not a signal or in a store, it is not reactive, and the debug mode will tell you.

## Notes

- Expressions use `new Function` with `with`. Under a strict CSP that forbids `unsafe-eval` this will not run. Template expressions are meant to be authored by you, never from user input. Use `a-text`, not `a-html`, for untrusted data.
- Browser support: anything with ES2020 and Proxy.
- Run the demo with any static server, e.g. `npx serve .`. ES modules don't load from `file://`.

### Real world application

- [Kaibigan](https://github.com/eyszu/kaibigan)
- [JAMP-stack-starter](https://github.com/eyszu/JAMP-stack-starter)
