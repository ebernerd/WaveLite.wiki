Plugins are how you customise WaveLite. You can register new styles, and create your own key bindings and custom behaviour with them. They're pretty simple: just Lua files (if you don't know Lua too well, [take a look here](https://www.lua.org/pil/contents.html)).

There's some detailed documentation on the plugin's environment and all the APIs you'll have access to [here](/ebernerd/WaveLite/wiki/docs/Plugins).

### Getting started

Say you want to write the text `"pong"` every time the user presses `ctrl-shift-p`, but only to cursors that don't have a selection.

Create a new plugin in your project. You can call it anything, just give it a `.lua` extension and put it in the `<project>/plugins` folder. If you want this plugin to work for _all_ projects, you can put it in the `/user/plugins` folder.

So, to do this, we'll need to bind they key `ctrl-shift-p` to a function that does what we want. To do this, use `WaveLite.event.bind()`:

```lua
WaveLite.event.bind( "editor:key:ctrl-shift-p", function( editor )
    -- we'll get to this in a sec
end )
```

The event name, `"editor:key:ctrl-shift-p"`, just means it's going to be a key event that happens to a text editor.

Now, to avoid confusion for the user, we'll want this plugin to write the text for all of the cursors present, not just one. This means we'll have to map a function to all the cursors present. To do this, use `editor.map()`

```lua
WaveLite.event.bind( "editor:key:ctrl-shift-p", function( editor )
    editor.map( function( cursor )

    end )
end )
```

You can also specify filters and arguments with this function. It looks like this `editor.map( f, filter, ... )`. Let's say we wanted to only perform `f` on cursors with no selection: 

```lua
editor.map( f, editor.filters.negate( editor.filters.has_selection() ) )
```

Now let's say we wanted to write something. That'd mean the function `f` we want to perform is `editor.write`, and we want to pass the string `"pong"` as an argument, so we can use this:

```lua
WaveLite.event.bind( "editor:key:ctrl-shift-p", function( editor )
    editor.map( editor.write, editor.filters.negate( editor.filters.has_selection() ), "pong" )
end )
```

And that's it! When you save this, the plugin will automagically load up and you'll be able to press `ctrl-shift-p` to write the text `"pong"` to all the cursors.