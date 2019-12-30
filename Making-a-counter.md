Possibly one of the most boring things in terms of UI demos, but I hope to make it interesting! This should also make for an excellent demonstration of the `rooftop!` macro.

## Rooftops

`rooftop!` is named "rooftop" because that's pretty much what it is; a birds-eye view of a widget. If you've ever used Flutter, SwiftUI or React then the syntax should be easy to understand. If you haven't then it's still easy anyway.

Let's start!

```rust
rooftop! {

}
```

Of course, we need to put something in the macro.

```rust
rooftop! {
    struct Counter: () {}
}
```

This *almost* looks right, except that the struct seems to be inheriting from `()`. In reality we're providing the default event type. Expanding on this, for things to work in the `rooftop!` context we must have a *default event queue*, the corresponding trait aptly named `DefaultEventQueue`. So here we're simply declaring what the event type of the event queue is, in this scenario `RcEventQueue<()>`.

Now the next obvious step is to declare some fields, but in the case of `rooftop!` that would be invalid. Everything inside this struct should only consist of some very specific methods. Now keep in mind that these aren't actually methods, I only call them that because they roughly follow the Rust method syntax, instead I'll start calling them pseudo-methods.

The most important pseudo-method is `build()`, so let's implement it in our struct;
```rust
rooftop! {
    struct Counter: () {
        fn build() {}
    }
}
```

This `build` pseudo-method is actually treated very differently to all the other pseudo-methods in that the parameters actually declare fields! So on that note let's add our `count` field;
```rust
rooftop! {
    struct Counter: () {
        fn build(
            count = (0): i32,
        ) {}
    }
}
```

Again, the parameter *almost* looks like valid Rust syntax except now there's a default value. Note that this default value **must** be wrapped in parenthesis.

Now that we have our state we must move onto the UI. Perhaps a good layout for the UI would be:
```
Count: ?
╭───────────────╮
│ Increment     │
╰───────────────╯
╭───────────────╮
│ Decrement     │
╰───────────────╯
```

Great, but before we can turn this into code we need to consider the layout (even if it may seem obvious). Notice how everything is *stacked* on top of each other *vertically*. This kind of layout is know as a *vertical stack*, or a `VStack` in code;
```rust
rooftop! {
    struct Counter: () {
        fn build(
            count = (0): i32,
        ) {
            VStack(): vertical_stack {
                // TODO: Add label, increment button and decrement button.
            }
        }
    }
}
```

At this point we've veered far from regular Rust syntax and now there's no compiler to play nice and save you from my janky, oversensitive, intolerant wannabe SwiftUI macro.

The syntax here is quite clear however:
```rust
Widget(parameters...): name {}
```

`Widget` must resolve to a type and `parameters...` are essentially arguments to `build()` which means that even at this point it is now totally valid to go and do something like
```rust
rooftop! {
    struct BobLoblaw: () {
        fn build() {
            Counter(count=3),
        }
    }
}
```

The braces at the end only apply to layout widgets. Inside those braces is where we can put children of the layout.