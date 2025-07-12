If you're using the lowercase characters on the halfwidth font or you're working on a translation and increased the amount of text, you might notice during the introductory practice duel and maybe even in the main menu that the text starts to become a bit glitched:

<img width="320" height="288" alt="TextOverflowBug1" src="https://github.com/user-attachments/assets/a6a0292d-f609-44fa-bfec-1fa187e38d88" />
<img width="320" height="288" alt="TextOverflowBug2" src="https://github.com/user-attachments/assets/39023b32-0bb0-4a5a-a6ce-388fe202dc96" />
<img width="320" height="288" alt="TextOverflowBug3" src="https://github.com/user-attachments/assets/f63edab0-f27d-404b-89f0-c0a3f4249dac" />

> Don't mind the modifications to some of the characters in the halfwidth font lol

This is due to the limited amount of combined halfwidth character tiles that can be on the screen by default. Luckily this can be fixed by (temporarily) increasing the limit.

## Contents

1. [Main Menu](#1-main-menu)
2. [Practice Duel](#2-practice-duel)

## 1. Main Menu

The main menu is the easiest to fix. Just change the following `8f` to `cf` in [src/engine/menus/start.asm](../blob/master/src/engine/menus/start.asm):

```diff
HandleStartMenu:
	ld a, MUSIC_PC_MAIN_MENU
	call PlaySong
	call DisableLCD
	farcall InitMenuScreen
-	lb de, $30, $8f
+	lb de, $30, $cf
	call SetupText
	call EnableAndClearSpriteAnimations
	xor a ; DOUBLE_SPACED
	ld [wLineSeparation], a
	call .DrawPlayerPortrait
	call .SetStartMenuParams
```

So now the main menu shouldn't glitch out anymore, like this:

<img width="320" height="288" alt="TextOverflowFix1" src="https://github.com/user-attachments/assets/0c9ce65f-17d8-4958-99a8-b57615ae0c31" />

## 2. Practice Duel

The practice duel is a little more complex, since you have to increase the limit but also decrease it back to the usual limit in other places.
So in [src/engine/duel/core.asm](../blob/master/src/engine/duel/core.asm), add the following lines:

```diff
DisplayPracticeDuelPlayerHandScreen:
	call CreateHandCardList
	call EmptyScreen
+	lb de, $38, $cf
+	call SetupText
	call LoadDuelCardSymbolTiles
	lb de, 0, 0
	lb bc, 20, 13
	call DrawRegularTextBox
	call CountCardsInDuelTempList ; list length
	ld hl, CardListParameters ; other list params
	lb de, 0, 0 ; initial page scroll offset, initial item (in the visible page)
	call PrintCardListItems
	ldtx hl, DuelistHandText
	lb de, 1, 1
	call InitTextPrinting
	call PrintTextNoDelay
	call EnableLCD
	ret
```

```diff
DrawPracticeDuelInstructionsTextBox:
	call EmptyScreen
+	lb de, $38, $cf
+	call SetupText
	lb de, 0, 0
	lb bc, 20, 12
	call DrawRegularTextBox
;	fallthrough
```

```diff
PrintPracticeDuelLetsPlayTheGame:
	ldtx hl, LetsPlayTheGamePracticeDuelText
	call PrintPracticeDuelDrMasonInstructions
+	lb de, $38, $9f
+	jp SetupText
	ret
```

```diff
DrawCardListScreenLayout:
	call ZeroObjectPositionsAndToggleOAMCopy
	call EmptyScreen
+	lb de, $38, $9f
+	call SetupText
	call LoadSymbolsFont
	call LoadDuelCardSymbolTiles
	; draw the surrounding box
	lb de, 0, 0
	lb bc, 20, 13
	call DrawRegularTextBox
	; draw the image of the selected card
	ld a, $a0
	lb hl, 6, 1
	lb de, 12, 12
	lb bc, 8, 6
	call FillRectangle
	call ApplyBGP6OrSGB3ToCardImage
	call PrintSortNumberInCardList_CallFromPointer
	ld a, [wDuelTempList]
	cp $ff
	scf
	ret z
	or a
	ret
```

And as you'll be able to see, the tutorial doesn't glitch out anymore either:

<img width="320" height="288" alt="TextOverflowFix2" src="https://github.com/user-attachments/assets/8a88cb70-cf2c-4556-a94c-fdc8697c905a" />
<img width="320" height="288" alt="TextOverflowFix3" src="https://github.com/user-attachments/assets/0eee810f-8dad-4b11-a7c9-3cbac7d4044d" />
