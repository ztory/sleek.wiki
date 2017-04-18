## Sleek + CSS brief explanation
Sleek classes and interfaces below outline basic UI hierarchy in Sleek.
A simplified explanation of a Sleek-instance is that it knows how to draw itself and can react to touch-input, for example a Button with text that does something when you click it.
The CSS functionality is contained in the `SleekElement` and `CSSblock` classes.

### UI Interface / Protocol
- [Sleek](https://github.com/ztory/sleek/blob/master/sleek_module/src/main/java/com/ztory/lib/sleek/Sleek.java)
- [SleekParent](https://github.com/ztory/sleek/blob/master/sleek_module/src/main/java/com/ztory/lib/sleek/SleekParent.java)
### Base UI implementation classes
- [SleekBase](https://github.com/ztory/sleek/blob/master/sleek_module/src/main/java/com/ztory/lib/sleek/base/SleekBase.java)
- [SleekBaseComposite](https://github.com/ztory/sleek/blob/master/sleek_module/src/main/java/com/ztory/lib/sleek/base/SleekBaseComposite.java)
- [SleekElement](https://github.com/ztory/sleek/blob/master/sleek_module/src/main/java/com/ztory/lib/sleek/base/element/SleekElement.java)
### CSS Interface with supported CSS properties
- [CSSblock](https://github.com/ztory/sleek/blob/master/sleek_module/src/main/java/com/ztory/lib/sleek/base/element/css/CSSblock.java)