# MULTI-TOURNAMENT-MANAGER
 Matchday — Tournament Manager

A mobile-friendly multi-sport tournament manager for football, cricket, baseball, rugby, and badminton. The app includes a browser-based frontend, a Python HTTP backend, and a MySQL database (with SQLite available as a local fallback).

## Start the app

1. Make sure the **MySQL80** Windows service is running.
2. Double-click `run.bat`.
3. Enter your MySQL password in the terminal. The password is not displayed as you type. If your MySQL password is blank, press Enter.
4. The app opens at [http://localhost:8000](http://localhost:8000).

The app creates a MySQL schema named `matchday_tournament_manager` and its tables automatically. Existing records in `tournament_manager.db` are copied to MySQL on the first MySQL startup if the MySQL schema is empty. Open MySQL Workbench, connect to your local MySQL server, then refresh the Schemas list to see `matchday_tournament_manager` and its tables.

## Included

- Separate tournaments for five sports
- Teams, player squads, club details, and match history
- Fixture scheduling and result entry
- Automatic standings: cricket uses wins, ties, points, and NRR when overs are entered; other sports use wins, draws, losses, and league points
- Match score summaries and optional custom stats
- Responsive dark navy and black interface

MySQL connection defaults are `127.0.0.1:3306`, user `root`, schema `matchday_tournament_manager`. Set `TOURNAMENT_DB_HOST`, `TOURNAMENT_DB_PORT`, `TOURNAMENT_DB_USER`, or `TOURNAMENT_DB_NAME` in the environment if your local MySQL setup uses different values. Set `TOURNAMENT_DB_DRIVER=sqlite` to use the local SQLite fallback. To open the app on a phone on the same Wi-Fi, visit `http://<computer-local-IP>:8000` from the phone while the server is running.
