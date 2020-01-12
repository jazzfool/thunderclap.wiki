Possibly one of the most boring things in terms of UI demos, but I hope to make it interesting! This should also make for an excellent demonstration of the `rooftop!` macro.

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

Now the next obvious step is to declare some fields, but in the case of `rooftop!` that would be invalid. Everything inside this struct should only consist of some very specific methods. Now keep in mind that these aren't actually methods, they're only being called methods because they roughly follow the Rust method syntax, instead we'll start calling them pseudo-methods.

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
            count: i32 = 0,
        ) {}
    }
}
```

Again, the parameter *almost* looks like valid Rust syntax except now there's a default value.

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

Great, but before we can turn this into code we need to inspect the layout structure (even if it may seem obvious). Notice how everything is *stacked* on top of each other *vertically*. This kind of layout is know as a *vertical stack*, or a `VStack` in code;
```rust
rooftop! {
    struct Counter: () {
        fn build(
            count: i32 = 0,
        ) {
            VStack() {
                // TODO: Add label, increment button and decrement button.
            }
        }
    }
}
```

The syntax here is quite clear cut:
```rust
Widget(parameters...) as name {}
```

`as name` is actually optional. If you don't need to access a widget past build time then you can omit `as name` and the macro will generate a variable name for you (in the form of `unnamed_widget_1`, `unnamed_widget_2` vice versa).

`Widget` must resolve to a type and `parameters...` are essentially arguments to `build()` which means that even at this point it is now totally valid to go and do something like
```rust
rooftop! {
    struct FooBarJazz: () {
        fn build() {
            Counter(count=3),
        }
    }
}
```

The braces at the end only apply to layout widgets. Inside those braces is where we can put children of the layout, which is what we're going to do now.
```rust
rooftop! {
    struct Counter: () {
        fn build(
            count: i32 = 0,
        ) {
            VStack() {
                Label(),
                Button(),
                Button(),
            }
        }
    }
}
```

We've declared our widgets, but to be quite frank these don't do or show anything at all.
Starting off, let's give the label some text. We would normally do this `text="Some Text"` but we're going to change it a bit, and you'll see why afterwards.
```rust
rooftop! {
    struct Counter: () {
        fn build(
            count: i32 = 0,
        ) {
            VStack() {
                Label(
                    text = bind( format!("Count: {}", bind.count).into() ),
                ),
                Button(),
                Button(),
            }
        }
    }
}
```

In the UI frameworks mentioned above (Flutter, etc), they all have a function like our `build` function, except that they would call this function every single time a widget needs to visually update. Thunderclap does things differently though. These widgets we're declaring inside `build` are persistent which means as long as our `Counter` is alive then these widgets are alive. The difference between this approach and the "non-persistent" approach is that data binding is now explicit. In Flutter, for example, you wouldn't have to care about binding like we do here because every time the state changes Flutter is going to create a new set of children using the new state, however this approach comes with it's own costs, of which those UI frameworks employ various algorithms (such as diffing) to optimize it. Thunderclap, on the other hand, doesn't have any run-time managing the widget tree. Generally speaking, the widget tree manages itself directly.

So what does this have to do with anything? Well if you look at how we pass the `text` parameter to the label you can see that the value is wrapped in `bind()` inside of which we access the state by accessing fields of some variable named `bind`. The macro will now make sure that every time `bind.count` changes the value of `text` is also updated.

Filling the rest of the build arguments is straight-forward;
```rust
rooftop! {
    struct Counter: () {
        fn build(
            count: i32 = 0,
        ) {
            VStack() {
                Label(
                    text = bind( format!("Count: {}", bind.count).into() ),
                ),
                Button(text = ui::txt("Increment")), // TODO: handle button press
                Button(text = ui::txt("Decrement")),
            }
        }
    }
}
```

`ui::txt` isn't anything special here. It's equivalent to doing `"...".to_string().into()`; converting a `&str` to `String` to `DisplayText`.

Next on the to-do list is handling button events. The syntax for this is wonderfully simple;
```rust
rooftop! {
    struct Counter: () {
        fn build(
            count: i32 = 0,
        ) {
            VStack() {
                Label(
                    text = bind( format!("Count: {}", bind.count).into() ),
                ),
                Button(text = ui::txt("Increment"))
                    @press {
                        widget.data.count += 1;
                    },
                Button(text = ui::txt("Decrement"))
                    @press {
                        widget.data.count -= 1;
                    },
            }
        }
    }
}
```

It's quite self-explanatory. The only thing that might seem off is `widget.data`. The gist of it is this; the unenforced standard of widgets is where you have two types; the pure data form of a widget and the actual widget class. The actual widget class stores the pure data form as a field plus extra boilerplate which is required for a widget. As for why we use `widget` instead of `self`; underneath a closure is being created which takes the actual widget type as a parameter and Rust doesn't allow naming the parameter `self`.

This is a perfectly working counter widget now! Let's get it running in a window using the `app` and `default-themes` features;
```rust
fn main() {
    let app = app::create(
        |_, display| Primer::new(display).unwrap(), // This closure creates the theme
        |u_aux, g_aux, theme| { // And this one creates the root widget
            Counter {
                ..Counter::from_theme(theme)
            }.construct(theme, u_aux, g_aux)
        },
        app::AppOptions {
            name: "Counter App",
            ..Default::default()
        },
    ).unwrap();
    app.start(|_| None);
}
```

And we're done (kinda). Just for fun what if we wanted to start counting from 5 instead of 0? Well we *could* change the default value of `count` but we can also do it when constructing an instance of `Counter`. Therefore instead of
```rust
// ...
        |u_aux, g_aux, theme| {
            Counter {
                ..Counter::from_theme(theme)
            }.construct(theme, u_aux, g_aux)
        },
