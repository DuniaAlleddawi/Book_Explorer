<div align="center">

# 📚 Book Explorer

**A clean, tabbed Android app for discovering books, viewing their details, and saving your favorites, powered by the Open Library API.**

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white)
![Language](https://img.shields.io/badge/Language-Java-ED8B00?logo=openjdk&logoColor=white)
![UI](https://img.shields.io/badge/UI-Material%20Design%203-757575?logo=materialdesign&logoColor=white)
![API](https://img.shields.io/badge/API-Open%20Library-1F6FEB)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

</div>

---

## 📖 Overview

**Book Explorer** lets users search millions of books through the [Open Library](https://openlibrary.org/developers/api) public API. Results are displayed as cards with cover art, author, and first publication year. Users can open a detailed view of any book and save it to a personal **Favorites** list that persists locally on the device.

The app is organized into three swipeable tabs: **Books**, **Details**, and **Favorites**.

## ✨ Features

- 🔍 **Book search** by title, author, or keyword via Open Library
- 🖼️ **Cover images** loaded and cached efficiently with Glide
- 🔄 **Pull-to-refresh** to reload the current search
- 📄 **Book details** screen with cover, title, author, and publication year
- ❤️ **Favorites** list stored locally using `SharedPreferences` (add / remove with one tap)
- 🔔 **Notifications** reporting load success or failure
- 🗂️ **Tab navigation** using `TabLayout` + `ViewPager2`
- 🌗 **Material 3 theme** with automatic light / dark (DayNight) support
- ⏳ Loading indicator and friendly error / empty-input messages

## 📱 Screenshots

> Add your screenshots to a `screenshots/` folder and update the paths below.

| Books | Details | Favorites |
|:-----:|:-------:|:---------:|
| ![Books](screenshots/books.png) | ![Details](screenshots/details.png) | ![Favorites](screenshots/favorites.png) |

## 🛠️ Tech Stack

| Category | Technology |
|----------|------------|
| Language | Java |
| Platform | Android SDK |
| UI | Material Components (Material 3), ConstraintLayout, CardView |
| Lists | RecyclerView, SwipeRefreshLayout |
| Navigation | TabLayout, ViewPager2, Fragments |
| Networking | `HttpURLConnection` with `AsyncTask` |
| JSON parsing | `org.json` |
| Image loading | [Glide](https://github.com/bumptech/glide) |
| Local storage | SharedPreferences |
| Testing | JUnit, AndroidX Test (instrumented) |

## 🏗️ Architecture

The app follows a simple single-activity, multi-fragment structure:

```
MainActivity
 └── ViewPager2 (ViewPagerAdapter)
      ├── BooksFragment          → search + results list
      ├── BookDetailsFragment    → selected book + favorite toggle
      └── FavoritesFragment      → saved books list
```

### Component Diagram

```mermaid
flowchart TD
    subgraph UI["UI Layer"]
        MA["MainActivity<br/>(Toolbar + TabLayout)"]
        VPA["ViewPagerAdapter"]
        BF["BooksFragment<br/>Search & Results"]
        BDF["BookDetailsFragment<br/>Details & Favorite toggle"]
        FF["FavoritesFragment<br/>Saved Books"]
        BA["BookAdapter<br/>(RecyclerView)"]
    end

    subgraph DATA["Data Layer"]
        FBT["FetchBooksTask<br/>(AsyncTask)"]
        SB["SelectedBook<br/>(static holder)"]
        BK["Book<br/>(model)"]
        SP[("SharedPreferences<br/>'favorites'")]
    end

    subgraph EXT["External"]
        API["Open Library API<br/>search.json"]
        COV["Open Library Covers"]
        GL["Glide"]
    end

    NH["NotificationHelper"]

    MA --> VPA
    VPA --> BF
    VPA --> BDF
    VPA --> FF
    BF --> BA
    FF --> BA
    BF -->|"execute(url)"| FBT
    FBT -->|"HTTP GET + JSON"| API
    FBT -->|"creates"| BK
    BA -->|"onClick"| SB
    SB -->|"openDetails()"| MA
    BDF -->|"reads"| SB
    BDF <-->|"add / remove"| SP
    FF -->|"reads"| SP
    BA --> GL
    BDF --> GL
    GL --> COV
    BF --> NH
```

### Sequence Diagram: Search & Add to Favorites

```mermaid
sequenceDiagram
    actor User
    participant BF as BooksFragment
    participant FT as FetchBooksTask
    participant API as Open Library API
    participant BA as BookAdapter
    participant MA as MainActivity
    participant BD as BookDetailsFragment
    participant SP as SharedPreferences

    User->>BF: Enter query & tap Search
    BF->>FT: execute(url)
    FT->>API: GET /search.json?q=query
    API-->>FT: JSON response
    FT-->>BF: onSuccess(List<Book>)
    BF->>BA: notifyDataSetChanged()
    BF-->>User: Toast + Notification

    User->>BA: Tap a book
    BA->>MA: openDetails() (SelectedBook set)
    MA->>BD: Switch to Details tab
    BD-->>User: Show title, author, date, cover

    User->>BD: Tap "Add to Favorites"
    BD->>SP: putString(title, author|image|date)
    BD-->>User: Button → "Remove from Favorites"
```

### Data Flow

1. `BooksFragment` builds the request URL and runs `FetchBooksTask` in the background.
2. `FetchBooksTask` calls Open Library, parses the JSON response, and returns a list of `Book` objects.
3. `BookAdapter` renders the list. Tapping an item stores it in `SelectedBook` and switches to the **Details** tab via `MainActivity.openDetails()`.
4. `BookDetailsFragment` shows the selected book and toggles it in the `favorites` `SharedPreferences` file.
5. `FavoritesFragment` reads the saved entries and displays them with the same `BookAdapter`.

## 📂 Project Structure

```
BookExplorer/
├── app/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/bookexplorer/
│   │   │   │   ├── MainActivity.java           # Toolbar, tabs, options menu
│   │   │   │   ├── ViewPagerAdapter.java       # Provides the 3 tab fragments
│   │   │   │   ├── BooksFragment.java          # Search, refresh, results
│   │   │   │   ├── BookDetailsFragment.java    # Book details + favorite button
│   │   │   │   ├── FavoritesFragment.java      # Saved books
│   │   │   │   ├── BookAdapter.java            # RecyclerView adapter
│   │   │   │   ├── FetchBooksTask.java         # Open Library API client
│   │   │   │   ├── NotificationHelper.java     # Notification channel + builder
│   │   │   │   ├── Book.java                   # Book model
│   │   │   │   └── SelectedBook.java           # Holds the currently selected book
│   │   │   ├── res/
│   │   │   │   ├── drawable/                   # search_background, launcher icon layers
│   │   │   │   ├── layout/                     # activity_main, fragment_*, item_book
│   │   │   │   ├── menu/                       # Options menu (About)
│   │   │   │   ├── mipmap-*/                   # Launcher icons
│   │   │   │   ├── values/                     # strings, colors, themes
│   │   │   │   ├── values-night/               # Dark theme
│   │   │   │   └── xml/                        # Backup & data extraction rules
│   │   │   └── AndroidManifest.xml
│   │   ├── androidTest/                        # Instrumented tests
│   │   └── test/                               # Local unit tests
│   ├── build.gradle
│   └── proguard-rules.pro
├── gradle/
│   ├── wrapper/
│   └── libs.versions.toml                      # Version catalog
├── build.gradle
├── settings.gradle
├── gradle.properties
├── gradlew / gradlew.bat
└── README.md
```

## 🌐 API Reference

The app uses the Open Library Search API (no API key required):

```
GET https://openlibrary.org/search.json?q={query}
```

| Field used | Purpose |
|------------|---------|
| `title` | Book title |
| `author_name[0]` | Primary author |
| `cover_i` | Cover ID → `https://covers.openlibrary.org/b/id/{cover_i}-M.jpg` |
| `first_publish_year` | Publication year |

## 🚀 Getting Started

### Prerequisites

- [Android Studio](https://developer.android.com/studio) (latest stable recommended)
- JDK 11 or newer
- An Android device or emulator running **API XX+** *(replace with your `minSdk`)*
- An internet connection

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/DuniaAlleddawi/BookExplorer.git

# 2. Open the project in Android Studio
#    File → Open → select the BookExplorer folder

# 3. Let Gradle sync, then run the app
#    Run ▶ app
```

No API keys or extra configuration are needed.

### Permissions

| Permission | Reason |
|------------|--------|
| `INTERNET` | Fetch book data and cover images |
| `POST_NOTIFICATIONS` | Show load success / failure notifications (Android 13+) |

## 🧪 Testing

```bash
./gradlew test                    # Local unit tests
./gradlew connectedAndroidTest    # Instrumented tests (device/emulator required)
```

## 🗺️ Roadmap

- [ ] Replace `AsyncTask` (deprecated) with `ExecutorService` or Retrofit + coroutines
- [ ] Migrate favorites from `SharedPreferences` to Room database
- [ ] Add pagination / infinite scrolling for search results
- [ ] Use a `ViewModel` + `LiveData` instead of the static `SelectedBook` holder
- [ ] Add more book details (description, subjects, ISBN)
- [ ] Offline caching of search results
- [ ] Unit and UI tests for core flows
- [ ] Arabic localization (RTL support)

## 🤝 Contributing

Contributions are welcome!

1. Fork the project
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m "Add amazing feature"`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for more information.

## 👩‍💻 Author

**Dunia Alleddawi**

- GitHub: [@DuniaAlleddawi](https://github.com/DuniaAlleddawi)

## 🙏 Acknowledgments

- [Open Library](https://openlibrary.org/) for the free book data and cover APIs
- [Glide](https://github.com/bumptech/glide) for image loading
- [Material Components for Android](https://github.com/material-components/material-components-android)

---

<div align="center">

⭐ If you found this project useful, consider giving it a star!

</div>
