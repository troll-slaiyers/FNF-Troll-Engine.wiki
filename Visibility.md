# Visibility
These modifiers alter the visibility of gameplay elements.

## Alpha
Reduces the alpha of the notes, receptors and note splashes, where 100% is invisible and 0% is visible. Has column-specific variants.

ModNames: `alpha`, `alpha<column>`

https://github.com/riconuts/troll-engine/assets/12458328/96f84ca9-4e65-458d-a0af-eaabad504118

## Note Alpha
Reduces the alpha of the notes, where 100% is invisible and 0% is visible. Has column-specific variants.

ModNames: `noteAlpha`, `noteAlpha<column>`

https://github.com/riconuts/troll-engine/assets/12458328/b8e3ff0a-57d8-443f-b336-a606d57a9fbd

## Draw Distance
Sets how far up the screen a note must be before it is able to be drawn. Not used in most situations, unless an effect in a modfile needs a longer or shorter field (usually the former)

Quirks: This is multiplied by the user's Draw Distance Multiplier unless the Disable Draw Dist Multiplier mod is set to a value other than 0

ModName: `drawDistance`
Submods:
### Disable Draw Dist Multiplier
Disables the user's Draw Distance Multiplier from affecting the field's draw distance. Usually used when shortening the field, not when lengthening it.

ModName: `disableDrawDistMult`

## Dark
Hides receptors, but not note splashes. From 0% - 50%, the receptors will glow white, and then from 50% - 100% they'll fade to invisible. Has column-specific variants.

Note: Dark behaves differently here than Stepmania, as in here it has a flash.

ModNames: `dark`, `dark<column>`

https://github.com/riconuts/troll-engine/assets/12458328/fccbf404-5f63-420d-b303-837e33667e8e

SubMods: 
### Hide Dark Glow
Makes it so Dark fades from 0% - 100% with no glow, instead of from 50% - 100%

## Stealth
Hides notes. From 0% - 50%, the notes will glow white, and then from 50% - 100% they'll fade to invisible. Has column-specific variants.

ModNames: `stealth`, `stealth<column>`

https://github.com/riconuts/troll-engine/assets/12458328/8932f324-bef4-43b2-829a-efbd61bd6973

Submods:
### Hide Stealth Glow
Makes it so Stealth, Blink, Hidden and Sudden fades from 0% - 100% with no glow, instead of from 50% - 100%

### Stealth Past Receptors
When enabled, Stealth, Blink, Hidden and Sudden will continue to work, even once the notes pass the receptors.

ModName: `stealthPastReceptors`

## Sudden
Notes start invisible and appear around the middle of the field.

ModName: `sudden`

https://github.com/riconuts/troll-engine/assets/12458328/e54f9f4d-c678-498c-8d3c-90f6ed8a8214

SubMods:
### Sudden Offset
Offsets the point where notes appear when Sudden is on. Positive values move it down the screen, and negative numbers move it up.

ModName: `suddenOffset`

## Hidden
Notes start visible and disappear around the middle of the field.

ModName: `hidden`

https://github.com/riconuts/troll-engine/assets/12458328/4b63abbe-f269-487e-9f45-084b013a2325

SubMods:
### Hidden Offset
Offsets the point where notes disappear when Hidden is on. Positive values move it down the screen, and negative numbers move it up.

## Blink
The notes blink on and off. 

Quirks: The magnitude of this modifier doesn't matter. As long as it isn't 0, it's activated. 

Note: The modifier is based on song time, unlike in Stepmania, where this modifier is based on gametime. This means that this modifier can be properly used in modfiles here.

ModName: `blink`


https://github.com/riconuts/troll-engine/assets/12458328/86a4a54f-49f7-4199-98c2-62e8dac890b8

## Vanish
The notes disappear at the bottom of the field, then reappear towards the top. Called RandomVanish in StepMania, but renamed to Vanish to be in line with NotITG, especially since the column randomizing got removed.

ModName: `vanish`


https://github.com/riconuts/troll-engine/assets/12458328/5298267c-3b9e-4de8-bd50-6d4794aa4d91


