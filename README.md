# The Immune Awakening 🛡️🦠

An educational turn-based game about immunobiology.

## How to Play
- Open `index.html` in your browser.
- Select difficulty (Easy / Normal / Hard).
- Command your immune cells to defeat pathogens.

## Demo Run (Hard)
Example battle transcript (Seed IMMUNE-001):

Demo (Hard) — Seed: IMMUNE-001

Hard modifiers: Pathogen base dmg +1, per-round budgets: Heal=2, Boost=1, small variance in damage (±1).

Dice stream (for d6 rolls): [5, 3, 6, 2, 4, 5, 1, 6, 2, 5]

Variance stream (for Normal/Hard damage shifts): [0, +1, 0, −1, 0, 0, +1, 0, −1, 0]
Round 1 — Defense (Immune)

T-Helia → Via: ✨ MARK(2). (Token: Marked x1)

Compla → Via: ✨ Complement. Damage = base(2)+var(0)+Marked(+1)=3. Via HP 9→6.

Cytox → Via: ✨ Burst. d6=5 ⇒ +2 dmg & ❄ Frozen(1). Damage = base(2)+var(+1)=3 + bonus(+2)=5. Via 6→1 (Frozen).

Abby → Phago: ✨ Antibody(1) on Phago.

Max → T-Helia: ✨ Boost(1) (the only Boost budget this round).

Bella → Phago: 🧠 Heal +2 (uses the entire heal budget this round).

Dendra → Strepto: ✨ Mark(1).

Phago → Strepto: ⚔️ Attack. Damage = base(2)+var(0)+Marked(+1)+Antibody(+1)=4. Strepto 10→6. (Antibody consumed)

Round 1 — Invasion (Pathogen)

Strepto → T-Helia: ☠️ Toxin ⇒ ❄ Frozen(1) + hit. Damage = base(2)+Hard(+1)+var(−1)=2. Boost absorbs −1 ⇒ 1 final. T-Helia 9→8.

Via: ❄ Frozen ⇒ loses turn.

Proto: 🟣 Cyst(1) (invulnerable until end of round).

Round 2 — Defense
(Budgets refreshed: Heal=2, Boost=1)

T-Helia: ❄ Frozen ⇒ loses energy.

Phago → Strepto: ✨ Engulf. d6=3 ⇒ +0. Damage = base(2)+var(0)+Marked(+1)=3. Strepto 6→3.

Cytox → Strepto: ✨ Burst. d6=6 ⇒ +2 dmg & ❄ Frozen(1). Damage = base(2)+var(0)+bonus(+2)=4. Strepto 3→0 💥.

Compla → Proto: ⚔️ Attack (Cyst active, logs damage but Proto takes none). Damage = base(2)+var(+1)=3.

Abby → Phago: ✨ Antibody(1).

Max → Cytox: ✨ Boost(1).

Bella → Cytox: 🧠 Heal +2.

Dendra → Proto: ✨ Mark(1) (set up for post-Cyst).

Round 2 — Invasion

Proto: Cyst still active ⇒ ignores hits.

Round 3 — Defense
(Budgets refreshed again: Heal=2, Boost=1)
Compla → Proto: ✨ Complement. Cyst expired. Damage = base(2)+var(0)+Marked(+1)=3. Proto 12→9.

Phago → Proto: ⚔️ Attack. Damage = base(2)+var(+1)+Antibody(+1)=4. Proto 9→5. (Antibody consumed)

Cytox → Proto: ✨ Burst. d6=2 ⇒ +1 dmg (no freeze). Damage = base(2)+var(0)+bonus(+1)=3. Proto 5→2.

T-Helia → Proto: ✨ MARK(2).

Max → T-Helia: 🧠 Boost(1).

Bella → Phago: 🧠 Heal +2.

Dendra → Proto: ✨ MARK(1) (refreshes/extends Mark).

Round 3 — Invasion

Proto: chooses attack (Hard bias). Damage = base(2)+Hard(+1)+var(0)=3 to T-Helia. Boost absorbs −1 ⇒ 2. T-Helia 8→6.

Round 4 — Defense

Compla → Proto: ⚔️ Attack with Marked. Damage = base(2)+var(−1)+Marked(+1)=2. Proto 2→0 💥.

Result: ✅ Victory

End of Battle — Mission Debrief

At the end, the modal “Victory — Mission Debrief” pops up automatically with summary + feedback and a Download Summary (.json) button.

Summary (from this demo)
Rounds completed: 4

Immune survivors: Phago, Cytox, T-Helia, Bella, Abby, Compla, Max, Dendra (8/8)

Specials used: 12 (~60% of turns)

Damage dealt: ~27 • Damage taken: ~3–4

Tokens used: Marked 5, Frozen 3 (2 by Cytox, 1 by Strepto), Antibody 2, Boost 3, Cyst 1 (Proto)

Feedback (auto-tips)

Strong pacing. Early Mark plus Complement/Burst combos accelerated kills.

High Special usage — good; balance with simple attacks to manage budgets.

Defense solid: Boost and small heals stabilized allies before finishing blows.


## License
Free to use for educational purposes.
