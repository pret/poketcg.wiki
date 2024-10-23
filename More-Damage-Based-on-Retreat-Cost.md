This tutorial will focus on the simple, yet fun, effect of dealing damage / more damage based upon the defending pokemon's retreat cost. This one is quite simple to understand. In this first section, we will make an attack that does 10 times the defending pokemon's retreat cost, then in the next section, we will make an attack that does a base damage, then 10 more for each colorless in the defending pokemon's retreat cost.

1. This will be the attack that does 10x the defending pokemon's retreat cost. First, let's define some effect commands:

```asm

Do10PerOppRCEffectCommands:		;Does 10 damage for every * in opp's retreat cost.
	dbw EFFECTCMDTYPE_BEFORE_DAMAGE, LowKickEffect
	dbw EFFECTCMDTYPE_AI, LowKickEffect
	db  $00
```

We only have two: one for the plyer, and one for the AI to understand it. Since this effect is very simple, the AI can just call the effect like the player can. As always, name these effects however you like. 

2. Now for effect function, which for this attack is actually super easy:

```asm
LowKickEffect: 
	call SwapTurn 
	ld e, PLAY_AREA_ARENA
	call GetPlayAreaCardRetreatCost ; these commands get the DFP's retreat cost
	call SwapTurn
	call ATimes10 ; then multiplies the result by 10
	call SetDefiniteDamage ; and does a set damage
	ret

```

***


Now we will do a similar effect, making an attack do base damage, then +10 for each colorless in the defending pokemon's retreat cost.

1. In Effect Commands, 

```asm
Do10MorePerOppRCEffectCommands:		;Does 10 damage for each * in the DFP's retreat cost in addition to a set number of damage.
	dbw EFFECTCMDTYPE_BEFORE_DAMAGE, GrassKnotEffect
	dbw EFFECTCMDTYPE_AI, GrassKnotEffect
	db  $00
```

2. In Effect Functions, 

```asm
GrassKnotEffect:
        call SwapTurn
	ld e, PLAY_AREA_ARENA
	call GetPlayAreaCardRetreatCost ; gets the DFP's retreat cost
	call SwapTurn
	call ATimes10 ; multiplies result by 10
	call AddToDamage ; but this time ADDS to damage instead of setting it
	ret
```

Simple effects, but potent when wielded correctly. 