If you want to speed up some of the common duel animations, such as drawing cards from the deck, shuffling the deck, tossing coins, and the initial placing of the Prize cards, then read below.

If there are other animations you want to change, a lot of them are labeled in [src/data/duel/animations/duel_animations.asm](../blob/master/src/data/duel/animations/duel_animations.asm).
If the anim ID is something like `SPRITE_ANIM_167`, then the animation data can be found by searching the source files for `AnimData167`.

## Contents

1. [Drawing Cards](#1-drawing-cards)
2. [Shuffling Decks](#2-shuffling-decks)
3. [Coin Toss](#3-coin-toss)
4. [Placing Prizes](#4-placing-prizes)

## 1. Drawing Cards

Open [src/data/duel/animations/anims3.asm](../blob/master/src/data/duel/animations/anims3.asm) and change each 6 in the second columns of `AnimData163`, `AnimData164`, and `AnimData165` to a 4.

`Both Player & Opponent`
```diff
 AnimData163::
 	frame_table AnimFrameTable78
-	frame_data 25, 6, 0, 0
-	frame_data 26, 6, 0, 0
-	frame_data 27, 6, 0, 0
-	frame_data 28, 6, 0, 0
-	frame_data 29, 6, 0, 0
-	frame_data 30, 6, 0, 0
+	frame_data 25, 4, 0, 0
+	frame_data 26, 4, 0, 0
+	frame_data 27, 4, 0, 0
+	frame_data 28, 4, 0, 0
+	frame_data 29, 4, 0, 0
+	frame_data 30, 4, 0, 0
 	frame_data 30, -1, 0, 0
 	frame_data 0, 0, 0, 0
```

`Player`
```diff
 AnimData164::
 	frame_table AnimFrameTable78
-	frame_data 31, 6, 0, 0
-	frame_data 32, 6, 0, 0
-	frame_data 33, 6, 0, 0
-	frame_data 34, 6, 0, 0
-	frame_data 35, 6, 0, 0
-	frame_data 36, 6, 0, 0
+	frame_data 31, 4, 0, 0
+	frame_data 32, 4, 0, 0
+	frame_data 33, 4, 0, 0
+	frame_data 34, 4, 0, 0
+	frame_data 35, 4, 0, 0
+	frame_data 36, 4, 0, 0
 	frame_data 36, -1, 0, 0
 	frame_data 0, 0, 0, 0
```

`Opponent`
```diff
 AnimData165::
 	frame_table AnimFrameTable78
-	frame_data 37, 6, 0, 0
-	frame_data 38, 6, 0, 0
-	frame_data 39, 6, 0, 0
-	frame_data 40, 6, 0, 0
-	frame_data 41, 6, 0, 0
-	frame_data 42, 6, 0, 0
+	frame_data 37, 4, 0, 0
+	frame_data 38, 4, 0, 0
+	frame_data 39, 4, 0, 0
+	frame_data 40, 4, 0, 0
+	frame_data 41, 4, 0, 0
+	frame_data 42, 4, 0, 0
 	frame_data 42, -1, 0, 0
 	frame_data 0, 0, 0, 0
```

## 2. Shuffling Decks

Still in [src/data/duel/animations/anims3.asm](../blob/master/src/data/duel/animations/anims3.asm), change each 3 (and the single 4) in the second columns of `AnimData159`, `AnimData160`, and `AnimData161` to a 2.

`Player`
```diff
 AnimData159::
 	frame_table AnimFrameTable78
-	frame_data 6, 3, 0, 0
-	frame_data 7, 3, 0, 0
-	frame_data 8, 3, 0, 0
-	frame_data 9, 4, 0, 0
-	frame_data 10, 3, 0, 0
-	frame_data 11, 3, 0, 0
-	frame_data 6, 3, 0, 0
+	frame_data 6, 2, 0, 0
+	frame_data 7, 2, 0, 0
+	frame_data 8, 2, 0, 0
+	frame_data 9, 2, 0, 0
+	frame_data 10, 2, 0, 0
+	frame_data 11, 2, 0, 0
+	frame_data 6, 2, 0, 0
 	frame_data 0, 1, 0, 0
 	frame_data 0, -1, 0, 0
 	frame_data 0, 0, 0, 0
```

`Opponent`
```diff
 AnimData160::
 	frame_table AnimFrameTable78
-	frame_data 12, 3, 0, 0
-	frame_data 13, 3, 0, 0
-	frame_data 14, 3, 0, 0
-	frame_data 15, 3, 0, 0
-	frame_data 16, 3, 0, 0
-	frame_data 17, 3, 0, 0
-	frame_data 12, 3, 0, 0
+	frame_data 12, 2, 0, 0
+	frame_data 13, 2, 0, 0
+	frame_data 14, 2, 0, 0
+	frame_data 15, 2, 0, 0
+	frame_data 16, 2, 0, 0
+	frame_data 17, 2, 0, 0
+	frame_data 12, 2, 0, 0
 	frame_data 0, 1, 0, 0
 	frame_data 0, -1, 0, 0
 	frame_data 0, 0, 0, 0
```

`Both Player & Opponent`
```diff
 AnimData161::
 	frame_table AnimFrameTable78
-	frame_data 1, 3, 0, 0
-	frame_data 18, 3, 0, 0
-	frame_data 19, 3, 0, 0
-	frame_data 20, 3, 0, 0
-	frame_data 21, 3, 0, 0
-	frame_data 22, 3, 0, 0
-	frame_data 1, 3, 0, 0
+	frame_data 1, 2, 0, 0
+	frame_data 18, 2, 0, 0
+	frame_data 19, 2, 0, 0
+	frame_data 20, 2, 0, 0
+	frame_data 21, 2, 0, 0
+	frame_data 22, 2, 0, 0
+	frame_data 1, 2, 0, 0
 	frame_data 0, 1, 0, 0
 	frame_data 0, -1, 0, 0
 	frame_data 0, 0, 0, 0
```

## 3. Coin Toss

The coin toss animations are also found in [src/data/duel/animations/anims3.asm](../blob/master/src/data/duel/animations/anims3.asm). If you speed up the tossing of the coin without altering the idle spinning at the start, then the animation will look odd. So let's start by changing each 4 in the second column of `AnimData167` to a 3.

`Idle Spin`
```diff
AnimData167::
	frame_table AnimFrameTable79
-	frame_data 0, 4, 0, 0
-	frame_data 1, 4, 0, 0
-	frame_data 2, 4, 0, 0
-	frame_data 3, 4, 0, 0
-	frame_data 4, 4, 0, 0
-	frame_data 5, 4, 0, 0
-	frame_data 2, 4, 0, 0
-	frame_data 6, 4, 0, 0
+	frame_data 0, 3, 0, 0
+	frame_data 1, 3, 0, 0
+	frame_data 2, 3, 0, 0
+	frame_data 3, 3, 0, 0
+	frame_data 4, 3, 0, 0
+	frame_data 5, 3, 0, 0
+	frame_data 2, 3, 0, 0
+	frame_data 6, 3, 0, 0
	frame_data 0, 0, 0, 0
```

Then, replace each 2 in the second columns of `AnimData168` and `AnimData169` with a 1.

`Toss 1`
```diff
 AnimData168::
 	frame_table AnimFrameTable79
-	frame_data 0, 2, 0, -7
-	frame_data 1, 2, 0, -7
-	frame_data 2, 2, 0, -6
-	frame_data 3, 2, 0, -6
-	frame_data 4, 2, 0, -5
-	frame_data 5, 2, 0, -5
-	frame_data 2, 2, 0, -4
-	frame_data 6, 2, 0, -4
-	frame_data 0, 2, 0, -3
-	frame_data 1, 2, 0, -2
-	frame_data 2, 2, 0, -1
-	frame_data 3, 2, 0, 0
-	frame_data 4, 2, 0, 1
-	frame_data 5, 2, 0, 2
-	frame_data 2, 2, 0, 3
-	frame_data 6, 2, 0, 4
-	frame_data 0, 2, 0, 4
-	frame_data 1, 2, 0, 5
-	frame_data 2, 2, 0, 5
-	frame_data 3, 2, 0, 6
-	frame_data 4, 2, 0, 6
-	frame_data 5, 2, 0, 7
-	frame_data 2, 2, 0, 7
-	frame_data 6, 2, 0, -5
-	frame_data 0, 2, 0, -3
-	frame_data 1, 2, 0, -2
-	frame_data 2, 2, 0, -1
-	frame_data 3, 2, 0, 0
-	frame_data 4, 2, 0, 0
-	frame_data 5, 2, 0, 1
-	frame_data 2, 2, 0, 2
-	frame_data 6, 2, 0, 3
-	frame_data 0, 2, 0, 5
+	frame_data 0, 1, 0, -7
+	frame_data 1, 1, 0, -7
+	frame_data 2, 1, 0, -6
+	frame_data 3, 1, 0, -6
+	frame_data 4, 1, 0, -5
+	frame_data 5, 1, 0, -5
+	frame_data 2, 1, 0, -4
+	frame_data 6, 1, 0, -4
+	frame_data 0, 1, 0, -3
+	frame_data 1, 1, 0, -2
+	frame_data 2, 1, 0, -1
+	frame_data 3, 1, 0, 0
+	frame_data 4, 1, 0, 1
+	frame_data 5, 1, 0, 2
+	frame_data 2, 1, 0, 3
+	frame_data 6, 1, 0, 4
+	frame_data 0, 1, 0, 4
+	frame_data 1, 1, 0, 5
+	frame_data 2, 1, 0, 5
+	frame_data 3, 1, 0, 6
+	frame_data 4, 1, 0, 6
+	frame_data 5, 1, 0, 7
+	frame_data 2, 1, 0, 7
+	frame_data 6, 1, 0, -5
+	frame_data 0, 1, 0, -3
+	frame_data 1, 1, 0, -2
+	frame_data 2, 1, 0, -1
+	frame_data 3, 1, 0, 0
+	frame_data 4, 1, 0, 0
+	frame_data 5, 1, 0, 1
+	frame_data 2, 1, 0, 2
+	frame_data 6, 1, 0, 3
+	frame_data 0, 1, 0, 5
 	frame_data 0, -1, 0, 0
 	frame_data 0, 0, 0, 0
```

`Toss 2`
```diff
 AnimData169::
 	frame_table AnimFrameTable79
-	frame_data 0, 2, 0, -7
-	frame_data 1, 2, 0, -7
-	frame_data 2, 2, 0, -6
-	frame_data 3, 2, 0, -6
-	frame_data 4, 2, 0, -5
-	frame_data 5, 2, 0, -5
-	frame_data 2, 2, 0, -4
-	frame_data 6, 2, 0, -4
-	frame_data 0, 2, 0, -3
-	frame_data 1, 2, 0, -2
-	frame_data 2, 2, 0, -1
-	frame_data 3, 2, 0, 0
-	frame_data 4, 2, 0, 1
-	frame_data 5, 2, 0, 2
-	frame_data 2, 2, 0, 3
-	frame_data 6, 2, 0, 4
-	frame_data 0, 2, 0, 4
-	frame_data 1, 2, 0, 5
-	frame_data 2, 2, 0, 5
-	frame_data 3, 2, 0, 6
-	frame_data 4, 2, 0, 6
-	frame_data 5, 2, 0, 7
-	frame_data 2, 2, 0, 7
-	frame_data 5, 2, 0, -5
-	frame_data 4, 2, 0, -3
-	frame_data 3, 2, 0, -2
-	frame_data 2, 2, 0, -1
-	frame_data 1, 2, 0, 0
-	frame_data 0, 2, 0, 0
-	frame_data 6, 2, 0, 1
-	frame_data 2, 2, 0, 2
-	frame_data 5, 2, 0, 3
-	frame_data 4, 2, 0, 5
+	frame_data 0, 1, 0, -7
+	frame_data 1, 1, 0, -7
+	frame_data 2, 1, 0, -6
+	frame_data 3, 1, 0, -6
+	frame_data 4, 1, 0, -5
+	frame_data 5, 1, 0, -5
+	frame_data 2, 1, 0, -4
+	frame_data 6, 1, 0, -4
+	frame_data 0, 1, 0, -3
+	frame_data 1, 1, 0, -2
+	frame_data 2, 1, 0, -1
+	frame_data 3, 1, 0, 0
+	frame_data 4, 1, 0, 1
+	frame_data 5, 1, 0, 2
+	frame_data 2, 1, 0, 3
+	frame_data 6, 1, 0, 4
+	frame_data 0, 1, 0, 4
+	frame_data 1, 1, 0, 5
+	frame_data 2, 1, 0, 5
+	frame_data 3, 1, 0, 6
+	frame_data 4, 1, 0, 6
+	frame_data 5, 1, 0, 7
+	frame_data 2, 1, 0, 7
+	frame_data 5, 1, 0, -5
+	frame_data 4, 1, 0, -3
+	frame_data 3, 1, 0, -2
+	frame_data 2, 1, 0, -1
+	frame_data 1, 1, 0, 0
+	frame_data 0, 1, 0, 0
+	frame_data 6, 1, 0, 1
+	frame_data 2, 1, 0, 2
+	frame_data 5, 1, 0, 3
+	frame_data 4, 1, 0, 5
 	frame_data 4, -1, 0, 0
 	frame_data 0, 0, 0, 0
```

## 4. Placing Prizes

The animation for the placing of Prize cards at the start of the duel is handled a little differently than the previous examples. There's simply a delay in frames between drawing each sprite, so open [src/engine/duel/core.asm](../blob/master/src/engine/duel/core.asm), find the `HandleDuelSetup` function, and change the delay from 20 frames to 11. (After a lot of tweaking, I found that 10 was too fast but 12 seemed too slow.)

```diff
 HandleDuelSetup:
 	...
 .place_prize
-	ld b, 20 ; frames to delay
+	ld b, 11 ; frames to delay
 .loop_delay
 	call DoFrame
 	call CheckSkipDelayAllowed
```