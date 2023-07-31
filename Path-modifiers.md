# Path modifiers
Path modifiers change how the notes move towards the receptors, alongside sometimes changing the receptor positions too (i.e Drunk)

## Drunk
Moves the notes and receptors in a shifting sine wave. Variants exist for the Y and Z axis.

ModNames: `drunk`, `drunkY`, `drunkZ`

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

## Bounce
Notes bounce to the right as they come towards the receptor.

ModName: `bounce`

https://github.com/riconuts/troll-engine/assets/12458328/69d48da0-6201-4f6f-946a-d7d6d328fb29

SubMods:
### BounceOffset
Offsets the phase of the bounce.

ModName: `bounceOffset`

### BouncePeriod
Affects the period of the bouncing. Positive numbers increase the period, while negative numbers decrease it. -100% disables the effect.

## Tornado
Notes move as if they're in a tornado as they move towards the receptor.

ModName: `tornado`

https://github.com/riconuts/troll-engine/assets/12458328/50a9ade2-9150-4885-b432-7a2cc54d698c


## Bumpy
Notes move back and forth on the Z-axis as they move towards the receptor. Variants exist for the X and Y axis.

ModName: `bumpy`, `bumpyX`, `bumpyY`

https://github.com/riconuts/troll-engine/assets/12458328/c16812b5-419b-491a-9c72-3dffe487abca


TODO: finish later