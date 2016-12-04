TurtleMiner provides a public API for registering, interacting with, controlling, and tracking turtles.

## Formspec Handling
**Usage:** `turtleminer.show_formspec(name, pos, formname, params)`

Formspecs can easily be shown, as not many parameters are required. `name` is the name of the player to which the formspec should be shown, `pos` is the position of the turtle (**not** the player), and `formname` is the name of the form to show. `params` is an optional parameter, not required for showing every formspec, and only option for the `set_name` formspec. When provided, the name field from the `set_name` formspec will be preset.

## Registering Turtles
**Usage:** 
```
turtleminer.register_turtle("turtlestring", {
	description = "",
	tiles = {},
	nodebox = {},
})
```

As seen above, the process is almost identical to registering a normal node with `minetest.register_node` but with added fields specific to turtles. The first parameter, `turtlestring`, is like the normal `itemstring` used with the normal `register_node` function. However, unlike `register_node`, no mod name is needed, but just the "codename" for the new turtle (e.g. `tech_turtle`). `description` is a string variable storing the description of the turtle node for use in the tooltip. `tiles` is a table storing the texture names as strings in the default format (see [this](http://rubenwardy.com/minetest_modding_book/chapters/nodes_items_crafting.html#registering-a-basic-node) for info on registering basic nodes). `nodebox` is a table allowing you to make a turtle that is not cubic (see [this](http://rubenwardy.com/minetest_modding_book/chapters/node_drawtypes.html#nodebox) for info on the nodebox drawtype).