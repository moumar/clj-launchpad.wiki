This page describes the API for `clj-launchpad`

### `(midi-device-names [])`

> returns names of available Midi devices, usable with the open function

#### Example

```clojure
(def names (midi-device-names))
(open (nth names 0))
```

### `(open [name])`

> find the launchpad by name in the available midi devices and return a launchpad object suitable for the calls of this library.

The `name` argument is optional and defaults to `Launchpad`.

#### Example

```clojure
(def lpad (open "Launchpad Mini"))
```

### `(reset [lpad])`

> reset the launchpad, i.e. turn all lights off

#### Example

```clojure
(reset lpad)
```

### `(clear-grid [lpad])`

> clear the launchpad grid, i.e. turn of all regular buttons, leave the border buttons alone.

#### Example

```clojure
(clear-grid lpad)
```

### `(test-leds [lpad intensity])`

> lights all the leds in one command

`intensity` can take the values `:low`, `:medium` and `:high`. It is optional and defaults to `:high`

#### Example

```clojure
(test-leds :medium)
(test-leds)
```

### `(draw-grid [lpad x y & color-description])`

> set a cell grid on or off. 

x can be 0 to 8 inclusive (8 is for the top buttons)
y can be 0 to 8 inclusive (8 is for the most right buttons)
color description is a combination of the following possible values: 
* `:off` 
* `:low :medium :high`
* `:red :green :orange`
* `:flashing`

#### Example

```clojure
(draw-grid lpad 1 2 :green :medium :flashing) 
```

### ~~`(on-grid-pressed [lpad callback])`~~

*deprecated, use `create-press-register`*

> Define a callback function when the grid is pressed and released.

The callback should take 3 parameters: `x`, `y`, `pressed?`

* `x` the column of the button pressed
* `y` the row of the button pressed
* `pressed?` `true` if the button is pressed, `false` if it is released.

#### Example

```clojure
(on-grid-pressed lpad (fn [x y pressed?] (do
  (draw-grid lpad x y :high)
  (draw-grid lpad y x :high))))
```

### `(create-press-register [lpad])`

> returns a registry to register and unregister callbacks for grid presses

The registry is a map with two keys, `:register` and `:unregister`. These keys reference functions to register and unregister callbacks. The example demonstrates how to use the registry.

The callbacks should take 3 parameters: `x`, `y`, `pressed?`

* `x` the column of the button pressed
* `y` the row of the button pressed
* `pressed?` `true` if the button is pressed, `false` if it is released.

#### Example

```clojure
(def registry (create-press-register lpad))

((registry :register) (fn [x y pressed?] (if pressed? (draw-grid lpad x y :red)))

(defn mirror [x y pressed?] (if pressed? (draw-grid lpad y x :red))
((registry :register) mirror)
((registry :unregister) mirror)

```

### `(close [lpad])`

> close the launchpad device

#### Example

```clojure
(close lpad)
```