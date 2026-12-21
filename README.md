# Screen-reader mods for video games: best practices

These are my personal experiences after a year of working on screen-reader mods for games as a hobby, as a blind player and a non-programmer who vibe-codes with AI (Claude Code). No guarantees: I share them in the hope that others get something out of them. Improvements and additions are very welcome.

Why I wrote this: I found that everyone reinvents the wheel. Yet if you see a game as a system, and making an accessibility mod as a systematic analysis of that game, top down from the general to the specific, many of the same things help in many different games. So the heart of it is how you approach a game: research it as a system first, and only then play and build. That gives a general recipe. You still have to adapt it to each game, and it does not work for every kind of game: some are very hard to make accessible, such as real-time first-person 3D shooters and online MMORPGs.

I also found that your mindset shows in the end result. A mod gets better when working the game out and getting it right is the fun part, not just a hurdle before you can play.

The measure throughout: what a blind player can do unaided, not how much text is spoken.

## 1. Pick a game that can be modded

- **First search online whether an accessibility mod for the game already exists, finished or partial**, before you start with enthusiasm yourself. Improving or finishing one beats starting over.
- The kind of game matters most. Turn-based games, story games, point-and-click, and strategy games and RPGs with a pause are good candidates. Real-time first-person 3D shooters are hard: everything hangs on aiming and moving in time.
- Online multiplayer is mostly off limits: anti-cheat and the terms of service forbid running your own code, and a mod can get a player banned.
- Never touch copy protection. Read the game's data instead.
- Check before you start: can it be played offline, is there anti-cheat, what does the licence allow, and is there a modding scene with a loader?

## 2. Research before you build

- **Look for existing mods.** Mods by sighted modders are the richest source: a translation mod shows where all the text passes, a controller mod shows focus and input, a fix or co-op mod shows the game's rules. Mods for other games on the same engine help too. Look on GitHub, Nexus Mods, audiogames.net and accessiblegaming.wiki.
- **Use the game's own help.** Built-in narration or a controller focus, its accessibility settings (quick-time events without a time limit, aim assist), and mods that remove barriers such as minigames.
- **Look for the developer and debug tools left in the game**: debug menus, a console, cheat commands, test levels, logging. They let you reach any scene, read the game's state and test your mod.
- **Get the tools to read the game.** Unity with Mono: ILSpy. Unity with IL2CPP: Il2CppDumper or the loader's interop assemblies. Unreal: UE4SS and its dumps. A shipped `.pdb` names every function. Native code without symbols: Ghidra, last, one function at a time.
- **Read the game's files before you write the mod.** Scripts, levels, texts and settings outrank the internet.
- **Write the mod in the language the game or its loader speaks**: C# for Unity (BepInEx 5 for Mono, BepInEx 6 for IL2CPP, or MelonLoader), C++ or Lua for Unreal (UE4SS), the game's own script language where it has one. Then the game's own types and names are at hand.
- **Prove the route first.** Your code loads, speaks through the screen reader, reads one screen, presses one button, walks the character and pauses the game. If one of these fails, change the route or the game.
- **Build top down, per system.** Hook where everything of one kind passes (all text, all menus, all focus), never screen by screen. Then go through the screens in the order a player meets them.

## 3. Build your tools before the mod

- **A bridge**: a small mod inside the running game that reads requests from a file and writes answers back; with Claude Code a small script on that file is enough, no MCP server needed. Queries (where am I, what is near, which screen is open) only read. Actions (press, walk) are separate and refuse a request that has gone stale. Your AI session uses it to look along, test and find things out without you playing. Keep it local, off by default, and out of the release.
- **A map tool**: reads the static world from the game files, without the game: per area the exits, doors, things to use and people. The level files usually need the engine's own extraction tools first.
- **A log of what the mod says**: every line it speaks, which the bridge hands back, so the AI hears what you would hear.
- **Lay the map beside the bridge.** The map says what should be there, the bridge what is there now; a difference is a finding.

With the bridge and the map, the AI can build most of the first version itself, without you finding everything out in the game.

## 4. What a blind player needs

