# Tic Tac Toe — Flutter

A small local two-player board game made in Flutter to practice stateful widgets and game-state logic. Players alternate placing X and O on the 3×3 grid.

## Implementation

- `lib/main.dart`: app setup, `GameScreen`, board state, turn handling and win/tie checks.
- `assets/`: included image assets.
- `pubspec.yaml`: Flutter dependency and asset declarations.
- `test/`: starter test scaffold.

The game checks all rows, columns and both diagonals after a move. A filled board without a winner yields a tie. The outcome dialog offers a reset, returning the board to the starting state.

## Run locally

Install Flutter and a Dart SDK compatible with the manifest (Dart >=3.3.4 <4.0.0):

```bash
flutter pub get
flutter run
```

For local validation use `flutter analyze` and `flutter test`, and manually check wins, ties, occupied cells and reset behavior. There is no online multiplayer or AI opponent in this codebase. Runtime builds and tests were not performed in this documentation update.

See [LICENSE](LICENSE) for the existing license.
