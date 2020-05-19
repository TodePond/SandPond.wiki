# Note: SpaceTode is not released yet. It is currently in development on the dev branch. Try it out [here](https://dev.sandpond.cool). Most things don't work yet. The parser is mostly done. The emitter is partly done. I am currently using the `behave` keyword to hardcode stuff that isn't supported yet.
SpaceTode is a language that helps you make elements for the Sandboys engine.<br>
It is heavily inspired by [SPLAT](https://github.com/DaveAckley/SPLAT) and shares many principles.

## Element
The most important part of SpaceTode is the `element` expression. It defines a new element:
```
element Sand
```

## Properties
You can set your element's properties. Space them out on different lines:
```
element Sand {
    colour "yellow"
}
```
These are all the in-built properties:<br>
* `colour`
* `emissive` (emissive colour of the element)
* `opacity`
* `hidden` (if true, the element will not appear in the menu)
* `category` (determines which menu category to appear in)
* `pour` (if true, holding down the mouse button will continue to pour more atoms, default is true)
* `default` (if true, this element will be picked by the dropper when you load the page)

## Custom Properties
You can set your own properties with the `prop` keyword:
```
element Water {
    prop state "liquid"
}
```

## Data
Atoms of the element can carry data.<br>
Use the `data` keyword to shows what data the atom holds, and its default value.
```
element Sand {
    colour "yellow"
    data isWet false
    data temperature 15
}
```

## Rules
You can give your element rules by drawing rule diagrams:
```
element Sand {
   
    colour "yellow"
   
    @ => _
    _    @

}
```
An element's rules show it how to act in the Sandboys world.<br>
It checks its surroundings to see if it matches the left-hand-side of the rule (the inputs).<br>
If it matches, it changes it to look like the right-hand-side of the rule (the outputs).<br>
Rules are checked in order. The first rule to match is the one that gets used.

## Diagram
A rule's diagram shows how things are arranged.<br>
Let's look at a rule more closely:
```
@ => _
_    @
```
Inputs:<br>
The `@` symbol shows where the element is.<br>
The `_` symbol checks for an empty space.<br>
In other words, the rule checks if there is an empty space below the element.

Outputs:<br> 
The `@` symbol shows where to put the element.<br>
The `_` symbol shows where to put an empty space.<br>
In other words, the rule moves the element down, leaving an empty space behind.

## Inputs
Inputs are the symbols you write on the left-hand-side of a rule diagram to check an element's surroundings.<br>
In the SandPond engine, there are some in-built inputs that you can use straight away:
* `@` This atom.
* `_` An empty space.
* `#` A non-empty space.
* `.` Any space.
* `x` Not a space (ie: the edge of the universe).
* `*` Anything.

You can also make your own input symbols by using the following keywords:
* `symbol`
* `input`
* `given`
* `select`
* `vote`
* `check`

## Outputs
Outputs are the symbols you write on the right-hand-side of a rule diagram to say what to do when a rule has been matched.<br>
In the SandPond engine, some are built-in already:
* `@` Place this atom in the space.
* `_` Empty the space.
* `.` Do nothing.

You can make your own output symbols with the following keywords:
* `symbol`
* `output`
* `change`
* `keep`

## Symmetries
The `any` keyword randomly translates a rule in specified axes:
```
any(x) {
    @_ => _@
}
```
The above rule has a `x` symmetry. It will randomly reflect itself in the x-axis.<br>
In other words, it might move right, or it might move left.

The reflections label can be any combination of `x`, `y` and `z`.<br>
eg: `xz`<br>
eg: `xyz`

## Symmetry Loops
The `for` keyword loops through all translations of specified axes:
```
for(xyz) {
    @_ => @@
}
```
The above rule will loop through all possible translations of `xyz`, until it finds a match.

## Symbol
You can quickly make a symbol with the `symbol` keyword:
```
symbol W Water

@ => W
W    @
```

## Input, Output
Like `symbol` but only uses the left-hand-side function (input) or right-hand-side function (output) of an element or symbol.
```
input W Water
output S Steam

W => S
@    @
```

## Given
All `given` inputs must be true for a rule to be chosen.
```
given W (element) => element == Water

W => _
@    @
```
If there is a water atom above me, delete it.

## Change
`change` outputs say what atom to put in a space.
```
change W () => new Water()

@ => @
_    W
```
This makes a water atom and places it below.

## Keep
`keep` outputs don't do anything. They just leave that space how it is.
```
keep n

@ => n
```
This does nothing...

Keeps can still have a function like usual.
```
keep n () => print("I'm doing nothing!")

@ => n
```

## Select
`select` inputs save data that can be used in an output that uses the same character.
```
given W (element) => element == Water
select W (atom) => atom
change W (selected) => selected

@ => W
W    @
```
This selects a water atom below, and swaps places with it.

## Check
All `check` inputs must be true for a rule to be chosen. Only one check gets performed, even if there are multiple copies of the symbol in the diagram. They happen after all other input checks. Also, they don't get cached like `given`s, so you can be sure that they will always run. Useful for non-deterministic checks or, like when you want to include some random chance. Also useful for checks with side-effects, like displaying to the UI.
```
given W (element) => element == Water
check W () => Math.random() < 0.5 

W => _
@    @
```
If there is a water element above me, do a random check that passes 50% of the time, and delete the water.

## Vote
`vote` inputs increase a counter for every character that is true for all its votes. You can check the number of votes in a `check`. One vote site is randomly chosen as the `winner`.
```
vote f (element) => element == Fire
check f (votes) => votes > 2
change F () => new Fire()

 f      .
f@f => .F.
 f      .
```
If there are more than 2 fire atoms, turn myself into fire.

## Maybe
The `maybe` keyword specifies the chance of a rule happening:
```
maybe(1/2) {
    @ => _
    _    @
}
```
The above rule only happens 50% of the time.

## Point of View
By default, the rule diagram is positioned as if you are looking from the `front`.<br>
You can give the rule a label to make the diagram represent another point of view.
```
pov(top) {
    @ => _
    _    @
}
```
The above rule's diagram is shown from a bird's eye view instead of from the front.<br>
Valid points of view:
* `front` (default)
* `top`
* `side`

## Actions
Use the `action` keyword to give actions to an element.<br>
Elements always try to do every action. This is different to rules: Elements only do the first rule that matches.<br>
Actions can even happen after a rule has been chosen.
```
element Dropper {
    change S () => new Sand()
    
    // Drop some sand below me
    action {
        @ => @
        _    S
    }
    
    // Afterwards... move into space
    any(xyz) @_ => _@
}
```

## Mimic
Elements can copy another element's rules (and actions) with the `mimic` keyword.
```
element Snow {
    colour "white"
    change W () => new Water()
    maybe(1/100) @ => W
    mimic(Sand)
}
```
This snow element melts 1% of the time. The rest of the time, it behaves like Sand.

## Behave
For advanced users - you need to know how the SandPond engine works on the backend to use this effectively.<br>
The behave keyword lets you write plain javascript to manually define what to do.<br>
Works like an action - it always runs, even if it is after a rule has been chosen.<br>
Elements can have more than one `behave`.
```
element Vanisher {
    behave (self, origin) => SPACE.setAtom(origin, new Empty(), Empty)
}
```