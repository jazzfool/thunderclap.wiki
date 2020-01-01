We last left off with a counter widget that could:
- Lay its components out vertically.
- Display the current count in a label.
- Increment/decrement the count using a button.
- Emit events when incremented/decremented.

In this page we're going to make some small changes to exercise using bindings, because they're an important concept.
The changes we want to make are:
- Change the button color.
- Allow users of our widget to change the button color.

To start, we should familiarize ourselves with available button properties:
- `text`
- `typeface`
- `color`
- `background`
- `focus`
- `contrast`
- `disabled`

You can see a comprehensive list of all the properties and events for every widget [here](https://github.com/jazzfool/thunderclap/blob/master/Widgets.md).

The property that is relevant to us is `background` (and not `color`, because `color` is referring to text color, we want to change the color of the button itself).

As we already saw on the previous page, assigning values to properties is quite simple;
```rust
Widget(property=value)
```
So let's apply this to our buttons, making them red:
```rust
// ...
                Button(text = "Increment", background = Color::new(1.0, 0.0, 0.0 1.0))
// ...
                Button(text = "Decrement", background = Color::new(1.0, 0.0, 0.0 1.0))
// ...
```

If we launch now, we'll see our counter but with red buttons, as expected. We aren't finished yet, though.
Now we need to expose this property to anyone using the counter widget.

Let's implement this naively first:
```rust
// ...
        fn build(
            count: i32 = 0,
            button_color: Color = Color::new(1.0, 0.0, 0.0, 1.0),
        ) {
// ...
                Button(text = "Increment", background = data.button_color)
// ...
                Button(text = "Decrement", background = data.button_color)
// ...
```

On the surface this works, but there are two major things wrong here;
1. We aren't binding the background color to the state.
2. The `button_color` defaults aren't pulling from the theme.

Expanding on #1, although the resulting behavior may be expected *for now*, if a user of our widget decided to change `button_color` mid-way through the program, nothing would happen. Even if the likelihood of this happening is low, we must still handle it.

Also note how we access the theme. Recall that when we constructed `Counter` we inserted `..Counter::from_theme(theme)` so that any uninitialized fields are filled and then `.construct(theme, ..)` to create the actual widget. That `theme` variable we access is the same `theme` variable we pass into `from_theme` and `construct`.

Let's fix #2 first;
```rust
// ...
        fn build(
            count: i32 = 0,
            button_color: Color = theme.data().scheme.control_outset,
        ) {
// ...
```

We use the `control_outset` color because that's also the default background color used by the widgets.
Now if we run it again then we'll get the same counter as we originally had. If we change themes here then the button color will stay consistent with the theme, which is good.

Now we'll fix #1;
```rust
// ...
                Button(text = "Increment", background = bind(bind.button_color))
// ...
                Button(text = "Decrement", background = bind(bind.button_color))
// ...
```

Now all we did here was wrap the value in `bind(...)` and instead of de-referencing `data`, we're de-referencing `bind`. As explained in the previous page, this means that whenever our state changes (i.e. the type holding `count` and `button_color`) the property is updated.

Really at the end of the day what `bind` does, at least in this context, is this;
```rust
// very much pseudo-code.

let state = Observed::new(Counter {
    count: 0,
    button_color: theme.data().scheme.control_outset,
});

state.when_change_observed(|| widget.button.data.background = state.button_color);
```

All the final code:
```rust
rooftop! {
    struct Counter: CounterEvent {
        fn build(
            count: i32 = 0,
            button_color: Color = theme.data().scheme.control_outset,
        ) {
            VStack() {
                Label(
                    text = bind( format!("Count: {}", bind.count).into() ),
                ),
                Button(text = "Increment", background = bind(bind.button_color))
                    @press {
                        widget.data.count += 1;
                        widget.event_queue.emit_owned(CounterEvent::Increment(widget.data.count));
                    },
                Button(text = "Decrement", background = bind(bind.button_color))
                    @press {
                        widget.data.count -= 1;
                        widget.event_queue.emit_owned(CounterEvent::Decrement(widget.data.count));
                    },
            }
        }
    }
}
```

Some example usage;
```rust
rooftop! {
    struct ContainsCounter: () {
        fn build() {
            VStack() {
                Counter(button_color = Color::BLUE), // button color is blue.
                Counter(), // button color falls back to theme.
            }
        }
    }
}
```