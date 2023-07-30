# Acceleration
These modifiers change how notes accelerate towards the receptors. This lets you have notes that speed up/slow down as they come towards the receptors

## Brake
Notes start fast, but slow down as they get close to the receptors.

Quirks: Going over 100% can result in notes overshooting the receptors

ModName: `brake`

https://github.com/riconuts/troll-engine/assets/12458328/d4794240-f1ec-42f5-bad2-ba907e8b0c10


## Boost
Notes start slow, but speed up as they get close to the receptors.

Quirks: Going over 100% may result in notes undershooting at the bottom

ModName: `boost`

https://github.com/riconuts/troll-engine/assets/12458328/92918b68-27b9-419a-a13e-0e863b9e4657

## Wave
Notes slow down in the middle, then speed up towards the receptors.

ModName: `wave`

https://github.com/riconuts/troll-engine/assets/12458328/782eeef6-064f-480c-b321-cda4185ec7a8

Submods:
### WavePeriod
Affects how many times the notes slow down. Positive values increase the period (the notes slow down less times) and negative values decrease the period (slow down more times)

Quirks: Setting this to -100% disables Wave entirely

ModName: `wavePeriod`