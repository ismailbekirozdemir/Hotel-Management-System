# Hotel Management System

Desktop hotel management and reservation system across two versions:

- `main` (this branch): v2 desktop app built with Java 17, JavaFX 21, and SQLite
- [`v1-python`](https://github.com/ismailbekirozdemir/Hotel-Management-System/tree/v1-python): v1 desktop prototype built with Python, PyQt6, and SQLite

A v3 web version (Rust/Axum backend + HTML/CSS/JS frontend) lives in [Yazilim-insasi](https://github.com/ismailbekirozdemir/Yazilim-insasi).

## Features

- Room inventory and availability tracking (`Odalar`)
- Guest records (`Musteri`)
- Reservations and stay duration calculation (`Rezervasyon`)
- Invoice creation stored in SQLite (`Fatura`)
- Automatic per-user SQLite file at `%USERPROFILE%\OtelOtomasyon\Otel.db` (override with `OTEL_DB_PATH`)

## Download (Windows Portable)

Pre-built standalone Windows archive with an embedded runtime (no separate JRE needed) is available on the [v1.0.0 release page](https://github.com/ismailbekirozdemir/Hotel-Management-System/releases/tag/v1.0.0).

## Layout

```text
src/main/
  java/com/example/otelotomasyon/
    Launcher.java          # Shaded-JAR entry point
    HelloApplication.java  # JavaFX bootstrapper
    MainController.java    # UI controller
    Sql.java               # SQLite setup and queries
    Odalar.java, Musteri.java, Rezervasyon.java, Fatura.java
  resources/
    com/example/otelotomasyon/main-view.fxml, app-theme.css
    hotel-icon.ico, hotel-icon.png
pom.xml
paketle.ps1                # Builds shaded JAR and jpackage app image
```

## Build & Run

Requires JDK 17+.

```powershell
# Run from source
.\mvnw.cmd clean javafx:run

# Build shaded JAR
.\mvnw.cmd clean package

# Build standalone Windows app image via jpackage
.\paketle.ps1
```

## License

MIT. See [LICENSE](LICENSE).
