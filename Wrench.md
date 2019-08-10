The wrench - like every other incarnation of it in modded Minecraft - is an item that is able to rotate blocks when right-clicking.

## Obtaining
***
### Crafting

## Usage
***
When right-clicking on a block that can face in multiple directions, the wrench will rotate it. Additionally, it will also switch stairs, slabs, and trap doors between the top and bottom halves of the block.

## Mod Compatibility
***
If your block is an instance of (or extends) `PillarBlock`, `TrapdoorBlock`, `SlabBlock`, `StairsBlock`, `SignBlock`, `PistonBlock`, `FacingBlock`, or `DispenserBlock`, a `WrenchInteraction` will automatically be registered for your block. If no interaction is present for your block, the wrench will default to calling `Block#rotate()`.

You can register your own `WrenchInteraction` for your block by calling `Wrench#registerInteraction()`.