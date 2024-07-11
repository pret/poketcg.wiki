When the player beats the Challenge Cup, the game picks a random card from a pool of cards as a reward. In this tutorial we will add the phantom Venusaur card to this pool so that it also has a chance to be obtained in this way.

## Contents

1. [Add a new prize card entry](#1-add-a-new-prize-card-entry)

## 1. Add a new prize card entry

We are going to add Venusaur to the list of cards in `ChallengeCupPrizeCards`. Edit [src/engine/overworld/scripting.asm](../blob/master/src/engine/overworld/scripting.asm):

```diff
 ChallengeCupPrizeCards:
 	...

 	db FLYING_PIKACHU
 	tx FlyingPikachuTradeCardName

+	db VENUSAUR_LV64
+	tx VenusaurTradeCardName
 .end
```

Each card is also associated with a text that is shown when they are awarded, so we should add it as well (for adding new text you can check [this tutorial](Add-new-text)):

```diff
+VenusaurTradeCardName:
+	text "<Lv>64 VENUSAUR"
+	done
```

And with that, Venusaur lv64 is now one of the possible awards in the Challenge Cup!

![venusaur_lv64](https://github.com/pret/poketcg/assets/40245959/7cbfe508-4cf5-4004-87ac-83b02fa72019)

