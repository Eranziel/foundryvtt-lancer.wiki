## Overview
Automation is generally defined as the in-system functionality to automatically pick up changes to actors/items and act on them, or automatically make changes to actors/items based off not-directly-related actions.

For example, deducting structure when rolling on the structure, or automatically detecting when HP goes to 0 or below then automatically rolling on the structure table


## Controls

There will be 3 levels of controls for automation:
1. Master "Off Switch" in System Options
2. Grouped off switches for features. Will not be at a function-level, but (for example) disable all weapon damage automatically applying, automatically rolling on tables, etc
3. Function-level off switches within an "options" object. Primarily meant for macro-level overrides.

## Current Implementations
* Structure and Stress rolling
  * Requires running a macro to roll
  * Default setting examines current HP/heat first. If HP is below 0, max HP is added and 1 structure is deducted. Similarly, if heat is above max, max heat is subtracted and 1 stress is deducted. Then, structure/stress 
  * Turning off the "Automatic Structure/Stress" setting will prevent the macros from modifying HP, heat, structure, or stress, instead just rolling for the current value of structure/stress.
* Overcharge rolling
  * Turning off the "Auto-Apply Overcharge Heat" setting will cause the overcharge macro to not add heat to the actor. The macro will still state in chat how much heat should be added.
* Overkill rolling
  * Turning off the "Auto-Apply Overkill Heat" setting will prevent overkill weapons from automatically adding heat to the actor. The macro will still state in chat how much heat should be added from a given attack.