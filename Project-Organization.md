So you want to take a look at my mod, huh? Let me show you around.

## File Structure / Namespaces
The first thing to learn is where to find what you're looking for. I tried to organize the code in a pretty self-documenting way, but just in case, here's an index of what you'll find in various namespaces (note all of these are prefixed with `LightsOut.` in C#).

### Boilerplate
This namespace holds boilerplate code for getting my mod into RimWorld - so pretty much just the mod initialization and settings.

### Common
This is where I store code that many pieces of my mod may need to share.

### Gizmos
This is where I keep all of the gizmos that I create. This would be things like the "Keep On" button when you click on a light that my mod affects.

### Patches
This is the real meat and potatoes of my mod, where I keep all of my C# patches. I think the subsequent namespaces within Patches are fairly self-explanatory, with the exception of Legacy and ModCompatibility.

### ThingComps
This is where I keep all of the ThingComps my mod adds. You can think of ThingComps as a way to add your own data to a RimWorld Thing and let it persist through saves.