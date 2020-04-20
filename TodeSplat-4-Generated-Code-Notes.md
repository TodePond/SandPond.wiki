# Space
```
{
    atom,
    sites,
    nearSites,
    farSites,
}
```

# Event Window
`@` = `self`<br>
`.` = `sites`
```
. . . . .
. . . . .
. . @ . .
. . . . .
. . . . .
```

`@` = `self`<br>
`#` = `nearSites`<br>
`o` = `farSites`
```
o o o o o
o # # # o
o # @ # o
o # # # o
o o o o o
```

# Move Right
```
@_ => _@
```
```
const given0 = (self, atom) => self == atom
const given1 = (space, atom) => space && !atom

const change0 = () => undefined
const change1 = (self) => self

const behave = (self, space00, sites) => {

    // given @
    const atom00 = space00.atom
    const given0Result00 = given0(self, atom00)

    // given _
    const space10 = sites[1][0]
    const atom10 = space10? space10.atom : undefined
    const given1Result10 = given1(space10 , atom10 )

    const passedDiagram0 = given0Result00 && given1Result0_1
    if (passedDiagram0) {

        // change _
        const newAtom00 = change0()
        SPACE.setAtom(space00, newAtom00)

        // change @
        const newAtom10 = change1(self)
        SPACE.setAtom(space10, newAtom10)
        return
    }

}
```