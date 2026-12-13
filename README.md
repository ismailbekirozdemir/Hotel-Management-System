# Otel Otomasyon — Desktop Hotel Management System (JavaFX)

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![JavaFX](https://img.shields.io/badge/JavaFX-21-007396?style=for-the-badge)
![SQLite](https://img.shields.io/badge/Database-SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Wrapper-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

> **Cross-platform desktop Hotel Management & Reservation System** built with **Java 17**, **JavaFX 21**, and **SQLite** — featuring custom FXML layouts, CSS theming, shaded JAR packaging, and a standalone Windows `jpackage` build script that bundles an embedded runtime (no JRE installation required for end users).

---

## Project Evolution

This repository is the second generation of my Hotel Automation system, migrating the original Python/PyQt6 prototype to a statically typed JVM desktop application:

- **v1 (Python / PyQt6 / SQLite):** [Otel-projesi](https://github.com/ismailbekirozdemir/Otel-projesi)
- **v2 (Java 17 / JavaFX 21 / SQLite):** **Otej-java** *(this repository)*
- **v3 (Rust / Axum / SQLx / MySQL):** [Yazilim-insasi](https://github.com/ismailbekirozdemir/Yazilim-insasi)

---

## Key Features

- **Room Management (`Odalar`):** Create, track, and update room inventory, capacities, and availability states.
- **Guest Registry (`Musteri`):** Manage guest records and contact details.
- **Reservation Lifecycle (`Rezervasyon`):** Book rooms, calculate stay durations (`ChronoUnit`), and track check-in/check-out records.
- **Billing & Invoices (`Fatura`):** Generate and store reservation invoices directly in SQLite.
- **Per-User Automatic SQLite Persistence (`Sql.java`):** Automatically initializes and stores the database at `%USERPROFILE%\OtelOtomasyon\Otel.db` (configurable via the `OTEL_DB_PATH` environment variable).
- **Standalone Windows Packaging (`paketle.ps1`):** Builds a shaded executable JAR (`maven-shade-plugin`) and wraps it via `jpackage` into a self-contained Windows app image (`OtelOtomasyon.exe`) with a custom `.ico` icon.

---

## Project Structure

```text
├── src/main/
│   ├── java/com/example/otelotomasyon/
│   │   ├── Launcher.java          # Shaded-JAR safe entry point
│   │   ├── HelloApplication.java  # JavaFX Application bootstrapper
│   │   ├── MainController.java    # FXML UI controller & event handling
│   │   ├── Sql.java               # SQLite connection, schema init & data queries
│   │   ├── Odalar.java            # Room domain model
│   │   ├── Musteri.java           # Guest domain model
│   │   ├── Rezervasyon.java       # Reservation domain model
│   │   └── Fatura.java            # Invoice domain model
│   └── resources/
│       ├── com/example/otelotomasyon/
│       │   ├── main-view.fxml     # JavaFX UI layout
│       │   └── app-theme.css      # Custom desktop theme stylesheet
│       └── hotel-icon.ico / .png  # Application icons
├── pom.xml                        # Maven configuration (JavaFX 21, sqlite-jdbc, shade)
└── paketle.ps1                    # PowerShell script to build standalone Windows app image
```

---

## Getting Started

### Prerequisites
- **JDK 17+** (required for `jpackage` if building the standalone Windows distribution)

### Run from Source (Maven Wrapper)

```powershell
# Run JavaFX application
.\mvnw.cmd clean javafx:run

# Build shaded JAR (target/Otel-Otomasyon-1.0-SNAPSHOT-app.jar)
.\mvnw.cmd clean package
```

### Build Standalone Windows Package (`jpackage`)

```powershell
.\paketle.ps1
```

This produces `dist\OtelOtomasyon\OtelOtomasyon.exe` with an embedded Java runtime.

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
