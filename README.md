# Hotel Management System — v1 (Python / PyQt6)

This branch (`v1-python`) holds the original v1 desktop hotel management prototype built with Python, PyQt6, and SQLite.

Later versions moved to Java/JavaFX ([main branch](https://github.com/ismailbekirozdemir/Hotel-Management-System/tree/main)) and Rust/Axum ([Yazilim-insasi](https://github.com/ismailbekirozdemir/Yazilim-insasi)).

## What It Does

- Room overview dashboard (`UI/arayuz.ui`)
- Reservation dialog storing guest details and dates (`UI/rezervasyon.ui`)
- SQLite schema with foreign keys enabled (`odalar`, `musteri`, `rezervasyon`)
- Path resolution that supports both running from source and PyInstaller bundles (`sys._MEIPASS`)

## Layout

- `UI/`: Qt Designer `.ui` files and compiled Python modules
- `database/database.py`: SQLite schema setup and CRUD helpers (`Otel.db`)
- `main/main.py`: PyQt6 entry point and event handlers
- `main/oda_ekleme.py`: room seeding helper
- `main/test_database.py`: quick database check script

## Run

```bash
pip install PyQt6
python main/main.py
```

Database check:

```bash
python main/test_database.py
```

## License

MIT. See [LICENSE](LICENSE).
