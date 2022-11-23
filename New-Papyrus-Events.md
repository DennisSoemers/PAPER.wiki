New events exposed by this plugin are automatically called when appropriate. There is no need to write any `import` statements. It is sufficient to simply write an implementation for any event you would like to respond to in your scripts.

## Table of Contents
* [OnHit Events](#onhit-events)
  * [OnImpact](#onimpact)
* [Equip Events](#equip-events)
  * [OnSpellEquipped](#onspellequipped)
  * [OnSpellUnquipped](#onspellunequipped)
  * [OnShoutEquipped](#onshoutequipped)
  * [OnShoutUnquipped](#onshoutunequipped)

---

## OnHit Events

The following events are closely related to [the standard OnHit event](https://www.creationkit.com/index.php?title=OnHit_-_ObjectReference) that is available in Papyrus by default.

### OnImpact

```papyrus
Event OnImpact(ObjectReference akAggressor, Form akSource, Projectile akProjectile, bool abPowerAttack, bool abSneakAttack, bool abBashAttack, bool abHitBlocked)
```

- This event can be implemented in [ObjectReference](https://www.creationkit.com/index.php?title=ObjectReference_Script) scripts, or in [ActiveMagicEffect](https://www.creationkit.com/index.php?title=ActiveMagicEffect_Script) scripts (where the Active Magic Effect would be running on the target that gets hit) or [ReferenceAlias](https://www.creationkit.com/index.php?title=ReferenceAlias_Script) scripts (where the alias would be pointing to the target that gets hit).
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
- Included as of version 1.0.0.

---

## Equip Events

The following events are related to (un)equipping things in the game.

### OnSpellEquipped

```papyrus
Event OnSpellEquipped(Spell akSpell, ObjectReference akReference)
```

- This event can be implemented in [ObjectReference](https://www.creationkit.com/index.php?title=ObjectReference_Script) scripts, or in [ActiveMagicEffect](https://www.creationkit.com/index.php?title=ActiveMagicEffect_Script) scripts (where the Active Magic Effect would be running on the target that gets hit) or [ReferenceAlias](https://www.creationkit.com/index.php?title=ReferenceAlias_Script) scripts (where the alias would be pointing to the target that gets hit).
- This event triggers whenever the corresponding `ObjectReference` (typically `Actor`), which is also passed into the event as the second parameter, equips a `Spell`.
- The first parameter is the `Spell` that was equipped.
- Included as of version 2.0.0.

### OnSpellUnequipped

```papyrus
Event OnSpellUnequipped(Spell akSpell, ObjectReference akReference)
```

- This event can be implemented in [ObjectReference](https://www.creationkit.com/index.php?title=ObjectReference_Script) scripts, or in [ActiveMagicEffect](https://www.creationkit.com/index.php?title=ActiveMagicEffect_Script) scripts (where the Active Magic Effect would be running on the target that gets hit) or [ReferenceAlias](https://www.creationkit.com/index.php?title=ReferenceAlias_Script) scripts (where the alias would be pointing to the target that gets hit).
- This event triggers whenever the corresponding `ObjectReference` (typically `Actor`), which is also passed into the event as the second parameter, unequips a `Spell`.
- The first parameter is the `Spell` that was unequipped.
- Included as of version 2.0.0.

### OnShoutEquipped

```papyrus
Event OnShoutEquipped(Shout akShout, ObjectReference akReference)
```

- This event can be implemented in [ObjectReference](https://www.creationkit.com/index.php?title=ObjectReference_Script) scripts, or in [ActiveMagicEffect](https://www.creationkit.com/index.php?title=ActiveMagicEffect_Script) scripts (where the Active Magic Effect would be running on the target that gets hit) or [ReferenceAlias](https://www.creationkit.com/index.php?title=ReferenceAlias_Script) scripts (where the alias would be pointing to the target that gets hit).
- This event triggers whenever the corresponding `ObjectReference` (typically `Actor`), which is also passed into the event as the second parameter, equips a `Shout`.
- The first parameter is the `Shout` that was equipped.
- Included as of version 2.0.0.

### OnShoutUnequipped

```papyrus
Event OnShoutUnequipped(Shout akShout, ObjectReference akReference)
```

- This event can be implemented in [ObjectReference](https://www.creationkit.com/index.php?title=ObjectReference_Script) scripts, or in [ActiveMagicEffect](https://www.creationkit.com/index.php?title=ActiveMagicEffect_Script) scripts (where the Active Magic Effect would be running on the target that gets hit) or [ReferenceAlias](https://www.creationkit.com/index.php?title=ReferenceAlias_Script) scripts (where the alias would be pointing to the target that gets hit).
- This event triggers whenever the corresponding `ObjectReference` (typically `Actor`), which is also passed into the event as the second parameter, unequips a `Shout`.
- The first parameter is the `Shout` that was unequipped.
- Included as of version 2.0.0.