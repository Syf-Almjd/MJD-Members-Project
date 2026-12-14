# MJD Members Project

A small Java console exercise that models members of a team using objects and a menu loop.

[![Java](https://img.shields.io/badge/Java-14-ED8B00?logo=openjdk&logoColor=white)](.classpath)
[![Last commit](https://img.shields.io/github/last-commit/Syf-Almjd/MJD-Members-Project)](https://github.com/Syf-Almjd/MJD-Members-Project/commits)

> **Academic / learning project.** An early Java practice exercise (2022), kept for history. It is intentionally small and unfinished.

## What it does

Running `Main` starts a text menu (`members`) that lets you pick one of a few hard-coded team members and prints that member's details (name, age, join date, experience, role, manager flag). `CreatingMember` contains a prompt sequence for entering a new member's data but is not wired into the menu.

## Architecture

```mermaid
flowchart LR
    M["Main.main()"] --> MB["members<br/>menu loop"]
    MB -->|"choose 1-3"| C["new Main(...)<br/>member details printed"]
    MB -->|"choose 4"| E["Exit"]
    CM["CreatingMember<br/>input prompts (not wired in)"] -.-> C
```

## Project structure

```
src/
├── Main.java            # Member data holder + program entry point
├── members.java         # Menu loop over hard-coded members
└── CreatingMember.java  # Scanner prompts for a new member (not connected)
bin/                     # Compiled classes (committed)
```

## Getting started

**Prerequisites:** a JDK (project is configured for Java SE 14 in Eclipse).

```bash
git clone https://github.com/Syf-Almjd/MJD-Members-Project.git
cd MJD-Members-Project
javac -d out src/*.java
java -cp out Main
```

These commands were not run during documentation (no JDK was available), but follow directly from the sources, which use only `java.util` and Swing's `JOptionPane` import.

## Status

Archived practice project: members are hard-coded, nothing is persisted, and compiled `.class` files are committed under `bin/`.

## Author

**Saif Almajd** - [github.com/Syf-Almjd](https://github.com/Syf-Almjd)
