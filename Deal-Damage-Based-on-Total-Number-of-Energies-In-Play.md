For this tutorial, we will make some effect functions that deal 10x damage based upon the number of energies in play. The first will be the more basic function, dealing 10x damage for each of your energies, while the second will deal 10x damage for all energies in play. This sort of effect is seen on cards like _Gardevoir-ex_ from _EX Sandstorm_. 

### 1) Effect Commands

The effect commands for both of these are pretty simple. 
```diff
+ Damage10xAllYourEnergyInPlay:
+	dbw EFFECTCMDTYPE_BEFORE_DAMAGE, CalcAllEnergyInYourPlayAreaEffect
+	dbw EFFECTCMDTYPE_AI, AI_CalcAllEnergyInYourPlayAreaEffect
+	db  $00
 
+ Damage10xEveryonesEnergyInPlay:
+	dbw EFFECTCMDTYPE_BEFORE_DAMAGE, CalcAllEnergyOnFieldEffect
+	dbw EFFECTCMDTYPE_AI, AI_CalcAllEnergyOnFieldEffect
+	db  $00
```

We only need a ```Before_Damage``` effect and an ```AI``` effect to make them work, so onto the coding.

### 2) Calculate All Energy in Your Play Area Effect Function

First we will make a function that counts the number of energy cards on your side of the field and then does 10 damage for each one counted. We will use  ```c``` as the variable which holds the total number of energies on your side of the field. To calculate it, we will also need the help of variables ```d``` and ```e``` to variously load the amount of pokemon in play and count which ones have already been counted for the function. 
```diff
+CalcAllEnergyInYourPlayAreaEffect:
+	ld c, 0 					; set c to 0 at beginning, for both damage and position of the pokemon we count
+	ld a, DUELVARS_NUMBER_OF_POKEMON_IN_PLAY_AREA   ; loads the number of pokemon in play to a
+	call GetTurnDuelistVariable                     ; specifically your pokemon
+	ld d, a                                         ; now a (number of your pokes) is loaded to d so that we can use a for things later
+	ld e, c                                         ; loads c (position of your poke in numeric form) to e so we can use c later
+.loop_play_area         
+	call GetPlayAreaCardAttachedEnergies		; Gets current pokemon's attached energies
+	add c						; add c to the result
+   	ld c, a						; store a (number of attached energies) to c
+	inc e						; increase position of pokemon location in numeral form
+	dec d						; decrease by 1 the number of pokemon that were found in DUELVARS_NUMBER_OF_POKEMON_IN_PLAY_AREA
+	jr nz, .loop_play_area				; if it hits 0, continue. Otherwise, go back into the loop
+	ld a, c						; load c to a
+	call ATimes10	                                ; multiplies a by 10 so its an actual damage number
+    	jp SetDefiniteDamage                            ; then sets damage to that result
```

The logic for this is as follows: We set ```c``` to 0 to denote the current damage number (initially 0) and the current position of the pokemon in play. The pokemon positions are stored from 0-5, 0 if the arena pokemon and 1-5 are the bench pokemon you have in play. From there, we specify that it's the player's pokemon to be counted, then go into a logic loop. 

The logic loop gets the number of energies attached to the current pokemon in numeral form (1,2,3, etc), and then adds ```c```, which we said was 0 initially. After this, we load ```a``` into ```c```, so that it becomes the new ```c```. Then we increase the position of the pokemon on field by 1 while decreasing the number of pokemon found in the beginning by 1, that way it ticks down every time we complete the loop. The loop then continues for the next pokemon's position, but this time ```c``` is an actual number instead of zero, thus allowing us to continually add to ```c``` by using a. 

This repeats until ```d``` hits 0, which means there are no other pokemon to add energies from, so the loop ends. We get the final ```c``` and then convert it into a damage number- thus it will do 10 damage times the number of energies on all the current player's pokemon. 

### 3) Calculate All Energy in All Play Areas Effect Function

Now that we have the function to calculate your energies and turn them into damage, we can easily do a function which does the same thing, but for all energies in play, both yours and your opponent's. 
```diff
+CalcAllEnergyOnFieldEffect:
+	call CalcAllEnergyInYourPlayAreaEffect 		; Calculate all your energies and damage in play
+	call SwapTurn					; Swap to the opponent
+	ld c, 0 					; Begin the same calculation as before
+	ld a, DUELVARS_NUMBER_OF_POKEMON_IN_PLAY_AREA
+	call GetTurnDuelistVariable
+	ld d, a
+	ld e, c
+.loop_play_area
+	call GetPlayAreaCardAttachedEnergies		
+	add c						
+  	ld c, a						
+	inc e						
+	dec d						
+	jr nz, .loop_play_area				
+	ld a, c						
+	call ATimes10										
+	call AddToDamage				; But this time ADD to damage
+	jp SwapTurn					; Swap back to the opponent to end it
```
This function is nearly identical to the other one. First, we ```call CalcAllEnergyInYourPlayAreaEffect```, which gets amount of damage for your side of the field. Next, we recreate the code for ```CalcAllEnergyInYourPlayAreaEffect``` but with two differences: We put in ```SwapTurn``` labels before and after so that it gets the opponent's energies, and then we crucially change ```jp SetDefiniteDamage``` to ```call AddToDamage``` so that the damage from the opponent's side of the field is added to the damage on yours. 

### 4) AI Effect Command functions

We need to get the AI to understand all of what we just wrote, but luckily these AI commands are simple. All you have to do is call the effect function, and the computer will understand.
```diff
+AI_CalcAllEnergyInYourPlayAreaEffect:
+	call CalcAllEnergyInYourPlayAreaEffect
+	jp SetDefiniteAIDamage

+AI_CalcAllEnergyOnFieldEffect:
+	call CalcAllEnergyOnFieldEffect
+	jp SetDefiniteAIDamage

