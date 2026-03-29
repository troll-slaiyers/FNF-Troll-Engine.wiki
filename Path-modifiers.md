Path modifiers change how the notes move towards the receptors, alongside sometimes changing the receptor positions too (i.e Drunk)

## Drunk
Moves the notes and receptors in a shifting sine wave. Variants exist for the Y and Z axis, targeting specific columns, and tangent.

ModNames: `drunk`, `drunkY`, `drunkZ`, `drunk0`, `drunkY0`, `drunkZ0`, `drunkTan`, `drunkYTan`, `drunkZTan`, `drunkTan0`, `drunkTanY0`, `drunkTanZ0`

https://github.com/riconuts/troll-engine/assets/12458328/4e6cdc87-8035-4557-953e-16be56b68b31

SubMods:

### DrunkOffset
Shifts the phase of the wave for each column after the first.

ModNames: `drunkOffset`, `drunkYOffset`, `drunkZOffset`

### DrunkPeriod
Alters the period of the wave. Positive values decrease the period, while negative values increase it.

Notes: -100% makes the notes stop moving, but the columns will still move.

ModNames: `drunkPeriod`, `drunkYPeriod`, `drunkZPeriod`

### DrunkSpeed
Speeds up the drunk effect by a multiplier. Positive numbers increase the speed, and negative numbers decrease it. (-100% disables the effect, 100% is 2x the speed)

ModNames: `drunkSpeed`, `drunkYSpeed`, `drunkZSpeed`

## Schmovin' Drunk
Moves the notes and receptors in a shifting sine wave, but with a slightly different algorithm from the Schmovin' modchart framework. Variants exist for the Y and Z axis and targeting specific columns.

ModNames: `schmovindrunk`, `schmovindrunkY`, `schmovindrunkZ`

https://github.com/user-attachments/assets/dd925f6a-1b8f-478d-a64e-2e8666082746

Has the same submods as drunk, just with schmovin prefixed. They function in the same way.


## Digital
Moves the notes in a stepped, blocky-looking sine wave. Has a variant for the Z axis. 

ModNames: `digital`, `digitalZ`

https://github.com/user-attachments/assets/727167dd-d0cb-4a03-87f7-6376983a0440

SubMods:
### DigitalSteps
Affects how 'blocky' the sine wave looks by changing how many steps there are. More steps = less blocky

### DigitalOffset
Shifts the phase of the wave.

### DigitalPeriod
Alters the period of the wave.

## Bounce
Notes bounce to the right as they come towards the receptor. Has a Z variant.

ModName: `bounce`

https://github.com/riconuts/troll-engine/assets/12458328/69d48da0-6201-4f6f-946a-d7d6d328fb29

SubMods:
### BounceOffset
Offsets the phase of the bounce.

ModName: `bounceOffset`

### BouncePeriod
Affects the period of the bouncing. Positive numbers increase the period, while negative numbers decrease it. -100% disables the effect.


## XMode
Notes move horizontally as they move vertically to create an X shape.

Note: Higher values make them appear to move faster, alongside being at steeper angles.

https://github.com/user-attachments/assets/91e34512-7ac6-438c-930e-631020022a26

TODO: add submods and more detail for the next mods

## Tornado
Notes move as if they're in a tornado as they move towards the receptor.

ModName: `tornado`

https://github.com/riconuts/troll-engine/assets/12458328/50a9ade2-9150-4885-b432-7a2cc54d698c

## Bumpy
Notes move back and forth on the Z-axis as they move towards the receptor. Variants exist for the X and Y axis.

ModName: `bumpy`, `bumpyX`, `bumpyY`

https://github.com/riconuts/troll-engine/assets/12458328/c16812b5-419b-491a-9c72-3dffe487abca




## Zigzag
Notes move left to right in a zigzag as they scroll. Has a Z variant.

https://github.com/user-attachments/assets/1adead48-afce-4fdb-bcd3-308d6f9438e2

## Sawtooth
Notes move in a sawtooth wave as they scroll.

https://github.com/user-attachments/assets/c4112c44-2335-42cb-9ec7-30f99a3d871e


## Square
Notes move in a square wave as they scroll. 

https://github.com/user-attachments/assets/9d20854d-c159-4070-8418-751a20ad435c


