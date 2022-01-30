## GenericLightPatch
Patched Type | Patched Method | Call Frequency
--- | --- | ---
Modded CompGlowers | ShouldBeLitNow | Once when the mod is loaded

### Description
The game triggers this patch when it loads LightsOut. This patch is unlike the other patches in that it performs a lot of reflection and manually patches the ShouldBeLitNow property of a modded glower to be affected by the DisableLightGlowPatch patch that affects the vanilla glower.

You'll see output from the mod telling you what it's patching as a modded glower via console output in the form of `[LightsOut] patching <mod_namespace> - <glower_type> to count as a glower`.