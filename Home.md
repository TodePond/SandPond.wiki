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
Some properties are in-built and affect things about the element, like `colour`.For a list of all in-built properties, check out the [properties page](Properties).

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
An element's rules show it how to act in the Sandboys world.
Let's look at a rule more closely.