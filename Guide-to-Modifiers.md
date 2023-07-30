### Guide to Modifiers
Want to learn how to spice up the gameplay? Wanna make the notes hide as they get closer to being hittable, or how about whole complex modfiles?
This'll help you learn what a modifier is and how they're used in Troll Engine!

### What is a modifier
A modifier, mod for short, is seperate from the Gameplay Modifiers accessible through the Story/Freeplay menus.
A modifier in this context, is something used to put effects on gameplay. This can be used to swap your scroll mid-song, move the notes to the beat, or even whole custom paths!

### How do I add modifiers to a song?
Modifiers can be added to a song through scripting! ~~And eventually through the event system but that's not done yet!~~
This is done through the engine's Modifier Manager system, available to HScript via the "modMgr" variable, which handles setting and easing modifiers, and queueing them up to be played on certain steps within a song.

A basic hscript modfile, or modchart, will look like this:
```haxe
function generateModchart(){ // Older versions of the engine may use onCountdownStarted or postModifierRegister for modchart queueing
    modManager.setPercent("sudden", 100, -1); // This sets the "sudden" modifier to 100% for all players (-1)
}
```
and a lua one will look like this:
```lua
function generateModchart()
    setPercent("sudden", 100, -1) -- This sets the "sudden" modifier to 100% for all players (-1)
end
```
When ran, this script looks like this:

![test](https://github.com/riconuts/troll-engine/assets/12458328/101048e4-03de-4f75-b6f1-e9dc9668d346)
