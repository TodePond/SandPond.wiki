# Space
```js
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
```js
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
# Move Right and Up
```
@_ => _@

_    @
@ => _
```
```js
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
    const given1Result10 = given1(space10, atom10)

    const passedDiagram0 = given0Result00 && given1Result10
    if (passedDiagram0) {

        // change _
        const newAtom00 = change0()
        SPACE.setAtom(space00, newAtom00)

        // change @
        const newAtom10 = change1(self)
        SPACE.setAtom(space10, newAtom10)
        return
    }

    // given _
    const space01 = sites[0][1]
    const atom01 = space01? space01.atom : undefined
    const given1Result01 = given1(space01, atom01)

    const passedDiagram1 = given0Result00 && given1Result01
    if (passedDiagram1) {

        // change _
        const newAtom00 = change0()
        SPACE.setAtom(space00, newAtom00)

        // change @
        const newAtom01 = change1(self)
        SPACE.setAtom(space01, newAtom01)
        return
    }

}
```
# Maybe Move Right
```
maybe(1/3) @_ => _@
```
```js
const maybe0 = 1/3

const given0 = (self, atom) => self == atom
const given1 = (space, atom) => space && !atom

const change0 = () => undefined
const change1 = (self) => self

const behave = (self, space00, sites) => {

    const maybe0Result = Math.random() < maybe0

    if (maybe0Result) {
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

}
```
# Maybe Move Right and Up
```
maybe(1/3) @_ => _@

_    @
@ => _
```
```js
const maybe0 = 1/3

const given0 = (self, atom) => self == atom
const given1 = (space, atom) => space && !atom

const change0 = () => undefined
const change1 = (self) => self

const behave = (self, space00, sites) => {

    const maybe0Result = Math.random() < maybe0

    if (maybe0Result) {
        
        // given @
        var atom00 = space00.atom
        var given0Result00 = given0(self, atom00)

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

    if (!maybe0Result) {
        // given @
        var atom00 = space00.atom
        var given0Result00 = given0(self, atom00)
    }

    // given _
    const space01 = sites[0][1]
    const atom01 = space01? space01.atom : undefined
    const given1Result01 = given1(space01, atom01)

    const passedDiagram1 = given0Result00 && given1Result01
    if (passedDiagram1) {

        // change _
        const newAtom00 = change0()
        SPACE.setAtom(space00, newAtom00)

        // change @
        const newAtom01 = change1(self)
        SPACE.setAtom(space01, newAtom01)
        return
    }

}
```
# Double Maybe
```
maybe(1/3) @_ => _@

maybe(1/2) {
    _    @
    @ => _
}
```
```js
const maybe0 = 1/3
const maybe1 = 1/2

const given0 = (self, atom) => self == atom
const given1 = (space, atom) => space && !atom

const change0 = () => undefined
const change1 = (self) => self

const behave = (self, space00, sites) => {

    const maybe0Result = Math.random() < maybe0
    if (maybe0Result) {
        
        // given @
        var atom00 = space00.atom
        var given0Result00 = given0(self, atom00)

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

    const maybe1Result = Math.random() < maybe1
    if (maybe1Result) {
        if (!maybe0Result) {
            // given @
            var atom00 = space00.atom
            var given0Result00 = given0(self, atom00)
        }

        // given _
        const space01 = sites[0][1]
        const atom01 = space01? space01.atom : undefined
        const given1Result01 = given1(space01, atom01)

        const passedDiagram1 = given0Result00 && given1Result01
        if (passedDiagram1) {

            // change _
            const newAtom00 = change0()
            SPACE.setAtom(space00, newAtom00)

            // change @
            const newAtom01 = change1(self)
            SPACE.setAtom(space01, newAtom01)
            return
        }
    }

}
```