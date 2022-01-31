## Conditional Mod Compatibility
#### _(aka why I made this complicated mod compatibility system)_
Players being able to freely choose which mods to play with presents a serious concern: how can I ensure compatibility with other mods that might affect how my mod works? This sounds trivial on the surface - add an extra null check here, an XML patch there and you're good to go, right?

_Wrong._

Take the Wall Lights mod, for example. They utilize a Building that sits in a wall. Why's that a problem? In RimWorld, a building may (trivially) belong to exactly one room; any building (such as a wall) that divides two rooms will thusly "belong" to one of these rooms and not the other. A Wall Light divides two rooms, and sometimes it does not belong to the room you'd expect it to; as such, it would sometimes work out that a Wall Light would only turn on when you walked into an adjacent room instead of the one it was actually in.

What's the fix to that? The fix on my end would be to patch the Wall Light building and say that the room it's a part of isn't the one the game says, but the one directly in front of it. This is extremely easy to do, we just put this code:
```cs
Room realRoom = RegionAndRoomQuery.RoomAt(light.Position + light.Rotation.FacingCell, light.Map);
```
in the getter for `Building.GetRoom`, then make sure it's the wall light before doing it, like so:
```cs
private static Postfix(Building __0, ref Room __result)
{
    if (__0 is null) return;
    if (__0.GetType().Name == "WallLight")
        __result = RegionAndRoomQuery.RoomAt(__0.Position + __0.Rotation.FacingCell, __0.Map);
}
```

Cool, that's all fixed, on to the next mod, right?

_Wrong again._

While in this case it might be pretty harmless, we probably only want to apply this patch if the Wall Lights mod is actually _installed_, not just arbitrarily. This will help with performance for folks that don't use that mod.

Additionally, imagine if the solution was to patch their mod to get it to work instead of patching something vanilla in RimWorld: you'd be required to have their mod as a dependency, because if the player didn't have that mod you'd be patching a type that doesn't exist in the game, which isn't gonna work out for you.

So what's a dev to do? Well, how about we patch the mod _if and only if_ it's actually loaded in the game? To facilitate this exact thing, I made the following system for my mod.

---

## How it Works
### ModCompatibilityManager
This is the big kahuna; it does all the heavy lifting. It contains a list of ICompatibilityPatches to attempt to execute when the game starts (it's also the first thing you'll see inside the class). It takes the information that the compatibility patches specifies and tries to find in-game types that match, then applies the Harmony patches to those types. This means that you can patch a type without adding the other mod's assembly as a reference, which comes with the added benefit of never needing to worry about binary breaks on their mod - so long as the functionality you patch is unchanged, they can update to their heart's content without causing any issues here.

### ICompatibilityPatch
This class is very simple: it contains a CompatibilityPatchName field that is the moniker it uses in the console when it logs; a TargetMod field, which you can use to specify the mod that causes this patch to get applied; and a GetComponents method that returns the list of changes this compatibility patch actually takes if it gets applied.

### ICompatibilityPatchComponent
**_and its friend ICompatibilityPatchComponent&lt;TypeName&gt;_**  
This is the part of the compatibility chain that actually tells the ModCompatibilityManager what to patch. This class has some more meaningful information in it from a patching perspective:
Field | Purpose
--- | ---
TypeNameToPatch | The type name that you want to patch
TargetsMultipleTypes | Whether or not this patch should end up applied to multiple types
TypeNameIsExact | Only matches to a type with _exactly_ the correct name
CaseSensitive | Take case differences into account when matching the name
ComponentName | The moniker this component goes by for logging

Additionally, I added an overload of this interface that allows you to skip out on entering some of this information for types that you do have available in the mod (useful for patching this mod based on the presence of other mods). You do this by specifying a template type on ICompatibilityPatchComponent; it will automatically grab the TypeNameToPatch, TargetsMultipleTypes, and TypeNameIsExact for you so you only need to fill out the ComponentName field and GetPatches method.

---

## How it Looks in Practice
Continuing with our Wall Lights example from above, here's how the ICompatibilityPatch might look:
```cs
public class WallLightCompatibilityPatch : ICompatibilityPatch
{
    public override string CompatibilityPatchName => "Wall Lights";
    public override string TargetMod => "Wall Light";

    public override IEnumerable<ICompatibilityPatchComponent> GetComponents()
    {
        return new List<ICompatibilityPatchComponent>() { new PatchIsInRoomForWallLights() };
    }
}
```
and the subsequent component:
```cs
public class PatchIsInRoomForWallLights : ICompatibilityPatchComponent
{
    public override string ComponentName => "Patch IsInRoom for Wall Lights";
    public override string TypeNameToPatch => "Rooms";
    public override bool TargetsMultipleTypes => false;
    public override bool TypeNameIsExact => true;

    public override IEnumerable<PatchInfo> GetPatches(Type type)
    {
        PatchInfo patch = new PatchInfo();
        patch.method = GetMethod(typeof(Rooms), nameof(Rooms.GetRoom));
        patch.patch = GetMethod<PatchIsInRoomForWallLights>(nameof(GetRoomPatch));
        patch.patchType = PatchType.Postfix;

        return new List<PatchInfo>() { patch };
    }

    private static void GetRoomPatch(Building __0, ref Room __result)
    {
        if (__0 is null || __0.GetType().Name != "WallLight") 
            return;
        __result = RegionAndRoomQuery.RoomAt(__0.Position + __0.Rotation.FacingCell, __0.Map);
    }
}
```

If you wanted to add a prefix _and_ a postfix in one component you would simply return a second PatchInfo object in GetPatches. Once that's all written out, you'd simply add your compatibility patch to the manager's list and it would take care of the rest!

---

## Why Do You Pass in Type?
The astute among you may have noticed that GetPatches takes a parameter of type Type. Even weirder, in the example above I didn't even reference that parameter at all - so why's it there?

There are cases where you want to patch types that you actually don't know about in advance, but that match some predicate. An example of this is the ModGlowerCompatibilityPatch for my mod, which patches modded CompGlower objects that I don't know the name of (primarily VE/Wall Light offset glowers). The PatchInfo object you emit from GetPatches requires a MethodInfo object, which necessarily requires you to know the type you are patching; to facilitate this need, I pass in the type that's going to be patched so that if you need that to get the method you want to patch, you have it.