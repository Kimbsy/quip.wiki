For a quick demo, check out the [basic-sprite](https://github.com/Kimbsy/quip/tree/master/example_games/basic-sprite) example game.

# Adding Sprites

Adding sprites to a scene is straightforward, the scene's configuration map can specify a `:sprites` vector.

``` Clojure
(ns quip.foo
  (:require [quip.core :as qp]
            [quip.utils :as u]
            [quip.sprite :as sprite]))

(defn update-level-01 [state] state)

(defn draw-level-01! [state] (u/background [0 43 54]))

(defn scenes []
  {:level-01 {:update-fn update-level-01
              :draw-fn draw-level-01!
              ;; adding a single image-sprite (see below for details)
              :sprites [(sprite/image-sprite :player
                                             [100 100]
                                             24
                                             24
                                             "player.png")]}})

(def g (qp/game {:init-scenes-fn scenes
                 :current-scene :level-01}))

(qp/start! g)
```

Alternatively sprites can be added to or removed from a scene by modifying the `:sprites` collection for that scene in any function that returns a new state.

``` Clojure
;; this could be in a scene update functions, an input handler, a collision handler etc.
(update-in state
           [:scenes :level-01 :sprites]
           conj
           (sprite/image-sprite :enemy
                                [50 50]
                                10
                                10
                                "enemy.png"))
```

# Updating and Drawing Sprites

Sprites have their own update and draw functions, you can invoke them in the scene update and draw functions:

``` Clojure
(defn update-level-01
  [state]
  ;; uses the value of `:current-scene` in state to update that scene's sprites
  (sprite/update-state state))

(defn draw-level-01
  [state]
  (u/background [0 43 54])
  ;; uses the value of `:current-scene` in state to draw that scene's sprites
  (sprite/draw-scene-sprites! state))
```

# Available Sprites

There are several ready to use sprites provided by quip. However creating your own sprite is often helpful, especially if you want it to include advanced behaviour.

Custom sprites should be represented by a map, containing at a minimum a `:sprite-group`, an `:update-fn` and a `:draw-fn`.

## Basic Sprite

A basic sprite needs a sprite-group keyword (used for collision detection, and z-height layers) and a position vector, though you will normally always provide a custom `:draw-fn` for it as well.

``` Clojure
(spite/sprite :ball [100 250])
```

There are several optional fields you can specify:

``` Clojure
(sprite/sprite
 :paddle
 [50 200]
 :w 5                        ;; width of he sprite
 :h 100                      ;; height fo the sprite
 :vel [0 1]                  ;; velocity vector
 :update-fn (fn [s] ... )    ;; custom update function
 :draw-fn (fn [s] ... )      ;; custom draw function
 :points [[0 0] ... ]        ;; list of points describing bounding polygon
 :bounds-fn (fn [s] ... )    ;; custom bounds function
 :offsets [:left :center]    ;; postitional offsets
 :extra {:side :left         ;; arbitrary extra fields
         :max-speed 3})
```

- The default update function modifies the sprite position based on its velocity. 
- The default draw function draws a green crossed box to the scene.
- The default bounds function (used for collision detection) returns a rectangle based on the sprites width and height (these default to 20px) unless `:points` are specified in which case it will return the polygon they describe. Specifying `:bounds-fn` will override the default bounding function and should return a set of points describing a polygon.
- The `:offsets` field is a vector of one or two keywords and determines which part of the sprite will be drawn at it's `:pos` coordinaes. If a single keyword it will apply to only x (e.g. `[:center]`), if two keywords they will apply to the x and y axis respectively (e.g. `[:left :top]`). This field defaults to `[:center]`.
- The `:extra` field allows you to supply an arbitrary map of additional fields which will be merged on top of the sprite map.

## Image Sprite

An image sprite needs a sprite-group keyword, a position vector, a width, a height, and a filepath for it's image (relative to the `resources` directory).

Optionally you can also specify:

``` Clojure
(sprite/image-sprite
 :player
 [100 100]
 24
 24
 "player.png"
 :rotation 90                ;; rotation in degrees
 :vel [-1 1]                 ;; velocity vector
 :update-fn (fn [s] ... )    ;; custom update function
 :draw-fn (fn [s] ... )      ;; custom draw function
 :points [[0 0] ... ]        ;; list of points describing bounding polygon
 :bounds-fn (fn [s] ... )    ;; custom bounds function
 :offsets [:left :center]    ;; postitional offsets
 :extra {:foo "bar"          ;; arbitrary extra fields
         :heatlh 300})
```

Most of these options work exactly the same as with the basic sprite, with the addition of `:rotation` and the difference that the default draw function draws the sprite image to the scene.

# Animated Sprite

An animated sprite is slightly more complex as it takes a spritesheet image (rather than a single image) and an optional `:animations` configuration map describing the animations found in the spritesheet (each animation should be a row in the spritesheet). The animation configuration map should detail each animation, specifying `:frames` (the number of frames in this animation), `:y-offset` (zero-indexed row from the top of the sheet) and `:frame-delay` (the number of game frames to wait before moving to the next animation frame). Finally, the sprite should also specify the `:current-animation`.

``` Clojure
(sprite/animated-sprite
 :player
 [100 100]
 24
 24
 "player-spritesheet.png"
 ;; All `image-sprite` options work here too
 :animations {:idle {:frames      4
                     :y-offset    0
                     :frame-delay 15}
              :run  {:frames      4
                     :y-offset    1
                     :frame-delay 8}
              :jump {:frames      7
                     :y-offset    2
                     :frame-delay 8}}
 :current-animation :idle)
```

# Text Sprite

A text sprite takes the string to display and the position. It takes several optional arguments, such as `:font`, `:size`, `:color` and `:offsets`.

``` Clojure
(qpsprite/text-sprite
 "Super Cool Game"
 [200 150]
 :font u/bold-font           ;; font must exist
 :size 32                    ;; font height in pixels
 :color [255 0 0]            ;; [R G B] colour
 :offsets [:left :center])   ;; alignment offsets
```

The font being used for a text sprite must exist on the end user's system. To ensure this you can add the `<font>.tff` file to your `resources` directory and add the font to the game state during setup using Quil's `quil.core/create-font` function.

For consistency quip bundles the `Ubuntu Mono` font (a modern, monospaced, sans serif font) as well as bold, italic and bold+italic versions which can be accessed with `quip.util/default-font`, `quip.util/bold-font`, `quip.util/italic-font` and `quip.util/bold-italic-font` (or `quip.util/italic-bold-font`) respectively.

``` Clojure
(defn setup
  []
  {:font (quil.core/create-font "MyFont.ttf"
                                u/default-text-size)})
```
