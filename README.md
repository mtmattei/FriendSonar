> **Moved to uno-lab.** This project now lives in the `FriendSonar/` folder of [noknowscode/uno-lab](https://github.com/noknowscode/uno-lab/tree/main/FriendSonar) (private). This repository is archived and kept for its history.

# FriendSonar

A "find my friends" app with a retro submarine sonar look: friends appear as contacts on an animated radar sweep, with a contact list, a friend detail panel and a CRT scan-line overlay.

## What's inside

- **Custom controls:** `CRTOverlay`, `ContactList`, `FriendDetailPanel`, `RadarDisplay`.

## Built with

- Uno Platform single project, `Uno.Sdk` 6.5.31 (pinned in `global.json`).
- Targets: Android, Desktop (net10.0).
- Material theme, Hosting and dependency injection, Uno Toolkit, MVVM (CommunityToolkit), Kiota HTTP client, localization, Skia renderer.

## Run it

You need the .NET 10 SDK. Run `uno-check` first on a fresh machine.

```bash
dotnet run --project FriendSonar/FriendSonar.csproj -f net10.0-desktop
```

## Design docs

- [`IMPLEMENTATION_BRIEF.md`](IMPLEMENTATION_BRIEF.md)
- [`sonar-radar-design-brief.md`](sonar-radar-design-brief.md)

## License

MIT. See [LICENSE](LICENSE).
