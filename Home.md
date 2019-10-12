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
For a list of all in-built properties, check out the [properties page](Properties).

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
In other words, the inputs check if there is an empty space below the element.

Outputs:<br> TBC
