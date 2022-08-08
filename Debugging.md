## Debugging LightsOut
One of the tools I built for debugging my mod was my custom logger. Sometimes it's nice to have a lot of detailed debug information, and other times it gets in the way of the information you're looking for. Previously I addressed this by splitting my messages up into "debug" and "spam" messages to help keep debugging under control. However, I often found myself needing both categories enabled, which defeated the purpose.

To fix this, I made my logger take _keys_ that describe the message being logged. You can enter any key you'd like in the mod settings under the "Debug message keys" setting, and any message logged with that key will be then be logged to the console. This allows you to single out the information you're looking for and encourages me to do more logging in the code, which should help debugging later on.

## Possible Message Keys
Below is a table of all of the currently used debug message keys. They're case-insensitive. Any of the "Yes" entries in the table below should do almost no logging and are harmless to have on at all times. Only Mods and Error are on by default.

Key | Description | Should You Enable This?
--- | --- | ---
All | All debug messages | Please don't do this
Info | Any informational message logged | No; most messages are tagged as info
Warning | Any warning message logged | Yes
Error | Any error message logged | Yes
Assert | Any debug assertion failure | Yes
Mods | Any message related to mod compatibility | Yes
Lights | Any message related to working with lights | No; logs when any light is flicked
Comps | Any message related to custom Comps | Yes
Settings | Any message related to changing settings | No; it's mostly useless
Glowers | Any message related to working with glowers | Yes
Patches | Any message related to errors within a patch | Yes

#### Note
_You can add "!" immediately before a key to specify that you don't want to see those messages: "all !info" would show all messages except ones with the "info" tag applied to them._