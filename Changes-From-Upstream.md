# Changes from upstream

All upstream functions and events are kept.
The 1.21.8 build is based on upstream `master` at `b6eea66`.

## 1. New event `entity_add_to_world`

This is Paper's `EntityAddToWorldEvent`.
It fires any time an entity is added to a world, for any reason.
It is the counterpart of upstream's `entity_remove_from_world`.

| Field | Content |
|---|---|
| Prefilters | `id`: entity UUID string. `type`: entity type (macro). |
| Event data | `id`: entity UUID. `type`: entity type. |
| Mutable fields | none |

```
bind('entity_add_to_world', null, array(type: 'ZOMBIE'), @e) {
    console('A zombie was added: '.@e['id'])
}
```

## 2. Events now extend `AbstractGenericEvent`

Upstream extended `AbstractEvent` and filtered each event with `instanceof`.
The events now use CommandHelper 3.3.5's newer `AbstractGenericEvent<…>` API.
The behaviour is unchanged.

## 3. No duplicate listeners on reload

`PaperListeners.register` unregisters first if it is already registered.
`unregister` does nothing if it was never registered.

## 4. `paper-api` is `provided`

The Paper API is not bundled into the built jar.

## 26.4.1 build

- Functions and events are the same as in the 1.21.8 build.
- `minimessage()` uses the fork's text rules.
  MiniMessage tags work, and `§` codes also work.
