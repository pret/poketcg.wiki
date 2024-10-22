The energy burst effect, as seen in Gardevoir (EX Ruby and Sapphire 7/109) deals damage to the defending pokemon equal to the number of energy attached to both active pokemon. This effect is easy to do, as it is just a slight reworking of the already existing Psywave code. 

1) First, go to Effect Commands and write the following somewhere within it:

```
        EnergyBurstEffectCommands:
	dbw EFFECTCMDTYPE_BEFORE_DAMAGE, EnergyBurstEffect
	dbw EFFECTCMDTYPE_AI, EnergyBurstAIEffect
```

2) Next, go to effect functions and find some space. We will be using the Psywave effect function (does 10x per defending pokemon's energy), then attaching a Psychic effect code within SwapTurn labels. This means it will count the number of your opponent's active pokemon's energy, then yours, sum them up and do 10 damage for each. We also need to get the AI to calculate the damage it would do, so add a simple call to the function and set the AI's damage expectations. 

```
EnergyBurstEffect:
        call GetEnergyAttachedMultiplierDamage ; this is the Psywave code
	ld hl, wDamage
	ld [hl], e
	inc hl
	ld [hl], d ; it ends here, with 10x per opp's energy stored in [hl]
	call SwapTurn ; by using SwapTurn, the attack's effect targets your active mon's energies
	call GetEnergyAttachedMultiplierDamage ; this is the Psychic code, which is very similar
	ld hl, wDamage 
	ld a, e
	add [hl] ; ... But in here, it is able to add the damage from the previous function to this function
	ld [hli], a ; similar to how Psychic already adds +10x energies to a base damage
	ld a, d ; but in this case, the 'base damage' is defined in this function
	adc [hl]
	ld [hl], a
	call SwapTurn
	ret

EnergyBurstAIEffect:
        call EnergyBurstEffect
	jp SetExpectedAIDamage
```

3) In Cards, there is one last thing we have to do to get the AI to understand the attack. In the Flags section of the Energy Burst attack, write

```diff

        db NONE ; flags 1
+       db ATTACHED_ENERGY_BOOST ; flags 2
	db NONE ; flags 3
+       db MAX_ENERGY_BOOST_IS_NOT_LIMITED
```

And that's all. Create the appropriate text and text offsets, give it an animation, and the attack is ready. 