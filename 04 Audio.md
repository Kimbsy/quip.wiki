For a quick demo, check out the [sounds](https://github.com/Kimbsy/quip/tree/master/example_games/sounds) example game.

# Basic Sounds

The `quip.sound` namespace is simple, but often good enough.

You can loop a music track with `loop-music!`:

``` Clojure
;; File path is relative to `resources` directory
(quip.sound/loop-music! "awesome-track.wav")
```

You can play a sound effect with `play!`:

``` Clojure
(let [blips ["blip-1.wav"
             "blip-2.wav"
             "blip-3.wav"]]
  (quip.sound/play! (rand-nth blips)))
```

The `play` function returns the `javax.sound.sampled.Clip` that is being played.

``` Clojure
;; Optional second arg lets you continuously loop the sound
(def wave-sounds (quip.sound/play! "beach-waves.wav" true))

;; Later you can stop the Clip if required
(quip.sound/stop! wave-sounds)
```

> :warning: Make sure you capture the reference to the Clip if you loop it with `play!` so you can `stop!` it later. You will have to kill your REPL to stop it otherwise.