- Say no more and no less than a sighted player sees or hears. Never speak developer names: they spoil and confuse.
- Text first: no tones, 3D audio or beacons where words can do it.
- Order things like a MUD: where you are, the ways out, what changed. Details on request.
- Every action on a key; nothing is typed. No numpad and no Alt plus a letter: laptops lack the one, and the other collides with menus and screen readers. The same key means the same everywhere.
- Everything reachable behind a key; unprompted only what is short and new.
- Give direction as a clock position or a compass with a fixed north, plus a distance.
- Act through the game's own commands, not simulated keys or clicks: let its pathfinding walk, use its aim assist, pass on what it shows.
- In a real-time game, a tactical pause or slow motion comes first.
- Fleeting text can be read back. A failure is said in one sentence: what, where, what now.

## 5. Speech and braille

- Send the same text to speech and braille through one exit.
- The **NVDA Controller Client** (from NV Access) has a call for speech and one for braille; your one exit calls both. Use the build that matches the game (32 or 64 bit), load it at runtime so a missing client means silence instead of a crash, and ship its LGPL licence with the mod.
- **Prism** is a separate library that talks to NVDA and to JAWS, other screen readers, SAPI and OneCore: wider reach, but a bigger dependency with behaviour of its own (MPL licence).
- Two ways to speak: replace (the answer to a key stops what was being said) and queue. Keep it at that.

## 6. Working with AI

- You are in charge and you carry the responsibility. The AI is a tool: stay critical and alert.
- Use Claude Code with the strongest model available (Opus or Fable at the time of writing).
- Keep one working document per project in `CLAUDE.md`, which the AI reads at every start: the goal, your decisions, the state, and a working plan with the steps in order and which one is next. The AI does not keep the overview; you need not know every detail, but you do need the plan. One place per fact; updating is replacing; each rule with its reason.
- Make the AI say how it knows each claim: measured, read (where), or assumed. "Assumed" is a task, not an answer. Zero hits count only after a control search that must hit.
- Never let it invent an address or a name; a check confirms that every game name the mod uses exists. AI makes names up.
- Game files, internal names and other mods' notes are full of spoilers. Tell the AI never to pass them on to you.

## 7. How the code should be

AI writes the code and maintains it, so it must stay easy to read and change:

- **Modular**: one subject per file, ordered the way others recognise.
- **A pure core**: sentences, lists and decisions are built and tested without the game; only a thin part touches the game.
- **Config-driven**: texts, keys, names and values in files, not in the code, so translators can work without touching code.
- **Lean**: little code. What the game already does, the mod does not redo.
- **KISS, DRY, YAGNI**: simple, nothing repeated, nothing built for a day that may never come.
- **No defensive programming**: every extra fallback is a moving part, and moving parts bring bugs. Fail clearly where the fault is. The exceptions are input from outside and code running inside the game, where an uncaught error takes the game down.
- **General fixes**: improve the rule at the one place everything passes through, never an exception per screen or per case.
- **Refactor first**, in a commit of its own, then fix; prove that nothing the player hears changed.
- **Built for updates**: hang on names, not addresses, and after each game update let a check say what moved.
- A formatter, a linter and the tests run at every commit.

## 8. How you know it works

- Have all code reviewed by a fresh session that does not know the earlier reasoning. You cannot check the code yourself, so this review is your check.
- Tests are the project's memory: every lesson becomes a test, so it cannot quietly break again. They are not your check: a test that asserts the wrong thing is invisible to you.
- Prove in code what code can prove; start the game only for what only the game decides, and bundle those rounds.
- Test in the real game the way a player plays: silently, in the background, with a throwaway save and profile, never the player's own.
- Measure before you claim anything, even when the outcome looks obvious.

## 9. Give back, and stay within the rules

- Distribute only your own code, never game files or extracts.
- Code without a licence is knowledge only. Credit the work you build on.
- Improving someone else's mod: fork it, keep a changelog from the first change, open an issue, and offer a pull request only once the author agrees.
- Keep issues short and human; some authors ask for no AI-written text.
- Offer what a text layer needs to the shared libraries for the game, so the next modder starts further.

## See also

- [gomods1/skills](https://github.com/gomods1/skills): a set of Claude Code skills for building accessibility mods. I have not tried it myself. Ready-made skills hand the AI a fixed recipe, and every game differs from it somewhere. Use them as input, never as a substitute for researching the game yourself, and review and question everything they produce.

---

By aradix85. Written with AI assistance (Claude Code).

Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): anyone may share and adapt this guide, as long as my name stays with it.
