Every time I make breaking changes, I increase TodeSplat's version number.<br>
This page lists all major breaking changes that have happened in TodeSplat.<br>
It also contains some code examples to demonstrate some of the bigger changes.<br>
Note: Many other changes happened. These are only the breaking changes.

## TodeSplat 0
* First version.<br>
```
input W (space) => space && space.atom && space.atom.element == Water
output W (space) => Space.setAtom(space, Atom.make(Water))
```
```
element Sand {

    rule y {
        @ => _
        _    @
    }

    rule y {
        @  => _
        #_    #@
    }

}
```

## TodeSplat 1
* Flipped around how symmetries worked: Before, `xyz` meant all axes were locked. Now, `xyz` means all axes can change.<br>
* Changed character function parameters: Character functions now take an object as an argument, containing various pieces of information.<br>
* Renamed `Atom` as `ATOM`.<br>
* Renamed `Space` as `SPACE`.<br>
```
input W extends # ({space}) => space.atom.element == Water
output W ({space}) => SPACE.setAtom(space, ATOM.make(Water))
```
```
element Sand {

    rule {
        @ => _
        _    @
    }

    rule xz {
        @  => _
        #_    #@
    }

}
```

## TodeSplat 2
* Replaced `input` with `given` and `select`.<br>
* Replaced `output` with `change` and `keep`.<br>
* Changed character function parameters from one argument object to specific named parameters.<br>
* Replaced `ATOM.make` with element constructors.<br>
* Removed `extend` for character functions.<br>
* Removed multi-layer inputs.<br>
```
given W (element) => element == Water
change W () => new Water()
```

## TodeSplat 3 (current version)
* Changed how symmetries get selected. Symmetries don't reroll per rule anymore. Instead, one symmetry is chosen for the entire event.

## SpaceTode (planned changes)
This version works so differently that I decided to give it a new name.<br>
TodeSplat will be left forever as TodeSplat 3 for legacy purposes.<br>
Check out the [documentation](../SpaceTode-Documentation) for SpaceTode.<br>
[This video](https://youtu.be/6UKv2yC-E3E) covers a lot of the changes.<br>
Here are some of them:<br>
* Removed Super Symmetries (a feature that let you construct 3D diagrams). Now, all diagrams must be 2D only.<br>
* Removed dynamic element arguments. Replaced by `arg` keyword.<br>
* Removed rule labels (eg: `xyz`, `0.3`, `side`). Replaced with instructions, eg: `any(xyz)`, `maybe(0.3)`, `pov(side)`.
* `ruleset` keyword removed. Replaced with `mimic` instruction, eg: `mimic(Sand)`
* Removed `rule` keyword. Rules are now automatically parsed.
* Replaced `action` keyword with `action` control structure.
* Whitespace is now more significant due to rules not needing to be inside brace brackets. The lexer is stricter on what whitespace is allowed. Inside a file, the first use of meaningful indentation determines the indentation of the whole file. eg: If you use 1 tab to indent, all other lines must be indented with tabs. If you use 2 spaces, all lines must use 2 spaces. etc... TodeSplat will refuse to transpile if an element has inconsistent whitespace.
```
element Sand {

    @ => _
    _    @

    any(xz) {
        @  => _
        #_    #@
    }

}
```
