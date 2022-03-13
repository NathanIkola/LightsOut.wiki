So you want to take a look at my mod, huh? Let me show you around.

## File Structure / Namespaces
The first thing to learn is where to find what you're looking for. I tried to organize the code in a pretty self-documenting way, but just in case, here's an index of what you'll find in various namespaces (_note all of these namespaces are prefixed with `LightsOut.` in C#_).

### [Boilerplate](#boilerplate-1)
This namespace holds boilerplate code for getting my mod into RimWorld - so pretty much just the mod initialization and settings.

### [Common](#common-1)
This is where I store code that many pieces of my mod may need to share.

### [Gizmos](#gizmos-1)
This is where I keep all of the gizmos that I create. This would be things like the "Keep On" button when you click on a light that my mod affects.

### [Patches](#patches-1)
This is the real meat and potatoes of my mod, where I keep all of my C# patches.

### [ThingComps](#thingcomps-1)
This is where I keep all of the ThingComps my mod adds. You can think of ThingComps as a way to add your own data to a RimWorld Thing and let it persist through saves.

---

## Boilerplate
### ModSettings.cs
This file is pretty much just responsible for loading the mod into the game and tracking a user's settings. If you want to add more settings, you'd just add another `Settings.GetHandle` function call in `SettingsChanged` and a new static field that exposes what the user chose. All of the rest is handled for you automatically.

## Common
This namespace is home to the code that most other parts of the mod share. It's split logically by domains of control over things in the mod, having a file each for Glowers, Lights, Resources (formerly called Power), Rooms, and Table-related functions. You'll see references to these files sprinkled throughout the code, and they are great places to look if you're trying to figure out why my mod acts a specific way.

## Gizmos
There's really nothing to talk about here. My KeepOnGizmo is a pretty succinct example of how you can get into gizmos, but it doesn't do too much.

## Patches
There's really too much to discuss in this section - check out the individual patch sections in the sidebar for good info on each of the types of patches that I do.

## ThingComps
Again, nothing really to see here except for the comp's `PostExposeData` method, which takes care of saving and loading the data you put in there via the `Scribe_Values.Look` function call. Notably, your additional ThingComps are probably going to require an XML patch to get them on their Things automatically. See my [BuildingGizmoPatch.xml](https://github.com/NathanIkola/LightsOut/blob/master/Patches/BuildingGizmoPatch.xml) in the XML Patches directory of the mod for an example of what that might look like.