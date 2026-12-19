# Rivers of India on a Map

College database project. A web page shows rivers, dams, weather stations and clean-up projects on one map, with forms to edit the records.

![Map of India with grouped markers](docs/images/map.png)

## What it does

- Shows more than 100 markers on a Leaflet map, in six groups that can be switched on and off.
- Finds a place by name through OpenStreetMap.
- Adds, reads, changes and deletes records in seven MySQL tables.

## Run it

You need PHP 8 and MySQL, for example through XAMPP.

```bash
git clone https://github.com/rajmodi262/WATER-RESOURCE-MANAGEMENT.git
cd WATER-RESOURCE-MANAGEMENT
php -S localhost:8000
```

Set the database password in the environment variable `WATER_DB_PASSWORD` first.

## Limits

- **The database file is missing.** The map opens without it, but the edit forms do not work.
- The markers and budgets were typed in for the exercise. They are not official data.
- There is no sign-in. Do not put it on a public server.
