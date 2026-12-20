# No Limit

A desktop study tracker written in Java Swing with a MySQL database. Start a stopwatch when you
sit down to work, and No Limit records each study block, adds it up per day and shows how close
you are to your daily goal.

Built with [Hidayet Başer](https://github.com/hidayetbaser).

## Features

- **Stopwatch** for study sessions; every session is saved as a study block with its start and
  finish time
- **Today** view with the day's total and a progress bar towards your daily goal
- **Calendar / track** view: pick any day for a detailed look at its study blocks and total time
- **Settings** panel for the daily goal
- Custom Swing components: rounded progress bars, animated buttons

## Tech

- Java 17+, Swing
- MySQL through JDBC (`mysql-connector-j`, included in `lib/`)
- Tables: `Days`, `StudyBlocks`

## Running

1. Create a MySQL database named `myDB` and set your user and password in `MyJDBC.java`.
2. Add `lib/mysql-connector-j-9.4.0.jar` to the classpath.
3. Run `Main`.
