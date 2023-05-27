For a quick demo, check out the [delays](https://github.com/Kimbsy/quip/tree/master/example_games/delays) example game.

Delays are a useful tool for deferring the execution of arbitrary functions until a set number of frames have passed.

A delay is represented as a map:

``` Clojure
{:remaining      100                ;; how many frames till this delay is complete
 :on-complete-fn (fn [state] ... )  ;; function to call when complete
 :tag            :example-delay     ;; arbitrary tag, can be useful for managing delays
 }
```

The `quip.delay` namespace provides a `->delay` function for creating them.

``` Clojure
(quip.delay/->delay 50 (fn [state] ... ) :tag :optional-tag)
```

When defining a scene configuration map you can specify a `:delays` vector.

``` Clojure
(defn scenes []
  {:level-01 {:update-fn update-level-01
              :draw-fn draw-level-01
              :delays [(quip.delay/->delay
                         50
                         (fn [state] ... ))]}})
```

During gameplay you can add more delays to this vector. When a delay is completed its `:on-complete-fn` is invoked passing in the current game state, it should return the updated game state. Delays are automatically removed from the game state when they have completed (this happens before any on-complete functions are called).

# Updating delays

In order for your delays to work your scene's `:update-fn` must call `update-delays` on the game state.

``` Clojure
(defn update-level-01
  [state]
  (-> state
      (quip.sprite/update-scene-sprites)
      (quip.delay/update-delays)))
```

# Available Delays

There are a couple of delay creation functions provided for convenience.

The `add-sprites-to-scene` function takes a frame-count and a list of sprites. When the returned delay completes the supplied sprites will be added to the current scene.

``` Clojure
(defn scenes []
  {:level-01 {:update-fn update-level-01
              :draw-fn draw-level-01
              :delays [(quip.delay/add-sprites-to-scene
                        500
                        [(quip.sprite/image-sprite ...)
                         (quip.sprite/image-sprite ...)
                         (quip.sprite/image-sprite ...)])]}})
```

The `add-tween-to-sprites` function takes a frame-count, a tween and a sprite selection function. When the returned delay completes it will add the tween to sprites in the current scene filtered by the sprite selection function. The `quip.sprite/group-pred` utility function can be helpful here.

``` Clojure
(defn scenes []
  {:level-01 {:update-fn update-level-01
              :draw-fn draw-level-01
              :delays [(quip.delay/add-tween-to-sprites
                        500
                        (quip.tween/->tween ...)
                        (quip.sprite/group-pred :enemies))]}})
```

# Sequential Delays

It is often helpful to be able to create a collection of delays which should happen in order, for example, when creating a cutscene. In this case it is desirable to be able to specify the frame count of one delay relative to the ending of the previous one.

The `sequential-delays` utility function takes a list of `[frame-count on-complete-fn]` tuples, where each frame-count is relative to the previous delay ending.

``` Clojure
(quip.delay/sequential-delays
 [[0 (fn [state] ... )]
  [100 (fn [state] ... )]
  [10 (fn [state] ... )]
  [20 (fn [state] ... )]]  ;; this delay completes after 130 frames
  )
```
