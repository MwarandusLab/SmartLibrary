# Smart Library — Web Dashboard

The **web front end for the Smart Library** system: a PHP/HTML/CSS site where students log in and view per-subject book availability (Physics, Engineering, Mathematics) backed by the data the Arduino/ESP8266 side reports.

---

## What it does

Serves a login page and per-user dashboards that display book/shelf status by subject, reading from the backend database that the hardware updates.

## Tech stack

| | |
|---|---|
| Frontend | HTML + CSS |
| Backend | PHP |
| Data | Server-side database (updated by the hardware side) |

## Project structure

```
index.html / Login.css / login.php   Login entry point
Derrick/ · Kheri/ · Linah/           Per-area dashboards (subject views + images)
Images/                              Shared assets
```

## Related repos

- `smart_library` — Arduino RFID book-tracking firmware
- `smart_library_connection` — ESP8266 Wi-Fi bridge to the server

## Getting started

1. Serve the folder with PHP (e.g. XAMPP / a LAMP stack).
2. Point the PHP scripts at your database and open `index.html` / `login.php`.

---

© MwarandusLab. All rights reserved.
