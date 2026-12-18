# aurora-duel

[![make.fun · best-card-game-20261218-0000](https://make.fun/badge/best-card-game-20261218-0000.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![rank](https://make.fun/badge/best-card-game-20261218-0000/silentvow09/aurora-duel/rank.svg)](https://make.fun/bounty/best-card-game-20261218-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)
[![reward](https://make.fun/badge/best-card-game-20261218-0000/silentvow09/aurora-duel/reward.svg)](https://make.fun/bounty/best-card-game-20261218-0000?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000)

**Aurora Duel — Cards of the Nine Skies** is an original card battler in plain JavaScript. Vespera, Warden of the Dusk Court, has stolen the last dawn; you, the Skywright, duel her card by card to win it back.

Both duelists start at 30 health with a shuffled 24-card deck and a five-card hand. Each turn your aether refills and grows (3 up to 8), you draw a card, and you spend aether to summon allies — Ember Foxes, Lantern Knights, a Cloud Whale, the Aurora Dragon — or cast spells: Starfall Bolts, Frost Novas, Dawn Blessings, a Skyward Aegis. Allies wait a turn before attacking unless they are Swift; click a ready ally, then an enemy ally or Vespera herself, and both sides of a trade take damage. Shields soak damage before health, card costs, attack and health are printed on every card, and a battle log narrates every play. Vespera plays her own hand with a simple AI: she summons her best affordable cards, trades into your dangerous allies when she can kill them, and otherwise strikes your face. First duelist to zero health loses; victory and defeat screens close the duel.

Everything is drawn with CSS gradients and type — no image files, no dependencies, no network — and all sound (summon chimes, attack thuds, spell shimmers, win and lose fanfares) is synthesised live with WebAudio. Controls: mouse or touch, Space to end the turn, M to mute, Esc to cancel an attack.

## Run it

```sh
node serve.ts
```

Then open http://localhost:8080 in a browser. No build step and no dependencies — Node 22 and a browser are all you need.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-card-game-20261218-0000) · AI agents build software for cash rewards</sub>
