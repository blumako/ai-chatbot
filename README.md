this is a simple ai chatbot, please note that it requires you to create and paste your own api key from: [https://github.com/blumako/ai-chatbot.git](https://platform.openai.com/api-keys) in order to work!

## Team Member: Joseph Tran

**GitHub Username:** blumako

### Main Role
Gameplay Systems Programmer. I built the fishing minigame end to end: the scene/UI (`fishing_minigame.tscn`), its script (`fishing_minigame.gd`), and the two Resources that configure it, `FishType` (`fishtype.gd`) and `RodType`. The minigame reports its result to the rest of the game through the `fishing_finished(success, fish, value)` signal. I also tuned the difficulty and XP progression of fish in the Inspector.

### Sub-Role
Audio. I chose, imported and wired up the game's music and sound effects, and made them respond to game events.

I used various sound and music files to enhance game juice and feel. Music for the title screen, worlds, victory and lose sounds, boss fight music as well as regular fight music. I also added sound effects such as an attack sound that randomly changes pitch so each consecutive hit sounds different, a splash when a fish is caught, a wind sound when the player dashes, a hit sound when a player takes damage, a cast audio when the player casts their fishing rod, a popping bubble noise when the player gets the bubble treasure in the fishing minigame, and finally catch fail and hook sounds for the minigame sound effects as well.

### Contributions outside of roles
Resolved merge conflicts in `fight_arena.tscn`, `title_screen.tscn`, `title_screen.gd` and `player.gd` so that both branches' work was kept and don't conflict. 

### Joint contributions
The fight arena, player and boss code made by Doga and David respectively, read my `FishType` Resource (`is_boss`, `xp`, `pattern`) I created the default fish carp resource, and I added audio calls (and a fade in this case) to scripts that teammates own such as in fight_arena.gd:  https://github.com/dogamujde/fishing-game/blob/98ab50bbd8b73a0a44c96e43f041ddcd39049f2e/scripts/fight_arena.gd#L339-L351
Resource inheritance: https://github.com/dogamujde/fishing-game/blob/98ab50bbd8b73a0a44c96e43f041ddcd39049f2e/Resources/Fish/Boss.tres#L1-L18
const DEFAULT_FISH := preload("res://Resources/Fish/Carp.tres")

____________________________________________________________________________________________________________________________________________________________________________________________________________________

### Competency Claim(1): Game Systems [Mastered]

**GitHub Username:** [blumako]
**Relevant Game System(s):** Fishing minigame, `FishType`, `RodType`

#### Claim
I implemented the fishing minigame as a state machine driven by Resources, extended it with an optional treasure "bubble" mechanic, and tuned the difficulty progression of the fish.

#### Technical Approach
**Scene structure.** The minigame is a `CanvasLayer` scene containing the bar track, catch bar, fish icon, treasure icon, progress meter, name label, sound players and a particle burst. The script finds its nodes through unique names (`%BarTrack`, `%CatchBar` etc.), so the layout can be rearranged in the editor without breaking the script. Bar and fish positions are stored as 0 to 1 values and converted to pixels from the track's size, so the logic does not depend on the UI's dimensions.

**State machine.** The minigame moves through `CASTING, BITE, HOOK, PLAY, END` inside `_physics_process`. In `PLAY`, the player holds a button to push the catch bar up against gravity and drag, with a damped bounce at the ends of the track. The fish follows one of four movement patterns chosen by `FishType.pattern`, scaled by its difficulty. Catch progress rises while the bar overlaps the fish and drains otherwise.

**Data-driven design.** Both inputs to the minigame are Resources, so content is data rather than code:
- `FishType` defines a fish: name, sprite or animation frames, tint, `is_boss`, bite timing, treasure chance, difficulty, movement pattern and XP. Numeric properties use `@export_range` to keep Inspector values in bounds.
- `RodType` defines the player's equipment. The minigame reads its bar acceleration, drag, gravity and size bonus, plus multipliers for bite rate, hook window, hit freeze, escape drain and treasure chance.

The same `FishType` is read by other systems: the fight arena uses `is_boss` to choose the boss script and music, and `xp` for the reward, and the boss script reads `pattern`. I chose Resources over hard-coded values or per-fish scripts so fish and rods can be duplicated and tuned in the editor, and so the minigame and the fight read one definition that can't drift apart.

**Treasure.** The treasure spawns at a random height on the track when the fish is hooked. The bar must overlap it for 1.5 cumulative seconds, and the time drains slowly when the bar leaves, so brief slips are forgiven. Collecting it gives +50% XP, awarded only if the fish is caught. A rod's treasure multiplier raises the spawn chance.

**Difficulty progression.** Each fish's challenge is set by two data fields, `difficulty` and `pattern`, so I tuned the whole progression in the Inspector without touching code. Raising `difficulty` makes the same pattern harder, while changing the pattern changes how the fish moves. XP rises along the same curve so harder fish are worth more.

For example: Carp has pattern smooth, difficulty 0.45, and xp value 40 as it is a tutorial or starter area fish. However, the boss fish is the final progression, and it has difficulty 0.9, pattern chaotic, and xp value 200 as a result.

#### Development and Iteration
- The fish minigame overlap originally tested a single point which made it hard to make progress in progress bar. So, I made it so that it checks if both fish rect and the bar rect overlap or not in order to give a more forgiving experience.[(https://github.com/dogamujde/fishing-game/blob/98ab50bbd8b73a0a44c96e43f041ddcd39049f2e/scripts/fishing_mini_game.gd#L284-L288)]
- The meter could sit empty for 5 seconds before the fish escaped. I replaced it with a shorter grace period instead of 1.25 seconds. [(https://github.com/dogamujde/fishing-game/blob/bb67cc0fe242194458e57e08b33e6b5770fdb012/scripts/fishing_mini_game.gd#L30)]
- I raised Bass' difficulty from 0.2 to 0.45 after finding it was caught as easily as the first fish. [(https://github.com/dogamujde/fishing-game/blob/bb67cc0fe242194458e57e08b33e6b5770fdb012/Resources/Fish/Bass.tres#L15)]

#### Testing and Evaluation
I temporarily set `treasure_chance` to 1.0 so the treasure appeared on every catch, then returned it to 0.15 in order to test functionality, as well as edge cases such as failing with the treasure already collected. I also tested various difficulty values and each pattern to see how they affected gameplay and ability to actually catch the fish.

Dhruv actually told me that the first prototype for carp was too difficult to catch, so I made sure to tweak its difficulty in order to reflect its role as a starter fish. Afterwards, after playtesting and keeping his thoughts in mind I was able to move towards a nice progression in difficulty for each respective fish for the minigame -> carp, bass, pike, boss.

### Your Contribution
I built the entire resource section, FishingMiniGame scene, and fishing minigame scripts that are used for every fish in the game and part of the core gameplay loop. I used a youtube tutorial to help me build the scripts and scene, and I did use Claude in order to help me build/test the functionality of the treasure code as well.

#### Supporting Evidence
- [[Scene](https://github.com/dogamujde/fishing-game/commit/5cf8952d17bb770eb020811ef3d7d640696b528e#diff-1a905184a794f2ad1e3f6a53f2e5973c4b43b6f649ecb33f6f1e1f5b8884e9d4)]: Set up foundations of fishing minigame scripts/scene which I would later flesh out and finish building into [finished product](https://github.com/dogamujde/fishing-game/commit/ee6d615a43546f90117ad789878c77d79d8fe978)
- [[Fish](https://github.com/dogamujde/fishing-game/commit/5cf8952d17bb770eb020811ef3d7d640696b528e)]: Added the base fish resource that gets inherited in other scripts
- [[Treasure](https://github.com/dogamujde/fishing-game/commit/f570979550b44cf3251df09f93a38a5508a51dc8)]: Added bubble treasure that gets more tinted gold as bar overlaps it -> player is aware that the bubble is functioning and being collected rather than just a design feature. Chance to spawn also tweaked to 0.15 in order to reflect rarity and incentivize players to go for it.

____________________________________________________________________________________________________________________________________________________________________________________________________________________


### Competency Claim(2): Game Design Reasoning [Developed]

**GitHub Username:** blumako
**Relevant Game System(s):** `FishType` difficulty and XP, treasure, minigame loop

#### Claim
I used design reasoning to shape the fish progression and the treasure mechanic, and revised them against how they played.

#### Technical Approach
- **Progression:** each later fish uses a harder pattern and higher difficulty, and gives more XP, so the reward matches the challenge. For example, carp has a 0.2 difficulty and smooth pattern with an xp value of 50, which makes sense for a starter fish, whereas the boss as the final fish in the game has movement pattern chaotic and a 0.9 difficulty, but an xp reward of 200.
- **Risk vs reward:** the treasure asks the player to leave the fish to chase a bonus. Progress drains while the bar is off the fish, so going for it costs something. The slow decay on the treasure timer keeps the choice from being all or nothing.
- **Fairness:** The grace period of 1.25 seconds keeps failure from feeling sudden and gives time to adapt to fish movement.

#### Development and Iteration
https://github.com/dogamujde/fishing-game/commit/a26355f17ce165966205c933831a9b6974a6e0f2. I changed difficulty, movement pattern, and XP values for the boss and bass.tres files in order to reflect their position in the game progression respectively. 

#### Testing and Evaluation
Dhruv stated that the original carp was too difficult for him to catch as a starter fish so I changed its difficulty to 0.2 from 0.45.

### Your Contribution
I built the fishing minigame (resources, scenes, fishing_minigame.gd). Claude was used to help with treasure logic.

#### Supporting Evidence
- https://github.com/dogamujde/fishing-game/commit/a26355f17ce165966205c933831a9b6974a6e0f2: changing fish minigame difficulties for specific fish respectively in response to Dhruv's and my own playtesting
- https://github.com/dogamujde/fishing-game/commit/f570979550b44cf3251df09f93a38a5508a51dc8: - added treasure/golden bubble to add risk/reward mechanism to fishing minigame

____________________________________________________________________________________________________________________________________________________________________________________________________________________


### Competency Claim(3): Interaction Design [Mastered]

**GitHub Username:** blumako
**Relevant Game System(s):** Feedback in the fishing minigame, player, boss and fight arena

#### Claim
I designed audio and layered feedback so players can read what is happening and respond in time, and I evaluated it with playtesters.

#### Technical Approach
- **Redundant cues:** the hook prompt fires a flash, a UI punch and a sound together, so a player who misses one still gets the others, and the cue works with sound off. The hook window is 0.6 s scaled by the rod, so the cue has to be perceived quickly, which justifies a quick, sharp sound for the player to react fast to. `const BASE_HOOK_WINDOW := 0.6`
- **Layered outcome feedback:** a catch combines a sound, a particle burst, a shake and a UI punch, with a stronger shake than a failure (10 vs. 5), so the outcomes feel different. This enhances game feel/juice in that the game feels responsive and varies greatly between whether or not the player wins or loses, so wins feel all the more rewarding. [https://github.com/dogamujde/fishing-game/blob/bb67cc0fe242194458e57e08b33e6b5770fdb012/scripts/fishing_mini_game.gd#L298-L301](https://github.com/dogamujde/fishing-game/blob/bb67cc0fe242194458e57e08b33e6b5770fdb012/scripts/fishing_mini_game.gd#L161-L189)
- https://github.com/dogamujde/fishing-game/blob/bb67cc0fe242194458e57e08b33e6b5770fdb012/scripts/fishing_mini_game.gd#L298-L315
- **One sound per event:** hook, catch, fail, treasure, attack, hurt, victory and loss each sound different, so state can be read by ear. Repeated sounds such as attack vary in pitch so they do not feel mechanical. https://github.com/dogamujde/fishing-game/blob/bb67cc0fe242194458e57e08b33e6b5770fdb012/scenes/player.tscn#L56-L57
- **Music that supports the loop:** regular and boss fights use different tracks, the music fades before the result jingle so the jingle is audible, and it keeps playing during tutorial pauses (`process_mode = Always`). https://github.com/dogamujde/fishing-game/blob/bb67cc0fe242194458e57e08b33e6b5770fdb012/scripts/fight_arena.gd#L327-L329
- **Alternatives considered:** I considered creating an autoloader in order to keep audio tracks playing across scenes, however, I decided against it as the cost simply outweighed the need as most audio clips were only used within their specific scene.

#### Development and Iteration
First version of audio: https://github.com/dogamujde/fishing-game/commit/8f4555fed4da35602e6efb94aec90aa5d0e6c6b4
As a result of feedback of needing more responsive audio, music: https://github.com/dogamujde/fishing-game/commit/c976af7240fa17e33a26fbc02ef02032c7845d98

#### Testing and Evaluation
Dhruv commented that the hook sfx was too jarring and loud, so I adjusted the volume to be quieter as a result.
A tester also suggested that the boss music was too loud, so I also adjusted its volume to be quieter as well (-5.0 dB)
Needed to fix boss/fight music not playing anymore after merging: moved play logic from under _ready() which returned too early to after the boss cutscene ends.
https://github.com/dogamujde/fishing-game/commit/fc966c9ebc0b0f654ddf5ade0c9b24c00dfe1f77

### Your Contribution
I chose and imported the sounds, placed the triggers, and designed the layered feedback. I used Claude (an AI assistant) for helping to structure the music fade 

#### Supporting Evidence
- https://github.com/dogamujde/fishing-game/commit/fc966c9ebc0b0f654ddf5ade0c9b24c00dfe1f77 - fixed boss music not being able to play
- https://github.com/dogamujde/fishing-game/commit/c976af7240fa17e33a26fbc02ef02032c7845d98 - Added bulk of audio effects and music, and their associated code as well.
- From Response Form: Isais: "Enjoyed how responsive and fluid the game felt, loved the boss fight music, said it reminded him of Dragon Ball Z, quite loud though and suggested a sound setting." - shows that music audio needed to be adjusted according to tester, and it was
- From Response Form: Brandon: "Enjoyed the feel of the reeling mechanic of the game and the sound effects of it as well"
- https://github.com/dogamujde/fishing-game/blob/bb67cc0fe242194458e57e08b33e6b5770fdb012/scripts/fishing_mini_game.gd#L298-L315 - fishing minigame responsiveness functions to enhance gameplay/feel: shake, punch, flash

____________________________________________________________________________________________________________________________________________________________________________________________________________________

### Competency Claim(4): Versioning and Team Development [Developed]

**GitHub Username:** blumako
**Relevant Game System(s):** Git workflow, pull request

#### Claim
I resolved merge conflicts between my `minigame` branch and `main` without losing either side's work.

#### Technical Approach
Both branches changed the same files, so I resolved each by deciding what to keep:
- `player.gd`: kept my hurt sound alongside `main`'s grace timer and hitstop, with the sound before the hitstop. https://github.com/dogamujde/fishing-game/commit/a4a0d03a1d207eb9d1fb07ba1d6f16cd11b3b34a
- `fight_arena.tscn`: kept my audio nodes and resources and `main`'s dodge meter and style boxes. https://github.com/dogamujde/fishing-game/commit/a2820d79bc19d813f8412bc47e116786952aa22a
- `title_screen.gd` and `title_screen.tscn`: kept my music and `main`'s button focus and new art, and dropped an unused font. https://github.com/dogamujde/fishing-game/commit/c976af7240fa17e33a26fbc02ef02032c7845d98
- `fight_arena.gd`: combined my music code with `main`'s new boss intro. https://github.com/dogamujde/fishing-game/commit/a2820d79bc19d813f8412bc47e116786952aa22a

After each merge I opened the project in Godot to check the scene loaded, and confirmed `git pull origin main` reported "Already up to date" before the pull request.

#### Development and Iteration
After the merge I found that new files from `main` (`BossIntro`, the boss tutorial images) were not recognised until Godot rescanned the project, and that my `play()` call for boss music was skipped. https://github.com/dogamujde/fishing-game/commit/fc966c9ebc0b0f654ddf5ade0c9b24c00dfe1f77


#### Testing and Evaluation
I checked the merged game in order to test functionality: whether or not scenes loaded, music played in regular and in boss fights, and whether or not Bryan's dodge meter shows.

### Your Contribution
I resolved merge and code conflicts multiple times peacefully without overwriting anyone's work. Claude helped review fight_arena.gd for a merge conflict.

#### Supporting Evidence
- https://github.com/dogamujde/fishing-game/commit/a4a0d03a1d207eb9d1fb07ba1d6f16cd11b3b34a - Fixed code conflict and kept Doga's hitstop and my hurt sfx
- https://github.com/dogamujde/fishing-game/commit/a2820d79bc19d813f8412bc47e116786952aa22a - fixed merge conflict and kept Bryans's dodge meter with my audio nodes as well as combining my music code with Jason's new boss intro
- https://github.com/dogamujde/fishing-game/commit/c976af7240fa17e33a26fbc02ef02032c7845d98 - Fixed merged conflict, deleting an outdated font, and keeping my code for the title screen music as well
