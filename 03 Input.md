For some quick demos, check out the example games [input-handling](https://github.com/Kimbsy/quip/tree/master/example_games/input-handling), [squidgy-box](https://github.com/Kimbsy/quip/tree/master/example_games/squidgy-box), [clickable-sprites](https://github.com/Kimbsy/quip/tree/master/example_games/clickable-sprites) and [mouse-controls](https://github.com/Kimbsy/quip/tree/master/example_games/mouse-controls).

# Keyboard Input

There are two methods for handling keyboard input.

### Held Keys

By default quip tracks the set of keys that are currently held and stores this information in the game state as a set under `:held-keys`.

``` Clojure
;; An example scene update function
(defn update-level-01
  [state]
  (let [held? (:held-keys state)]
    (if (held? :up)
      (accelerate-player state)
      (decelerate-player state))))
```

### Key Events

When defining a scene configuration map you can include a vector of key-event handling functions under `:key-pressed-fns` and/or `:key-released-fns`.

A key-event handling function takes two arguments, the game state, and the triggered key event. It should return the new game state. It will be executed when any key is pressed, so it will likely want to check the `:key` or `:key-code` of the event to ensure it is relevant.

``` Clojure
;; An example key-event (pressing control + s)
{:key :s, :key-code 83, :raw-key \s, :modifiers #{:ctrl}}
```

Whenever a key is pressed (or released) the game state will be threaded through the appropriate vector of handler functions ultimately returning the new game state.

``` Clojure
;; An example key-event handler
(defn player-movement
  [state e]
  (if (= :space (:key e))
    (player-jump state)
    state))

(defn scenes
  []
  {:level-01 {:key-pressed-fns [player-movement]}})

(def g (qp/game {:init-scenes-fn scenes
                 :current-scene :level-01}))
```

# Mouse Input

There are two ways of handling mouse input.

### Sprite Click Handlers

We can make a sprite clickable with `quip.input/on-click`. This function takes a sprite and an on-click function and returns a clickable sprite. When any mouse button is pressed quip will determine which sprites collide with the current mouse position (base on their configured or default collision detection properties, see [Collision Detection](https://github.com/Kimbsy/quip/wiki/06-Collision-Detection)) and invoke their on-click functions. The on-click functions take the game state and the sprite that was clicked, and should return the new game state.

``` Clojure
(-> (quip.sprite/text-sprite "play" [200 100]
    (quip.input/on-click
     (fn [state _s]
       (quip.scene/transition state :level-01 :transition-length 30))))
```

### Mouse events

Mouse-event handling works similarly to the key-event handling, but there are more types of handlers. Most mouse event handlers take the state and a mouse-event:

``` Clojure
;; An example mouse-event (left-clicking)
{:x 283, :y 266, :button :left}
```

``` Clojure
;; An example mouse-event handler
(defn fire-weapons
  [state e]
  (case (:button e)
    :left
    (fire-primary-weapon state)

    :right
    (fire-secondary-weapon state)

    ;; middle button has no weapon
    state))
```

These handlers can be defined in a scene in vectors under the following keys:

- `:mouse-pressed-fns` - Called every time a mouse button is pressed.
- `:mouse-released-fns` - Called every time a mouse button is released.
- `:mouse-entered-fns` - Called when the mouse enters the game window.
- `:mouse-exited-fns` - Called when the mouse leaves the game window
- `:mouse-clicked-fns` - Called once after a mouse button has been pressed and then released.
- `:mouse-moved-fns` - Called every time the mouse moves and a button is not pressed.
- `:mouse-dragged-fns` - Called every time the mouse moves and a button is pressed.

The handlers for detecting the mouse wheel being used take the game state and an integer. A negative value represents the wheel being rotated up/away from the user, and a positive value represents the when being moved down/towards the user.

- `:mouse-wheel-fns` - Called every time mouse wheel is rotated.

Finally there are two handlers for detecting the game window gaining or losing focus. These handlers take only the game state:

- `:focus-gained-fns`
- `:focus-lost-fns`
