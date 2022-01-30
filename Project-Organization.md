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
This is the real meat and potatoes of my mod, where I keep all of my C# patches. I think the subsequent namespaces within Patches are fairly self-explanatory, with the exception of Legacy and ModCompatibility.

### [ThingComps](#thingcomps-1)
This is where I keep all of the ThingComps my mod adds. You can think of ThingComps as a way to add your own data to a RimWorld Thing and let it persist through saves.

---

## Boilerplate
### ModSettings.cs
This file is pretty much just responsible for loading the mod into the game and tracking a user's settings. If you want to add more settings, you'd just add another `Settings.GetHandle` function call in `SettingsChanged` and a new static field that exposes what the user chose. All of the rest is handled for you automatically.

## Common
### ModResources.cs
This file is a mess and I apologize. It started out pretty small and then slowly grew to be a little too big. At some point I hope to get around to factoring things out into more specific files so it isn't so tough to look through.

This is the file that houses most of the business logic for how my mod decides what to affect and when. The patches in my mod are pretty much just consumers of these functions, which keeps them all in a singular location and easy to make updates to. The functions in here are named pretty well and have function headers that give a little context, so their purposes should be pretty easy to understand (their code, perhaps not as much).

The static fields on this class are another story. Here are some important/weird ones:  
Member Field | Purpose 
--- | ---
BuildingStatus | Keeps track of whether a particular building is enabled or disabled. It's a dictionary to enable O(1) lookup time since this will be referenced every tick by every CompPowerTrader in the game.
Memoized* and friends | Not misspelled. These fields cache previously computed values for certain semi-expensive operations so that we only have to pay for doing it one time.
LightNamesMustInclude | This is dirty but functional. It's a list of keywords to use when filtering out defs that _look like_ lights, but actually aren't.
CompatibilityPatches | "Visual Studio says 0 References, what's the deal?" This is used to simply keep track of what mod compatibility patches I have active. If you create a new compatibility patch using my `IModCompatibilityPatch` framework you'll want to `new` one of your patches here so it takes effect.
CompGlowers | This is a list of types that will be treated like the vanilla CompGlower - I think it's really only used by the Legacy Generic LightPatch and hopefully it goes away at some point in the future.

## Gizmos
There's really nothing to talk about here. My KeepOnGizmo is a pretty succinct example of how you can get into gizmos, but it doesn't do too much.

## Patches
Too much to discuss in this section - check out the individual patch sections in the sidebar for good info.

## ThingComps
Again, nothing really to see here except for the comp's `PostExposeData` method, which takes care of saving and loading the data you put in there via the `Scribe_Values.Look` function call. Notably, your additional ThingComps are probably going to require an XML patch to get them on their Things automatically. See my [BuildingGizmoPatch.xml](https://github.com/NathanIkola/LightsOut/blob/master/Patches/BuildingGizmoPatch.xml) in the XML Patches directory of the mod for an example of what that might look like.