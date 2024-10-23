This tutorial will focus on the simple, yet fun, effect of dealing damage / more damage based upon the defending pokemon's retreat cost. This one is quite simple to understand. In this first section, we will make an attack that does 10 times the defending pokemon's retreat cost, and and s attack that does a base damage, then 10 more for each colorless in the defending pokemon's retreat cost.

1. This will be the attack that does 10x the defending pokemon's retreat cost. First, let's define some effect commands:

```asm

Do10PerOppRCEffectCommands:		;Does 10 damage for every * in opp's retreat cost.
	dbw EFFECTCMDTYPE_BEFORE_DAMAGE, LowKickEffect
	dbw EFFECTCMDTYPE_AI, LowKickEffect
	db  $00

Do10MorePerOppRCEffectCommands:		;Does Set damage +10 for each * in DFP's Retreat.
	dbw EFFECTCMDTYPE_BEFORE_DAMAGE, GrassKnotEffect
	dbw EFFECTCMDTYPE_AI, GrassKnotEffect
	db  $00
```

We only have two commands for each attack: one for the player, and one for the AI to understand it. Since this effect is very simple, the AI can just call the effect like the player can. As always, name these effects however you like. 


2. Now for effect functions, which for this attack is actually super easy:

```asm

RCPlusDamageCalc:
        call SwapTurn
	ld e, PLAY_AREA_ARENA
	call GetPlayAreaCardRetreatCost ; gets the DFP's retreat cost
	call SwapTurn
	call ATimes10 ; multiplies result by 10
        ret ; returns to...

LowKickEffect: 
	call RCPlusDamageCalc ; calls the calculation by the above function
	call SetDefiniteDamage ; and does a set damage
	ret

GrassKnotEffect:
        call RCPlusDamageCalc ; calls the calculation by the above function
	call AddToDamage ; But this one ADDS to damage, instead of setting it.
	ret

```

And that's all it takes to program this simple, yet potent effect.
