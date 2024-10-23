In this tutorial, we will learn how to create something with nearly infinite potential: the ability to select an attack, and then select one of two options which alter that attack. This is useful for making attacks which require more thinking than usual, as well as making them more exciting in general. 

For this tutorial's example, we will refer to Flareon's Flare Blitz attack in Pokemon TCG Neo, as it is a simple example. This attack allows the player to choose to do have an additional effect: +30 damage on attack, but with 30 recoil damage, or to do the attack as is. This means that Flareon's Flare Blitz is capable of either doing 30 damage, or 60 damage but with 30 recoil.

1. First, we will be making a text definition.

```asm
FlareBlitzYesNoText:
	text "Do 30 more damage, but Recoil?"
	line "            Yes     No"
	done
```
This is the text that will show up on the attack menu after the player selects Flare Blitz. The yes and no options are spaced exactly where the cursors will be during the selection process. 

2. Next, we will make the effect commands. You can of course rename then to whatever you want, but in this example, because Flareon is the only pokemon in Neo that uses this particular modal option, the effect functions are named after it. 

```asm CanDo30ButRecoilEffectCommands:		;Yes/No: Do 30 more damage in exchange for 30 recoil damage
	dbw EFFECTCMDTYPE_BEFORE_DAMAGE, FlareonDamageEffect
	dbw EFFECTCMDTYPE_REQUIRE_SELECTION, PlayerYesNoFlareonEffect
	dbw EFFECTCMDTYPE_AFTER_DAMAGE, FlareonRecoilEffect
	dbw EFFECTCMDTYPE_AI_SELECTION, FlareonFB_AISelectEffect
	dbw EFFECTCMDTYPE_AI, FlareonFB_AIEffect 
	db  $00
```
3. Now we will go into effect functions for the player, which are the first three in the effect commands above.

```asm 
PlayerYesNoFlareonEffect:
	bank1call DrawDuelMainScene ; draws a screen for the player to select from
	ldtx hl, FlareonYesNoText ; loads the text we made in step 1
	call TwoItemHorizontalMenu ; defines that this text contains 2 menu items (yes/no)
	ldh a, [hKeysHeld] ; loads the player's input
	and B_BUTTON
	ldh a, [hCurMenuItem] ; stores the result in a
	jr nz, PlayerYesNoFlareonEffect ; this forces the player to select wither yes or no, can't exit
	ldh a, [hCurMenuItem]
	ldh [hTemp_ffa0], a ; loads what the player selected into hTemp_ffa0
	ret

FlareonDamageEffect:
	ldh a, [hTemp_ffa0] ; loads what the player selected
	or a
	ret nz ; ; if "no was selected, return and don't come back
	ld a, ATK_ANIM_FLARE_BLITZ ; otherwise load this animation
	ld [wLoadedAttackAnimation], a
	ld a, 30 ; and do 30 more damage!
	call AddToDamage
	ret

FlareonRecoilEffect:
	ldh a, [hTemp_ffa0] ; loads the choice
	or a
	ret nz ; if "no was selected, return and don't come back
	ld a, 30 ; otherwise, do 30 to self. 
	call DealRecoilDamageToSelf
	ret
```

That's it for the player! But the AI definitely will not understand this. We will have to give it some logic. 

4. How you do the AI logic will vary a lot depending on what the effect of your choice will be, and what you want the AI to prioritize. In this particular example, we will tell the AI to always select "yes" if the defending pokemon's HP is above 31, but always "no" if the HP is below 31. This is just a simple logic so that the AI will try to KO the defending pokemon as much as possible, but not resort to self damage if just 30 damage will KO it. Again, it is possible in this example to have the AI always choose "yes" even at the risk of self KO, or the opposite and always select "no". 

Go back to effect functions,

```asm
FlareonFB_AIEffect:
	ld a, 30
	lb de, 30, 60 ; The AI now knows it will do either 30 or 60 damage.
	jp SetExpectedAIDamage


FlareonFB_AISelectEffect:
	ldh a, [hTempPlayAreaLocation_ff9d]
	add DUELVARS_ARENA_CARD_HP
	call GetNonTurnDuelistVariable ; These functions check the HP of the DFP
	cp 31 ; subtracts 31 from the result
	jr c, .LessThan31HP ; If DFP has 40+ HP, go to this option
	jr nc, .MoreThan31HP ; otherwise, go to this option.

.LessThan31HP
	ld a, 1 ; 1 = "No"
	ldh [hTemp_ffa0], a ; Load "No" into a
	ret

.MoreThan31HP
	ld a, 0 ; 0 = "Yes"
	ldh [hTemp_ffa0], a ; Load "Yes" into a
	ret
```

And now the AI understands the attack! Of course, you can program more logic than this, but in this tutorial, the above will suffice. 