# TodeSplat
TodeSplat is a language that helps you to make elements for the Sandboys engine.

## Element
The most important part of TodeSplat is the `element` expression. It defines a new element:
```
element Sand {}
```

## Properties
You can give your element properties. Space them out on different lines:
```
element Sand {
   colour "yellow"
   meaningOfLife 42
}
```
Some properties are in-built and affect things about the element, like `colour`.<br>
These are all the in-built properties:<br>
* `colour`
* `emissive` (emissive colour of the element)
* `opacity`
* `precise` (if true, the dropper tool will only place one atom of the element at a time)
* `floor` (if true, the dropper tool will place the atom on the floor instead of dropping it from the air)
* `hidden` (if true, the element will not appear in the menu)

## Rules
You can give your element rules by using the `rule` keyword:
```
element Sand {
   
   colour "yellow"
   
   rule {
      @ => _
      _    @
   }

   rule {
      @ => _
      x    x
   }

}
```
An element's rules show it how to act in the Sandboys world. It checks its surroundings to see if it matches the left-hand-side of the rule (the inputs). If it matches, it changes it to look like the right-out-side of the rule (the outputs).<br>

## Diagram
A rule's diagram shows how things are arranged.<br>
Let's look at a rule more closely:
```
rule {
   @ => _
   _    @
}
```
Inputs:<br>
The `@` symbol shows where the element is.<br>
The `_` symbol checks for an empty space.<br>
In other words, the rule checks if there is an empty space below the element.

Outputs:<br> 
The `@` symbol shows where to put the element.<br>
The `_` symbol shows where to put an empty space.<br>
In other words, the rule moves the element down, leaving an empty space behind.

## Symmetries
You can add a symmetry label to a rule to make it randomly choose a way of reflecting itself.
```
rule y {
   @ => _
   _    @
}
```
The above rule has a `y` symmetry. It will randomly reflect itself in the y-axis.<br>
In other words, it might fall down, or it might fall up.

The symmetries label can be any combination of `x`, `y` and `z`.<br>
eg: `xz`<br>
eg: `xyz`

## Point of View
By default, the rule diagram is positioned as if you are looking from the `front`.<br>
So the diagram's axes are x and y.
You can give a rule a label to make the diagram represent another point of view.
```
rule top {
   @ => _
   _    @
}
```
This rule's diagram is shown from a bird's eye view instead of from the front.<br>
Valid points of view:
* `front` (default)
* `top`
* `side`