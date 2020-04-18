# Space
```
{
    atom,
    sites,
}
```

# Sites
```
. . . . .
. . . . .
. . @ . .
. . . . .
. . . . .
```


```
@ => _
_    @
```
```
const given0 = (self, atom) => self == atom
const given1 = (space, atom) => space != undefined && atom == undefined

const change0 = () => undefined
const change1 = (self) => self

const behave = (self, space00, sites) => {
    const atom00 = space00.atom
    const space0n1 = sites[0][-1]
    const atom0n1 = space0n1?.atom
    const passedDiagram0 = given0(self, atom00) && given1(space0n1, atom0n1)
    if (passedDiagram0) {
        const newAtom00 = change0()
        const newAtom0n1 = change1(self)
        SPACE.setAtom(space00, newAtom00)
        SPACE.setAtom(space0n1, newAtom0n1)
    }
}
```