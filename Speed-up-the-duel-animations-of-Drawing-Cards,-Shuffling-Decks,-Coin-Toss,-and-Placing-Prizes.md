If you want to speed up some of the animations like Drawing Cards, Shuffling Decks, Coin Toss, or Placing Prizes, then read below.

If there are other animations you want to change, a lot of them are labeled in [src/data/duel/animations/duel_animations.asm](../blob/master/src/data/duel/animations/duel_animations.asm).
If the anim ID is something like `SPRITE_ANIM_167`, then the animation data can be found by searching the source files for `AnimData167`.

## Contents

1. [Drawing Cards](#1-drawing-cards)
2. [Shuffling Decks](#2-shuffling-decks)
3. [Coin Toss](#3-coin-toss)
4. [Placing Prizes](#4-placing-prizes)

## 1. Drawing Cards

Change the 6s in the following lines to 4 in [src/data/duel/animations/anims3.asm](../blob/master/src/data/duel/animations/anims3.asm):

`Both Player & Opponent`
```diff
 AnimData163::
 	frame_table AnimFrameTable78
-	frame_data 25, 6, 0, 0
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
+	frame_data 30, -1, 0, 0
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

Change the 3s (and the single random 4) in the following lines to 2 in [src/data/duel/animations/anims3.asm](../blob/master/src/data/duel/animations/anims3.asm):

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

If you make the actual tossing of the coin faster, but not the idle spinning at the start, it will look odd.
So first you change the 4s in the following lines to 3 in [src/data/duel/animations/anims3.asm](../blob/master/src/data/duel/animations/anims3.asm):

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

Then, change all the 2s in the following lines to 1 in [src/data/duel/animations/anims3.asm](../blob/master/src/data/duel/animations/anims3.asm):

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

The placing prizes animation works a little different. It's just a delay in frames between drawing each sprite.
So in [src/engine/duel/core.asm](../blob/master/src/engine/duel/core.asm), a bit below `HandleDuelSetup:` change the following 20 to 11:
(As after a lot of tweaking, I found that 10 was too fast and 12 too slow. It was really finicky lol.)

```diff
.place_prize
-	ld b, 20 ; frames to delay
+	ld b, 11 ; frames to delay
```