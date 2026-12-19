# Working on anki-dotnet

Keep deck processing in `AnkiStatic.Lib` and CLI behaviour in `AnkiStatic`. The flake verifies the sample deck at `AnkiStatic.Test/CapitalsOfTheWorld.json`.

Run these checks from the repository root.

```sh
nix build --print-build-logs
nix flake check --print-build-logs
```
