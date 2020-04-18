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

# Single Rule
```
@ => _
_    @
```
```
const given0 = (self, atom) => self == atom
const given1 = (space, atom) => space && !atom

const change0 = () => undefined
const change1 = (self) => self

const behave = (self, space00, sites) => {
    const atom00 = space00.atom
    const space0_1 = sites[0][-1]
    const atom0_1 = space0_1? space0_1.atom : undefined
    const passedDiagram0 = given0(self, atom00) && given1(space0_1, atom0_1)
    if (passedDiagram0) {
        const newAtom00 = change0()
        const newAtom0_1 = change1(self)
        SPACE.setAtom(space00, newAtom00)
        SPACE.setAtom(space0_1, newAtom0_1)
        return
    }
}
```
# Multiple Rules
```
@ => _
_    @

@  => _
#_    .@
```
```
const given0 = (self, atom) => self == atom
const given1 = (space, atom) => space && !atom
const given2 = (atom) => atom

const change0 = () => undefined
const change1 = (self) => self

const behave = (self, space00, sites) => {
    const atom00 = space00.atom
    const space0_1 = sites[0][-1]
    const atom0_1 = space0_1? space0_1.atom : undefined
    const given0Result00 = given0(self, atom00)
    const given1Result0_1 = given1(space0_1, atom0_1)
    const passedDiagram0 = given0Result00 && given1Result0_1
    if (passedDiagram0) {
        const newAtom00 = change0()
        const newAtom0_1 = change1(self)
        SPACE.setAtom(space00, newAtom00)
        SPACE.setAtom(space0_1, newAtom0_1)
        return
    }
    
    const space1_1 = sites[1][-1]
    const atom1_1 = space1_1? space1_1.atom : undefined
    const given2Result0_1 = given2(atom0_1)
    const given1Result1_1 = given1(space1_1, atom1_1)
    const passedDiagram1 = given0Result00 && given2Result0_1 && given1Result1_1
    if (passedDiagram1) {
        const newAtom00 = change0()
        const newAtom1_1 = change1(self)
        SPACE.setAtom(space00, newAtom00)
        SPACE.setAtom(space1_1, newAtom1_1)
        return
    }

}
```