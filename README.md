# GameMatch : Mood-Based Video Game Recommender

**Course:** Mobile Computing  
**Group Members:**
* Hachi Kawthar Khadidja - `kawthar.hachi@etu.cyu.fr`
* Taguelmimt Badis - `badis.taguelmimt@etu.cyu.fr`



## 1. Concept
**GameMatch** is an offline-first Android app that recommends video games based on a player's current mood and gaming platform.
* **Mood & Platform Filter:** Users select **1 to 3 moods** and a target platform.
* **Shake-to-Discover:** Shaking the phone uses the accelerometer to pick two random moods and launch a search automatically.
* **Ranked Results & Favorites:** Displays up to the **top 10** matching games with percentage scores, explanations, external store links, and a persistent SQLite favorites list.



## 2. Architecture (MVVM + Repository Pattern)
The project separates UI rendering, matching logic, and SQLite storage into four layers:

```mermaid
flowchart TB
    subgraph UI ["UI Layer"]
        Splash[SplashActivity]
        Main[MainActivity]
        Mood[MoodFragment + ShakeDetector]
        Results[ResultsFragment]
        Favs[FavoritesFragment]
        Details[GameDetailsActivity]
    end

    subgraph State ["State & Domain"]
        VM[GameViewModel<br/>LiveData]
        Engine[MatchingEngine<br/>Platform Filter & Mood Scoring]
    end

    subgraph Data ["Data Layer (Offline-First)"]
        Repo[GameRepositoryImpl]
        DAO[GameDao]
        DB[(Room SQLite DB)]
        JSON[JsonCatalogLoader<br/>assets/games.json]
    end

    subgraph Background ["Background"]
        App[GameMatchApplication]
        Service[GameReminderService]
    end

    Mood & Results & Favs & Details <--> VM
    VM --> Engine
    VM <--> Repo
    Repo <--> DAO <--> DB
    App --> Repo
    JSON -.->|First-Launch Seed| DB
    Main <-->|onPause / onResume| Service
```

* **`data/`**: Room `@Entity` (`Game`), `AppDatabase`, `Converters` `GameDao`, `JsonCatalogLoader`, and `GameRepositoryImpl`
* **`domain/` & `matching/`**: Pure Java `MatchingEngine` and `MatchResult` (no Android dependencies, unit-tested in `MatchingEngineTest`).
* **`ui/`**: `GameViewModel` (holds `LiveData` across rotations) and Activities/Fragments.



## 3. Matching Algorithm (`MatchingEngine`)
1. **Platform Filter:** Skips games that do not support the selected platform (unless `"Any platform"` is chosen).
2. **Recall Score Formula:** Counts how many selected moods match the game's tags and calculates a percentage:

   $$
   \text{Score} = \text{round}\left(\frac{100.0 \times |\text{matchedMoods}|}{|\text{selectedMoods}|}\right)
   $$

3. **Explanation & Ranking:** Builds a readable summary, sorts descending by score, and returns the **top 10** results.



## 4. Navigation & Intents

```mermaid
flowchart LR
    A[<b>SplashActivity</b>] -->|Explicit Intent| B[<b>MainActivity</b>]
    
    subgraph MainActivity
        B --> C[<b>MoodFragment</b>]
        C -->|Find my game| D[<b>ResultsFragment</b>]
        B <--> E[<b>FavoritesFragment</b>]
    end

    D -->|Explicit Intent + Score| F[<b>GameDetailsActivity</b>]
    E -->|Explicit Intent| F
    F -->|Implicit Intent ACTION_VIEW| G((External Store / Browser))
    Main <-->|Explicit Intent<br/>fav_count| H[<b>GameReminderService</b>]
```

* **Explicit Intents:** `SplashActivity` $\rightarrow$ `MainActivity`, `Results`/`Favorites` $\rightarrow$ `GameDetailsActivity` (passing game ID, score, and explanation), and `MainActivity` $\leftrightarrow$ `GameReminderService`.
* **Implicit Intents:** `GameDetailsActivity` opens the game's `storeUrl` in the browser (`Intent.ACTION_VIEW`).



## 5. Background Service & Sensor Lifecycle
* **`GameReminderService` (`Service`):**
    * `GameMatchApplication` initializes the database on startup.
    * `MainActivity` observes `viewModel.getFavorites()` to keep `cachedFavCount` updated in real time.
    * When leaving the app (`onPause()` with `cachedFavCount > 0`), `MainActivity` starts `GameReminderService`, which uses a `Handler` to post a notification after 5 seconds and calls `stopSelf()`. Returning to the app (`onResume()`) calls `stopService()` to cancel pending callbacks.
* **Accelerometer (`ShakeDetector`):**
    * Computes G-force magnitude from $(x, y, z)$ acceleration against gravity ($g \approx 9.81\text{ m/s}^2$). Exceeding $2.3g$ triggers a random 2-mood search.
    * Registered in `MoodFragment.onResume()` and unregistered in `onPause()` to save battery.



## 6. Persistence & Third-Party Libraries
* **Room (`2.6.1`) + Bundled JSON (`assets/games.json`):** Offline SQLite storage for the catalog and saved favorites.
* **Glide (`4.16.0`):** Asynchronous cover art loading with disk caching and local fallback drawables.
* **AndroidX Navigation & Material Components:** Bottom navigation bar, `NavHostFragment`, and Material cards/chips.


## 7. Environment, Setup & API Justification

### a. Versions & SDK Configuration
* **IDE:** Android Studio Rabbit 2 | 2026.2.2 Patch 1 (Build `#AI-262.10968.63.2622.16840690`)
* **Runtime / Java:** OpenJDK 25.0.4 (Java 11 bytecode compatibility)
* **Minimum SDK:** API 24 (Android 7.0)
* **Target & Compile SDK:** API 37
* **Key Libraries:** Room `2.6.1`, Navigation `2.8.4`, Lifecycle `2.8.7`, Material `1.12.0`, Glide `4.16.0`

### b. Why We Used API 37 Instead of API 30
Even though our app still runs on older devices down to **API 24** (so API 30 phones/emulators work fine), we kept `compileSdk` and `targetSdk` at **API 37** (the default in Android Studio Rabbit 2) for two main reasons:
1. **AndroidX & Room Compatibility:** The current versions of **Room (`2.6.1`)**, **Material Components (`1.12.0`)**, and **Jetpack Navigation (`2.8.4`)** require a recent `compileSdk` (34+) to build without Gradle resource errors.
2. **Notification Permissions (Android 13+):** Since `GameReminderService` sends background notifications, targeting above API 33 was necessary to properly handle the `POST_NOTIFICATIONS` runtime permission introduced in Android 13.

### c. Build & Run
1. **Clone the repository:**
   ```bash
   git clone https://github.com/kuki-del/GameMatch.git
   cd GameMatch
2. **Open in Android studio**
3. **Sync gradle**
4. **Run the app**