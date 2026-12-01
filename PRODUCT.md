# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

Desktop first. The main use is a PC screen, but it must still work on a phone.

## Stack

Delegated, with a framework from the start (Exile prefers deciding the framework now over migrating later). Choice: Vite + React + TypeScript, deployed to GitHub Pages through GitHub Actions from the `Burn` repo. Reason: one app grows into several modes (GM, player, content editing, deep-mode math), and components plus types keep the content format consistent as it grows.

## Users

1. **The GM (Exile) sitting next to a player during Session 0**, the main case (about 80% of use). Character creation is a long session, often one player at a time, and the GM guides it.
2. **A player creating a character alone** when meeting isn't possible or they'd rather do it themselves. The app has to carry the whole flow without a GM explaining it.

## Product Purpose

The digital "deep mode" of a medieval lifepath TTRPG. Character creation is the core of the game: you choose a birth year and a birthplace, then live the character's life through phases (Infância, Pureza, Adolescentia, Juventude, Maturidade), year by year. Each year the player picks where to try, the app rolls the dice, and the result comes back as short text to read, along with its effects on the character sheet.

Success means a player ends up with a character they didn't plan and feels attached to them, and the process stays fun when repeated instead of turning into a checklist.

## Positioning

Character creation is played rather than filled in. It sits closer to a Crusader Kings event popup or a chronicle than to a form or builder (it is not Charred for Burning Wheel). The world's timeline decides what exists for each birth year, so the same place gives different lives in different decades.

## Operating Context

- Session 0 is mandatory and is character creation. It can be long.
- Usually played at a PC with the GM and a player side by side.
- There is a separate **paper version** of the game, simpler and different. Deep mode (this app) is its own experience with heavier math and weighting that only a computer can handle. It is not a mirror of the paper rules.

## Capabilities and Constraints

- **The app rolls the dice.** d10 pool, each die at 6+ is a success, counted against an Obstacle (Ob). Pool = path dice + attribute modifier + one fork at most.
- **One app with roles.** A GM key unlocks GM features (content editing, export). Players use the same app without it. Players can't add content.
- **Content is data.** Places (tags with intensity plus one unique feature), opportunities, tables, paths and traits must keep a consistent format the GM can edit.
- **Language:** Portuguese, both the interface and the game terms.
- **Undecided:** exact rules (point-buy budget, stopping early vs a chosen age, tie rule, what risk Verão carries), the era (around 1000-1200 or the 1300s), and the content itself, which Exile is writing.

## Evidence on Hand

- Design brief: `/mnt/project-files/sistema/design-brief-criacao.md` (project files, not in this repo).
- Sample character for mockups: Vanilla, born 1296 in Darsburg (Rural 3, Religiosa 1, abandoned silver mine), campaign year 1320.
- No real players, testimonials or finished content tables exist yet. Do not invent them.

## Product Principles

1. **The player chooses where to try, the dice decide, and the result is text to read.** That's the core loop. Every screen serves it.
2. **Surprise over control, but with a reason.** Random outcomes create attachment. Losses must have a cause and texture.
3. **Few choices, and each one carries weight.** Avoid forms, point boxes and giant lists.
4. **Process over time.** The life unfolds step by step. Don't leave the bookkeeping for the end.
5. **Works without a GM in the room.** Anything the GM would explain aloud, the app must make clear on its own.
