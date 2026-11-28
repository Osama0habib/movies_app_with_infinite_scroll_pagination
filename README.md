# 🎞️ Movies App

A TMDB movies app built with Flutter, Clean Architecture and BLoC, with infinite-scroll pagination and in-app YouTube trailers.

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white) ![BLoC](https://img.shields.io/badge/BLoC-1389FD?style=for-the-badge&logo=flutter&logoColor=white) ![TMDB](https://img.shields.io/badge/TMDB_API-01B4E4?style=for-the-badge&logo=themoviedatabase&logoColor=white)

## ✨ Features

- Now-playing carousel, plus popular and top-rated lists
- "See more" screens with infinite-scroll pagination
- Movie details with genres and recommendations
- YouTube trailer player
- Shimmer loading and animations

## 🧰 Tech Stack

| Area | Used |
|---|---|
| Architecture | Clean Architecture (entities, use cases, repositories) |
| State management | flutter_bloc |
| Functional errors | dartz |
| DI | get_it |
| Networking | Dio |
| Pagination | infinite_scroll_pagination |
| UI | carousel_slider, cached_network_image, shimmer, animate_do, google_fonts |
| Video | youtube_player_flutter |

## 🗂️ Project Structure

```
lib/
├── core/      # Network, errors, service locator, base use case
└── movies/
    ├── data/          # Remote data source, models, repository
    ├── domain/        # Entities, repository contract, use cases
    └── presentation/  # BLoCs, screens, components
```

## 🚀 Getting Started

```bash
git clone https://github.com/Osama0habib/movies_app_with_infinite_scroll_pagination.git
cd movies_app_with_infinite_scroll_pagination
flutter pub get
flutter run
```

## 🔑 Configuration

Get a free API key from [TMDB](https://www.themoviedb.org/settings/api) and set it in `lib/core/network/api_constance.dart`.

## 👨‍💻 Author

**Osama Habib**, Flutter & mobile developer

[![GitHub](https://img.shields.io/badge/GitHub-Osama0habib-181717?style=flat&logo=github)](https://github.com/Osama0habib)
