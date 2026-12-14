# BDO Helper

A desktop companion app for **Black Desert Online** (EU), written in Kotlin with JavaFX. It bundles the small calculators and trackers a player otherwise keeps in browser tabs: recipe breakdowns, enhancement costs, and boss spawn alerts.

> Personal project. Unofficial fan tool, not affiliated with or endorsed by Pearl Abyss.
> 
<img width="1199" height="827" alt="image" src="https://github.com/user-attachments/assets/40726a57-b8cf-4e83-ae58-bfe2bf0ba507" />


## Features

### Cooking and Alchemy calculators
- Searchable list of all cooking and alchemy recipes, with item icons
- Enter a quantity and get the **full raw-ingredient breakdown**: sub-recipes are expanded recursively and identical ingredients are summed
- Recipes are scraped once and cached locally as JSON, so later launches are instant and work offline

### Enhancement calculator
- Choose the item type, item, target level and your failstack count
- Shows the success chance, expected number of attempts, and expected total cost
- Costs use **live EU market prices** (Black Stones, Memory Fragments, Caphras, Cron Stones, etc.), with a fallback if the market API is unavailable
- Supports multiple gear families (Sovereign, Edana, Kharazad, Preonne, Manos, Deboreka, and others), with optional Cron Stone usage
  <img width="1161" height="694" alt="image" src="https://github.com/user-attachments/assets/b95baa98-3192-460e-9e79-633af98aab2c" />


### Boss timer
- Weekly boss spawn schedule, browsable by day, with countdowns and a "next boss" indicator
- Optional **Discord notifications** through a webhook: pick which bosses you want alerts for, and get a message shortly before each spawn
- Weekly task checklist (resets Thursday)
<img width="1186" height="775" alt="image" src="https://github.com/user-attachments/assets/c809ec3e-7588-4f9f-b74b-6bae862f40c0" />

### Planned
- Node map
- Gathering helper

## Tech stack

| Area | Library |
|------|---------|
| Language / UI | Kotlin 2.2 (JVM 21), JavaFX 21 |
| Async | kotlinx-coroutines (with JavaFX dispatcher) |
| HTTP / scraping | OkHttp, Jsoup |
| Serialization | kotlinx-serialization, Jackson, org.json |
| Code quality | ktlint, detekt |
| Packaging | Gradle `application` + `badass-runtime` / jpackage (bundled runtime image) |

## Project structure

```
src/main/kotlin/com/example/bdoapp/
├── Main.kt, Launcher.kt        # app entry point
├── Model/                      # Recipe, Boss schedule, enhancement chance models
├── Service/                    # market API client, cooking and enhancement calculators
├── UI/                         # JavaFX views (menu, recipes, enhancement, boss timer)
├── Util/                       # navigation, Discord notifications, icon scraper
├── RecipeScraper.kt            # scrapes recipes, caches them as JSON
└── RecipeCache.kt
src/main/resources/             # CSS and ~500 item icons
```

## Build and run

Requires JDK 21.

```bash
./gradlew run                # start the app
./gradlew jpackageImage      # build a standalone app image with a bundled runtime
```

## Data sources

- Recipe data: [incendar.com](https://incendar.com)
- Market prices: [Arsha.io](https://api.arsha.io) world market API
- Item IDs: [BDO Codex](https://bdocodex.com)

## Notes

- The boss schedule is hard-coded and may be off by an hour for a few days around daylight saving time changes.
- The Discord webhook URL is stored locally in your user preferences, never in the repository.
