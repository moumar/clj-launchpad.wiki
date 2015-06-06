This page describes the API for `clj-launchpad`

### `(open [name])`

> find the launchpad by name in the available midi devices and return a launchpad object suitable for the calls of this library.

The `name` argument is optional and defaults to `Launchpad`.

#### Example
```clojure
(def lpad (open "Launchpad Mini"))
```

### `(reset lpad)`

> reset the launchpad, i.e. turn all lights off

#### Example

```clojure
(reset lpad)
```

### `(clear-grid lpad)`

> clear the launchpad grid, the border buttons.

#### Example

```clojure
(clear-grid lpad)
```

### (test-leds [intensity])

> lights all the leds in one command

`intensity` can take the values `:low`, `:medium` and `:high`. It is optional and defaults to `:high`

#### Example

```clojure
(test-leds :medium)
(test-leds)
```

### `(close lpad)`

> close the launchpad device

#### Example

```clojure
(close lpad)
```