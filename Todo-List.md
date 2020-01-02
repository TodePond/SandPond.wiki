* Rewrite TodeSplat transpiler so that one function is produced for each element, instead of one function for each rule.
* Change random symmetry selection so that one random symmetry is chosen for an atom's whole tick, rather than a new symmetry chosen for each rule check.
* Implement `vote` keyword from SPLAT.
* Implement `check` keyword from SPLAT.
* Give the user hands in VR.
* Let the user drop atoms in VR.
* Let the user use the menu in VR.
* Flip the z-axis.
* SparkFly element.
* Make a FirstPersonPlayer element.
* Make a FoodDropper element.
* Make a Seed element that digs into Sand and grows a Plant.
* Try out implementing a generalised BuildSeed for some sort of structure.
* Let rule inputs lead into another set of rules to match.
* When an atom chooses a symmetry for that tick, make it choose the same symmetry for each rule that has the same symmetries.
* Fix mobile and touchscreen controls.
* Make the dropper place atoms on top of other atoms if it is being blocked.
* Implement a Universe class that combines separate Worlds together. ⏳ Started 24.10.19
* Implement demon horde sort.
* Add panning to camera controls.
* Try making different Worlds resolve rules in different web workers.
* Let the user change the opacity of different elements on the fly.
* Highlight elements that you hover over in the menu.
* Allow different size atoms.
* Try out managing spaces and atoms in WebAssembly.

## Done
* Make each element write its function at startup. ✔️
* Make each rule write its function at startup. ✔️
* Implement `given` keyword from SPLAT as syntax sugar over `input`. ✔️
* Implement `change` keyword from SPLAT as syntax sugar over `output`. ✔️
* Remove multiple layers of inputs - was used for mostly unintended and misleading purposes. Should be covered by chaining rules together and the `check` and `vote` keywords. ✔️
* [Minor clean up](https://app.milanote.com/1Imjt71qhPkY5L) ✔️
* Put all global functions into interface objects. ✔️
* Move functions to their appropriate files. ✔️
* ADD VR SUPPORT. ✔️ 23.11.19
* Try separating colour and visibility into different attributes. ✔️ 9.11.19
* Rename certain things to match T2Tile. eg: "neighbours" to "event window", "atomType" to "element", "axes" to "symmetries". ✔️ 11.11.19
* Implement extending inputs and outputs to combine them together. ✔️ 10.11.19
* Make a Bomb that explodes when it hits the floor. ❌ Made fireworks and gunpowder instead. 10.11.19
* Electricity element. ✔️ 9.11.19
* Make a controllable Player element. ✔️ 3.11.19
* Make a controllable SpaceShipDropper element. ✔️ 3.11.19
* Reduce scope of AtomType. ✔️ 3.11.19
* Change atom `property` keyword to atom `data` to distinguish it from element properties. ✔️ 3.11.19
* Let rules choose to allow other rules to match afterwards. ✔️ 2.11.19
* Add controls for pause, play, etc... ✔️ 31.10.19
* Add a search bar to the elements menu. ✔️ 31.10.19
* Put menu items into categories. ✔️ 31.10.19
* Make different input layers test in succession instead of at the same time. ✔️ 24.10.19
* Reduce scope of World object. ✔️ 23.10.19
* Rotate 2D mode so that it shows an upright flat plane when looking from the front. ✔️ 23.10.19
* Support multiple layers of inputs. ✔️ 16.10.19
* Make input and output arguments all named. ✔️ 15.10.19
* Implement a symmetry option that transforms a rule to all symmetries, instead of just choosing one randomly. ✔️ 13.10.19
* Fix 3D elements not working in 2D mode. ✔️ 12.10.19
* Add menu for changing mode. ✔️ 12.10.19
* Allow mode selection via URL parameters. ✔️ 12.10.19
* Add 2D Mode. ✔️ 12.10.19
* Randomise the order that spaces process in. ✔️ 12.10.19
* Implement randomness of selecting a rule. ✔️ Implemented as syntax sugar 11.10.19
* Give menu items names. ✔️ 11.10.19
* Fix Splat UI for rules that use the z-axis and negative coordinates. ❌ Replaced with source code viewer 11.10.19
* Clean up TodeSplat syntax. ✔️ globals and "chance" label helped this 11.10.19
* Add a loading screen. ✔️ 10.10.19
* Reduce scope of Atom object. ✔️ 10.10.19
* Invert how axes work to match T2Tile project. ✔️ 10.10.19
* Implement Conway's game of life in 2D and 3D. ❌ I tried it and it was rubbish because the randomness of the machine stopped it working 09.10.19
* Support custom output arguments. ✔️ 09.10.19
* Support multi-line functions in TodeSplat. ✔️ 09.10.19
* Implement TodeSPLAT language. ✔️ Needs more work 08.10.19
* Implement Res and DReg. ✔️ 02.10.19
* Implement custom Input and Output class. ✔️ 01.10.19
* Change event window from a 3x3x3 grid into three intersecting 5x5 planes. ✔️ 30.09.19
* Move event window code into its own file. ✔️ 30.09.19
