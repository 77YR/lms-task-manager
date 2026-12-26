# LMS Task Manager

An Android app (Kotlin, Jetpack Compose) for tracking coursework, assignments, and schedule in one place, started during UTD's transition from Blackboard to Canvas.

## The predecessor to NothingDue

This was my first attempt at putting coursework in one place. Its successor is **[NothingDue](https://github.com/77YR/NothingDue)**, a browser extension that reads courses, due dates and grades from Canvas.

The goal here was to pull real assignments through the Canvas API, but I could not get API access from UTD. NothingDue gets around that: it reads the Canvas pages you are already signed in to, so no API key is needed.

This app is no longer in development. It runs on seeded sample data.

## What's Built

- **Task board** with drag-and-reorder Kanban-style UI (Compose), backed by Room for local persistence
- **Course and schedule tracking**, with per-course color coding and a weekly schedule view
- **Encrypted credential storage** (`TokenManager`) using AndroidX Security Crypto (AES256-GCM/SIV), built for an OAuth integration that was never connected
- **Layered architecture**: clean separation across `model`, `repository`, `database` (Room entities/DAOs), `settings`, `navigation`, and `ui`, with the data source behind a `DataSource` abstraction

## Stack

Kotlin, Jetpack Compose, Room, AndroidX Security Crypto, Navigation Compose.
