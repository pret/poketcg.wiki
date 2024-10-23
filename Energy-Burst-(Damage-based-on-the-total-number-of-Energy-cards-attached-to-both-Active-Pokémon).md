The Energy Burst effect, as seen in Gardevoir (EX Ruby and Sapphire 7/109) does damage to the Defending Pokémon equal to 10 times the total number of Energy cards attached to both Active Pokémon. This effect is easy to do, as it is just a slight reworking of the already existing Psywave code. 

1) First, we need to add the following code to [src/engine/duel/effect_commands.asm](../blob/master/src/engine/duel/effect_commands.asm):

```asm
EnergyBurstEffectCommands:
	dbw EFFECTCMDTYPE_BEFORE_DAMAGE, EnergyBurstEffect
	dbw EFFECTCMDTYPE_AI, EnergyBurstAIEffect
```

2) Next, we need to create the actual attack effects in [src/engine/duel/effect_functions.asm](../blob/master/src/engine/duel/effect_functions.asm). We will start by calling the Psywave effect function, which does 10 damage times the number of Energy cards attached to the Defending Pokémon). The Psychic effect function, which does 10 more damage for each Energy card attached to the Defending Pokémon, can then be used to add the bonus damage for the Attacking Pokémon's attached Energy cards as long as we call the function inside a pair of `SwapTurn`. We also need to get the AI to calculate the damage it would do, so add a simple call to the function and set the AI's damage expectations. 

```asm
EnergyBurstEffect:
        call PsywaveEffect
	; wDamage = 10x the number of Energy cards that are attached to the Defending Pokémon
	call SwapTurn ; by using SwapTurn, the attack's effect targets your Active Pokémon instead of the opponent's
	call Psychic_DamageBoostEffect
	jp SwapTurn

EnergyBurstAIEffect:
	call EnergyBurstEffect
	jp SetDefiniteAIDamage
```

3) In [src/data/cards.asm](../blob/master/src/data/cards.asm), there is one last thing we have to do to get the AI to understand the attack. In the Flags section of the Energy Burst attack, you will need to change the flags 2 byte and the effect parameter byte, like so:

```diff
	db NONE ; flags 1
+	db ATTACHED_ENERGY_BOOST ; flags 2
	db NONE ; flags 3
+	db MAX_ENERGY_BOOST_IS_NOT_LIMITED
```

And that's all. Create the appropriate text and text offsets, give it an animation, and the attack is ready. 