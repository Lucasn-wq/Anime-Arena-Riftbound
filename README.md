# Anime Arena: Riftbound

A short **2D pixel-art Java/libGDX anime crossover RPG**! Choose your hero, explore the Crossroads and three dangerous regions, master character-specific abilities, defeat strange monsters, and face **three cinematic guardians** to seal the rifts between worlds.

Play the **full RPG adventure** or jump into a fast **three-boss classroom challenge** with a final score and rank.

> **Upload status:** The repository documentation is live. The source code and game assets are being transferred separately. Until the upload is finished, use the complete project ZIP provided in the accompanying ChatGPT conversation.

## How to Play

### Option 1: Windows — Easy Start (recommended)

1. Download the complete game project archive and extract it.
2. Open the `AnimeArenaRiftbound` folder.
3. Double-click **`START_GAME_WINDOWS.bat`**.

On first launch, Easy Start downloads Java 17 and Gradle to a local project tools folder if they are missing. The game may also download libGDX dependencies once. An internet connection is needed on the first run.

### Option 2: VS Code / IntelliJ IDEA / Terminal

Open the project folder with Java 17+ and Gradle installed. Run:

```bash
gradle :lwjgl3:run
```

## Controls

| Action | Controls |
| --- | --- |
| Move | **WASD** or **Arrow Keys** |
| Sprint | **Shift** |
| Talk, enter buildings, use portals | **E** |
| Journal / objectives | **Q** |
| Save and open menu (overworld) | **Esc** |
| Choose battle skill | **1–4** or **Up/Down + Enter** |
| Title menu navigation | **Up/Down + Enter** or mouse |
| Start PLAY / DEMO | **1** / **2** |
| Continue adventure | **C** |
| Help / Settings | **H** / **S** |
| Toggle audio | **M** |

**Difficulty:** Choose **Easy**, **Normal**, or **Veteran** on the title screen or in Settings. Your selection is saved between launches and applies to PLAY, DEMO, and future encounters when continuing a saved adventure. Easy reduces enemy health and attack; Normal uses the intended balance; Veteran increases enemy strength.

**Combat tip:** Watch enemy attack warnings. Guarding helps against heavy strikes, and each completed turn restores **1 energy point**.

## Highlights

- **Six playable heroes:** Frieren, Yugi, Edward Elric, Saiki Kusuo, Subaru Natsuki, and Satoru Gojo, each with signature abilities and character dialogue.
- **Two modes:** **PLAY** (10–15 minute full campaign target) and **DEMO** (3–5 minute classroom boss-rush target).
- **Four areas:** Crossroads Village, Whispering Forest, Cursed Ruins, and Abyss Citadel.
- **Three cinematic bosses:** Forest Guardian, Cursed Duelist, and Abyssal Dragon, with phases and bespoke attack presentation.
- **Pixel-art action and exploration:** Animated player characters, unique monsters, villagers, summons, and spell effects.
- **Original music and sound:** Distinct exploration themes, boss music, and an escalating final-boss soundtrack.
- **Progression:** Level up to 10, save progress, unlock Gojo by clearing PLAY, and see character-specific endings.
- **Classroom results:** Timed boss rush with performance stats and a rank from D to S.
- **Quality-of-life:** Difficulty selection, volume settings, battle retries, and helpful controls screens.

## Project Layout

```text
AnimeArenaRiftbound/
├── assets/                 # Game sprites, maps, music, SFX
├── core/src/main/java/     # RPG systems, screens, and combat
├── core/src/test/java/     # Logic regression tests
├── lwjgl3/                 # Desktop launcher
├── scripts/                # Alternate run/check scripts
├── tools/                  # Asset development helpers
├── docs/                   # Art and milestone previews
├── START_GAME_WINDOWS.bat
├── START_GAME_WINDOWS.ps1
├── build.gradle
└── settings.gradle
```

## Technical Details

**Language:** Java 17  
**Framework:** libGDX / LWJGL3  
**Build tool:** Gradle  
**Primary platform:** Windows desktop  
**Current development version:** **25**, documented in the changelog. The game itself is named simply **Anime Arena: Riftbound**.

## Credits & Fan-Project Notice

Created as a **noncommercial educational fan project** for classroom demonstration and peer review. Characters and series referenced belong to their respective rights holders. No endorsement or affiliation with those rights holders is claimed. Game art and music were developed for this project.
