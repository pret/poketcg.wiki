This is how tutorials show changes made to files:

```diff
 this is some code
-delete red - lines
+add green + lines
```

## Contents
- [Assembly programming](#assembly-programming)
- [How to add a new…](#how-to-add-a-new)
- [Port from Pokémon TCG 2](#port-from-pokémon-tcg-2)
- [Gameplay changes](#gameplay-changes)
- [Improvements](#Improvements)
- [Miscellaneous](#Miscellaneous)
- [To do](#to-do)

## Assembly programming
- [Opcode Reference](https://rgbds.gbdev.io/docs/v0.9.4/gbz80.7)
- [Opcode Table](https://gbdev.io/gb-opcodes/optables/)
- [Pan Docs](https://gbdev.io/pandocs/single.html)
- [more gbdev resources](https://gbdev.io/resources.html#asm)

## How to add a new…

- [Card (up to 254)](Add-a-new-card)
- [Text](Add-new-text)
- [Booster Pack](https://github.com/pret/poketcg/wiki/Add-a-New-Booster-Pack)
- [Button on the Pause Menu](https://github.com/pret/poketcg/wiki/Adding-a-new-button-on-the-Pause-menu)
- [Challenge Cup prize card](Add-a-new-Challenge-Cup-prize-card)
- [Effect Function (various)](https://github.com/pret/poketcg/wiki/New-Effect-Functions)

## Port from Pokémon TCG 2

- [Female character](Add-female-player-character)

## Gameplay changes

- [Adjust Weakness and Resistance Modifiers](Adjust-Weakness-and-Resistance-Modifiers)
- [Create turn flags to limit retreating to once per turn and make new card effects](Create-turn-flags-to-limit-retreating-to-once-per-turn-and-make-new-card-effects)
- [Don't allow first turn attacks](Don't-allow-first-turn-attacks)
- [Update confusion mechanic](Update-the-confusion-mechanic)

## Improvements

- [Add a duel shortcut for conceding a match](Adding-a-Forfeit-Option-in-the-duels)
- [Make AI be able to use attacks with any energy color combinations](Make-AI-be-able-to-use-attacks-with-any-energy-color-combination)
- [Remove AI artificial delay](Remove-AI-artificial-delay)
- [Save space and improve performance with RST vectors](Save-space-and-improve-performance-with-RST-vectors)
- [Speed up the duel animations of Drawing Cards, Shuffling Decks, Coin Toss, and Placing Prizes](Speed-up-the-duel-animations-of-Drawing-Cards,-Shuffling-Decks,-Coin-Toss,-and-Placing-Prizes)
- [Speed up the start of the game (e.g. faster text speed, skip tutorial, etc.)](Speed-up-the-start-of-the-game)

## Miscellaneous

- [Fix common text display glitches](Fix-common-text-display-glitches)
- [Replace damage counters with numbers to allow higher HP values (120 → 250)](Replace-damage-counters-with-numbers-to-allow-higher-HP-values-(120-→-250))
- [Expanded Weakness and Resistance modifer](https://github.com/pret/poketcg/wiki/Expanded-Weakness-Resistance-Modifiers)

## To do

Feel free to contribute one of these!

- Add new:
   - card type (e.g. Darkness or Metal);
   - Auto-Deck Machine deck;
   - effect commands;
   - NPC duelist with custom deck;
   - coins (like in Pokémon TCG 2);
   - location in OW map;
   - status condition (Burn);
   - impossible cards (Electrode Lv. 40 and Ditto Lv. 20);
- Gameplay changes:
   - Implement the mulligan as an option;
   - Stadium/Supporter/Tool cards;
- Improvements: