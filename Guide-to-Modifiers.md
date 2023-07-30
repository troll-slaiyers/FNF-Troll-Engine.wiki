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

https://github.com/riconuts/troll-engine/assets/12458328/5d47eadf-2bc9-42ea-9cfe-592705c7c0d5

Congratulations, you've written your first modfile!
Modfiles are, in the end, just lines of modifiers being queued for the most part.


### Useful resources
- [0b5vr's Flip-Invert](https://0b5vr.com/flip-invert/) gives you the exact %s to set your modifiers to for specific column swaps or reverse scrolls.
    - transformX/Y/Z and transform[column]X/Y/Z both exist to move entire columns, aswell. 
- [TaroNuke's Wow It's Made series of streams](https://www.twitch.tv/videos/321383917) goes over making a whole modfile for NotITG from start to finish. Good resource for those wanting to learn how to make modcharts
    - [Part 2](https://www.twitch.tv/videos/321386003)
    - [Part 3](https://www.twitch.tv/videos/321379794)
    - [Part 4](https://www.twitch.tv/videos/321380780)
