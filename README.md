# 🌸 Blossom Movie

A native **SwiftUI** app for discovering movies and TV shows. Browse what's trending, explore top-rated titles, search the catalog, watch trailers in-app, and save titles for later — all powered by [The Movie Database (TMDB)](https://www.themoviedb.org/) and the [YouTube Data API](https://developers.google.com/youtube/v3).

<p align="left">
  <img alt="Platform" src="https://img.shields.io/badge/platform-iOS%2018.1%2B-blue.svg">
  <img alt="Swift" src="https://img.shields.io/badge/Swift-5.0-orange.svg">
  <img alt="UI" src="https://img.shields.io/badge/UI-SwiftUI-green.svg">
  <img alt="Persistence" src="https://img.shields.io/badge/Persistence-SwiftData-purple.svg">
</p>

---

## ✨ Features

- **Home** — A hero banner plus horizontally scrolling rows of Trending Movies, Trending TV, Top Rated Movies, and Top Rated TV.
- **Upcoming** — A vertical list of upcoming movie releases.
- **Search** — Search movies or TV shows by title, with a grid of poster results.
- **Title detail** — Tap any title to see its overview and stream the trailer in an embedded YouTube player.
- **Downloads** — Save titles locally with SwiftData and remove them with a swipe.
- **Async image loading** — Posters and banners load asynchronously with progress placeholders.
- **Graceful error handling** — Typed errors surface friendly messages in the UI.

## 📱 Requirements

- iOS **18.1+**
- Xcode **16+**
- Swift **5.0**
- A free **TMDB API key** and a **YouTube Data API key**

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone git@github.com:omar-mostafa205/Blossom-Movie.git
cd Blossom-Movie
```

### 2. Add your API keys

The app reads its configuration from `BlossomMovie/APIConfig.json`. It ships with placeholder values — replace them with your own keys:

```json
{
    "tmdbBaseURL": "https://api.themoviedb.org",
    "tmdbAPIKey": "YOUR_TMDB_API_KEY",
    "youtubeBaseURL": "https://www.youtube.com/embed",
    "youtubeAPIKey": "YOUR_YOUTUBE_API_KEY",
    "youtubeSearchURL": "https://www.googleapis.com/youtube/v3/search"
}
```

- **TMDB key** — create a free account at [themoviedb.org](https://www.themoviedb.org/settings/api) and request an API key.
- **YouTube key** — create a project in the [Google Cloud Console](https://console.cloud.google.com/), enable the *YouTube Data API v3*, and generate an API key.

> ⚠️ **Keep your keys private.** Don't commit real keys to a public repository. Consider untracking the file locally with `git update-index --skip-worktree BlossomMovie/APIConfig.json` after you fill it in.

### 3. Build and run

Open `BlossomMovie.xcodeproj` in Xcode, select an iOS 18.1+ simulator or device, and press **⌘R**.

## 🏗️ Architecture

The app follows a lightweight **MVVM** pattern using SwiftUI's `@Observable` view models and SwiftData for persistence.

```
BlossomMovie/
├── BlossomMovieApp.swift        # App entry point; sets up the SwiftData model container
├── ContentView.swift            # Root TabView (Home · Upcoming · Search · Download)
│
├── Models
│   ├── Title.swift              # @Model title (movie/TV) + TMDB decoding
│   └── YoutubeSearchResponse.swift
│
├── Networking
│   ├── DataFetcher.swift        # Builds URLs, fetches & decodes TMDB / YouTube data
│   ├── APIConfig.swift          # Loads API keys from APIConfig.json
│   ├── APIConfig.json           # API configuration (keys live here)
│   └── Errors.swift             # Typed APIConfig & Network errors
│
├── View Models
│   ├── ViewModel.swift          # Home & Upcoming feeds, trailer lookup
│   └── SearchViewModel.swift    # Search results
│
├── Views
│   ├── HomeView.swift
│   ├── UpcomingView.swift
│   ├── SearchView.swift
│   ├── DownloadView.swift
│   ├── TitleDetailView.swift    # Overview + embedded trailer
│   ├── YoutubePlayer.swift      # WKWebView-backed YouTube embed
│   ├── HorizontalListView.swift # Reusable horizontal poster row
│   └── VerticalListView.swift   # Reusable vertical list (with swipe-to-delete)
│
└── Constants.swift              # Strings, icons, poster URL helpers, view modifiers
```

**Data flow:** A view's `.task` asks a view model to fetch → the view model calls `DataFetcher` → `DataFetcher` builds the request from `APIConfig` and decodes the JSON into `Title` models → the view observes the view model's `FetchStatus` and renders the loading, success, or error state.

## 🛠️ Built With

- **SwiftUI** — declarative UI
- **SwiftData** — local persistence for saved/downloaded titles
- **async/await** — concurrent networking
- **WebKit** — embedded YouTube trailer playback
- **TMDB API** — movie & TV metadata and posters
- **YouTube Data API** — trailer lookup

## 📄 License

This project is provided as-is for educational and personal use. Movie and TV data is provided by TMDB; this product uses the TMDB API but is not endorsed or certified by TMDB.
