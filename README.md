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

## Data model

Rebuilt from the queries in the code, because the original database file is missing. The main tables:

```mermaid
erDiagram
  river ||--o{ dam : has
  river ||--o{ tributary : has
  river ||--o{ cleaning_project : needs
  river ||--o{ disaster : floods
  city ||--o{ dam : near
  city ||--o{ weather_station : hosts
  state ||--o{ city : contains
  disaster ||--o{ disaster_history : records
  river {
    text River_Name
    text Length
    text Source_Location
    text End_Location
  }
  dam {
    text Dam_Name
    text Capacity
    text Year_Built
    text River_ID
    text City_ID
  }
  tributary {
    text Tributary_Name
    text River_ID
    text Length
  }
  cleaning_project {
    text Cleaning_Type
    text River_ID
    text Budget_Value
  }
  disaster {
    text Disaster_Type
    text Year
    text Severity
    text River_ID
  }
  disaster_history {
    text Date
    text Damage_Estimate
    text Disaster_ID
  }
  city {
    text City_Name
    text Population
    text State_ID
  }
  state {
    text State_Name
  }
  weather_station {
    text Station_Name
    text Coordinates
    text City_ID
  }
```

## Limits

- **The database file is missing.** The map opens without it, but the edit forms do not work.
- The markers and budgets were typed in for the exercise. They are not official data.
- There is no sign-in. Do not put it on a public server.
