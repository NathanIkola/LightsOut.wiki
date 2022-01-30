## DetectPawnRoomChange
Patched Type | Patched Method | Call Frequency
--- | --- | ---
Pawn | Tick | Every tick

### Description
This patch has two parts: a prefix that runs at the beginning of a tick and saves the room a pawn is in, and a postfix that runs at the end of a tick to see if the pawn's room changed during that tick.

While this patch runs every tick, the vast majority of the time it exits after doing a couple trivial comparisons. The only time this patch does anything intensive is when the pawn changes rooms, which is exactly what we want.

---

## DisbaleLightGlowOnSleep
Patched Type | Patched Method | Call Frequency
--- | --- | ---
Toils_LayDown | LayDown | Every time a pawn lays down for any reason (_including downs_)

### Description
This patch takes advantage of how toils utilize callbacks in RimWorld. It starts out by adding an anonymous function to the toil's pre-init action list:
```cs
__result.AddPreInitAction(() =>
{
    Pawn pawn = __result.actor;
    Room room = pawn?.GetRoom();

    // check if the pawn should turn off the light
    if (!(room is null) && ModResources.ShouldTurnOffAllLights(room, pawn)
        && pawn.jobs.curDriver.asleep)
        ModResources.DisableAllLights(room);

    // turn off the lights when the pawn leaves their bed
    __result.AddFinishAction(() => 
    {
        ModResources.EnableAllLights(pawn.GetRoom());
    });
});
```
Why would we need to add this code to the pre-init action list instead of just running it as part of the patch? We do this because this patch hooks into when the toil is being created, meaning it hasn't been assigned to a pawn yet. This means that `__result.actor` will always be `null` within the patch. By putting this code within the pre-init action list we can defer calling this code until after the toil gets assigned to a pawn,

With that out of the way - what is this snippet actually doing? In essence, it pretty much just disables all of the lights in the room if a pawn is going to sleep, if appropriate. It also adds a finish action to take advantage of the same trick as above: the finish action gets called whenever the toil ends (either because it's complete, or because it was cancelled). In that anonymous function we simply re-enable all of the lights in the room.

Notice that the pawn will _always_ turn the lights on when they get up, even if they weren't sleeping when they first laid down. This is intentional, and it's required to make sure a pawn doesn't end up awake in a dark room.

Similarly, this next section of code performs a similar purpose:
```cs
Action tickAction = __result.tickAction;

__result.tickAction = () =>
{
    // cache the sleeping status of the pawn
    Pawn pawn = __result.actor;
    bool? asleep = pawn.jobs.curDriver?.asleep;
    
    // perform the existing tick action
    tickAction();

    // check if their status has changed
    if(asleep != pawn.jobs.curDriver?.asleep)
    {
        // if the pawn was previously asleep
        if(asleep == true)
            ModResources.EnableAllLights(pawn.GetRoom());
        else if (asleep == false)
            ModResources.DisableAllLights(pawn.GetRoom());
    }
};
```
The above code works similarly to the previous snippet, but differs in one important way: a toil's tick action is **not** a list, meaning there can be only one tick action for a toil. Since each toil has a meaningful tick action we can't just overwrite it with one of our own. Even worse, we need to keep track of whether or not the pawn's sleeping status changed during a tick, which would require a pre-tick action and a post-tick action to accomplish, which don't exist.

However, we can take advantage of this tick action to do what we want. The first line in the above snippet caches the current tick action for the toil - in this case that's the code that makes the Zzz appear above your pawn, among other things. We then overwrite the toil's tick action with a new anonymous function: this new function performs some "pre-tick" actions, calls the old tick action, then performs some "post-tick" actions once that's done. This allows us to hijack the toil's tick action to perform some other things that we want it to do.

One final note about the above code: `asleep` is a _nullable_ bool, so the `else if (asleep == false)` line might seem a little redundant, but it can't be replaced by a simple `else` without causing unintended side effects when `asleep` is null.

---

## DisableLightGlowPatch
Patched Type | Patched Method | Call Frequency
--- | --- | ---
CompGlower | ShouldBeLitNow | Every tick

### Description
This patch is very simple: it checks if a glower is disabled, and if so, forces the result of this getter to return false. If the glower is not disabled it does not change the output of this getter.

---

## FixBuildingsOnPawnSpawn
Patched Type | Patched Method | Call Frequency
--- | --- | ---
Pawn | SpawnSetup | Every time a pawn is spawned

### Description
This patch fixes oddities that occur when a game is loaded. 

This mod causes benches to spawn into the game disabled by default; for the vast majority of cases this is the correct behavior. However, when loading from a save a pawn could be in the middle of a job, meaning the bench should **not** be disabled. This patch checks if the pawn should turn a bench back on when they load.

Additionally it also performs a double check on the lights in a room for sleeping pawns to make sure that once the game loads, all the lights are in their correct state.