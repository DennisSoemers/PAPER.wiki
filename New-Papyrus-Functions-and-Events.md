PAPER exposes new functions and events for use in Papyrus scripts. This wiki provides documentation for these functions and events.

## Table of Contents
* [Functions](#functions)
  * [Resources](#resources)
* [Events](#events)
  * [OnHit Events](#onhit-events)

## Functions

All new functions at this point in time are declared in the `PAPER_SKSEFunctions` global script. This means that, in order to access them in your scripts, you may write the following `import` statement:

```papyrus
import PAPER_SKSEFunctions
```

### Resources

The following functions are related to resources (e.g. files for meshes, textures, animations, and so on), and checking whether or not they exist.

---

```papyrus
bool Function ResourceExists(String asResourcePath) global native
```

- This function can be used to determine whether or not a resource with a given path (`asResourcePath`) exists.
- Should work for loose files as well as files in BSA archives.
- Provided path should be relative to `<Skyrim installation directory>/Data/`. 
- May be useful for determining whether or not the user has meshes/textures from certain mods (e.g., armor/clothing/weapon mods) installed, even if their plugins (esp/esl/esm files) are not active (or they do not come with any).

**Example 1:** in the following example, the condition should always be satisfied, since the file that we check for is included in one of the BSA archives of the base game. Any user should have this installed.

```papyrus
if (ResourceExists("meshes/Magic/ParalyzeTargetFX.nif"))
    ; This should always run!
endIf
```

**Example 2:** in the following, where we add an extra slash in front of the path, the condition will generally not be satisfied. However, it appears that such paths (with the extra slash prepended) *do in fact work for loose files*, but not for files in BSA archives. So, if a user happens to have unpacked the BSA archive (or installed a mod with a loose file that overrides this one), the condition would be satisfied.

```papyrus
if (ResourceExists("/meshes/Magic/ParalyzeTargetFX.nif"))
    ; This may or may not run depending on whether the file exists as loose file.
endIf
```

## Events

New events exposed by this plugin are automatically called when appropriate. There is no need to write any `import` statements. It is sufficient to simply write an implementation for any event you would like to respond to in your scripts.

### OnHit Events

The following events are closely related to [the standard OnHit event](https://www.creationkit.com/index.php?title=OnHit_-_ObjectReference) that is available in Papyrus by default.

---

```papyrus
Event OnImpact(ObjectReference akAggressor, Form akSource, Projectile akProjectile, bool abPowerAttack, bool abSneakAttack, bool abBashAttack, bool abHitBlocked)
```

- This event can be implemented in [ObjectReference](https://www.creationkit.com/index.php?title=ObjectReference_Script) scripts or in [ActiveMagicEffect](https://www.creationkit.com/index.php?title=ActiveMagicEffect_Script) scripts (where the Active Magic Effect would be running on the target that gets hit).
- This event triggers in the same situations as [the standard OnHit event](https://www.creationkit.com/index.php?title=OnHit_-_ObjectReference), except:
  - It only triggers on Actors (i.e. NPCs / creatures).
  - It tries to avoid triggering more than once per frame for the same pairing of `akAggressor` + target (`self`).
    - For example, the regular `OnHit` event may trigger many times within a single frame for a single hit by a poisoned/enchanted weapon, which can [cause numerous performance issues](https://www.creationkit.com/index.php?title=User:DavidJCobb/Stack_dumping#Events_that_can_trigger_large_numbers_of_suspended_stacks). `OnImpact` will only trigger once.
    - **Note**: while the intention is to mitigate the performance issues resulting from multiple simultaneous triggers in the regular OnHit event, the solution is still not perfect. For example, when throwing a Fireball at someone, there may still be at least two triggers in rapid succession (but not in exactly the same frame): one from the spell, and one from the subsequent Explosion. So, it is still good to take steps and try to avoid running too much simultaneously in your own script (e.g., by jumping to a state that does not implement the event while processing the first trigger).
  - It does not trigger if there is no Source (`akSource == None`), no Projectile (`akProjectile == None`), *and* no bash attack (`abBashAttack == False`).
  - It does not trigger for hits by Concentration spells (because they are notorious for producing way too many event triggers).
  - It does not trigger for Touch or Self-cast spells (because I would typically not associate those with someone receiving an "impact").
  - It does not trigger for spells that are not hostile.
- All the parameters have the same meaning as in [the normal OnHit event](https://www.creationkit.com/index.php?title=OnHit_-_ObjectReference).