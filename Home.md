# What is quip?

A game engine, written in Clojure, utilising the excellent [Quil](http://quil.info/) library.

It's a project I've been working on to allow me to create games for [Lisp Game Jams](https://github.com/lispgames/lispgames.github.io/wiki/Lisp-Game-Jams).

# Is it any good?

It's pretty okayish?

It's not the most fully featured game engine, and it has some performance issues with particularly complex games.

But it lets you make games using Clojure in a functional style. That's a win in my book.

# Getting started

The easiest way to get going is to use the quip Leiningen template:

``` bash
lein new com.github.kimbsy/quip <project-name>
```

This will create a game project containing two scenes, `menu` and `level-01`.

you can run your game locally with Leiningen:

``` bash
lein run
```

Or from the repl:

``` Clojure
(-main)
```

You can build your game as a .jar for distribution.

``` bash
# build
lein uberjar

# run
java -jar target/uberjar/<project>-<version>-standalone.jar
```

Take a look at the [example games](https://github.com/Kimbsy/quip/tree/master/example_games) for a few simple demonstrations of how to use animated sprites, collision detection, basic music and sound effects, and others.

For more advanced examples feel free to check out these games on Itch.io

> :warning: These games were all made for game jams under tight time constraints, so the code is of ... mixed quality.

- Bonsai Binary Trees ([GitHub](https://github.com/Kimbsy/bonsai)) ([Itch.io](https://kimbsy.itch.io/bonsai))
- Tower Struggle ([GitHub](https://github.com/jonathan-rose/tower-struggle)) ([Itch.io](https://kimbsy.itch.io/tower-struggle))
- Sandpipers ([GitHub](https://github.com/jonathan-rose/sandpipers)) ([Itch.io](https://grinky.itch.io/sandpipers))
- The Sequence Abstraction ([GitHub](https://github.com/Kimbsy/sequence-abstraction)) ([Itch.io](https://kimbsy.itch.io/the-sequence-abstraction))
- Variable Volatility ([GitHub](https://github.com/Kimbsy/variable-volatility)) ([Itch.io](https://kimbsy.itch.io/variable-volatility))
- Ssss-Expressions ([GitHub](https://github.com/Kimbsy/ssss-expressions)) ([Itch.io](https://kimbsy.itch.io/ssss-expressions))
- Dynamically Typed ([GitHub](https://github.com/Kimbsy/dynamically-typed)) ([Itch.io](https://kimbsy.itch.io/dynamically-typed))