// ...
```
We'll write
```rust
// ...
        |u_aux, g_aux, theme| {
            Counter {
                count: 5, // Added this line
                ..Counter::from_theme(theme)
            }.construct(theme, u_aux, g_aux)
        },
// ...
```

If we run our app we'll see that we have a working counter, but the user-facing API isn't quite correct.
What if someone is using our `Counter` widget in their own widget and they want to know when the counter is incremented or decremented? Let's fix this.

Recall that `rooftop!` allows us to specify an event type. This means we need to create our own type of event;
```rust
enum CounterEvent {
    Increment(i32),
    Decrement(i32),
}
```

This is an acceptable event type, however the underlying `verbgraph` system can't map the variants to closures just yet. We just need to implement the cumbersome `Event` trait for it, but don't worry because Thunderclap has a derive macro for this exact purpose;
```rust
// Event only requires that Clone be implemented but it's
// a good idea to exhaustively implement traits on user-facing types.
#[derive(Event, Debug, Clone, Copy, PartialEq, Eq, Hash)]
enum CounterEvent {
    #[event_key(increment)]
    Increment(i32),
    #[event_key(decrement)]
    Decrement(i32),
}
```

`event_key` is just a "tag" for the possible variants of our event. Remember how we handled the button `press` event? Well from that we can infer that the button event looks most conservatively like this:
```rust
#[derive(Event, Clone)]
enum ButtonEvent {
    #[event_key(press)]
    SomeUnknownVariant(...), // we can't infer variant name as that isn't enforced to follow the event key.
}
```

The code generated by the derive looks something like this:
```rust
impl Event for CounterEvent {
    fn get_key(&self) -> &'static str {
        match self {
            CounterEvent::Increment(_) => "increment",
            CounterEvent::Decrement(_) => "decrement",
        }
    }
}
```

It also generates two methods directly, `unwrap_as_increment` and `unwrap_as_decrement`. Since the `verbgraph` is doing the matching process at run-time, it means that it cannot statically match to get the inner data. However, if `Event` is implemented correctly, then we can be absolutely certain that the event is of a certain variant regardless, so those methods unwrap it into the variant's inner data as a tuple.

Now that we have our event type we must modify our struct;
```rust
rooftop! {
    struct Counter: CounterEvent {
```
And now we must emit these events as appropriate:
```rust
                    @press {
                        widget.data.count += 1;
                        widget.event_queue.emit_owned(CounterEvent::Increment(widget.data.count));
                    },

                    @press {
                        widget.data.count -= 1;
                        widget.event_queue.emit_owned(CounterEvent::Decrement(widget.data.count));
                    },
```

We're finished! Although this all may seem like a lot, it's under 50 lines in total;
```rust
#[derive(Event, Debug, Clone, Copy, PartialEq, Eq, Hash)]
enum CounterEvent {
    #[event_key(increment)]
    Increment(i32),
    #[event_key(decrement)]
    Decrement(i32),
}

rooftop! {
    struct Counter: CounterEvent {
        fn build(
            count: i32 = 0,
        ) {
            VStack() {
                Label(
                    text = bind( format!("Count: {}", bind.count).into() ),
                ),
                Button(text = ui::txt("Increment"))
                    @press {
                        widget.data.count += 1;
                        widget.event_queue.emit_owned(CounterEvent::Increment(widget.data.count));
                    },
                Button(text = ui::txt("Decrement"))
                    @press {
                        widget.data.count -= 1;
                        widget.event_queue.emit_owned(CounterEvent::Decrement(widget.data.count));
                    },
            }
        }
    }
}

fn main() {
    let app = app::create(
        |_, display| Primer::new(display).unwrap(),
        |u_aux, g_aux, theme| {
            Counter {
                count: 5,
                ..Counter::from_theme(theme)
            }.construct(theme, u_aux, g_aux)
        },
        app::AppOptions {
            name: "Counter App",
            ..Default::default()
        },
    ).unwrap();
    app.start(|_| None);
}
```

Now if someone wants to reuse our counter widget, then they can do so;
```rust
rooftop! {
    struct CounterSpy: () {
        fn build() {
            VStack() {
                Label(text = ui::txt("Await further instructions agent.")),
                Counter(count = 47)
                    @increment {
                        println!("Increment detected; count is now {}", event.0);
                    }
                    @decrement {
                        println!("Decrement detected; count is now {}", event.0);
                    },
            }
        }
    }
}
```