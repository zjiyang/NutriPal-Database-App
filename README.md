# NutriPal Database Application

NutriPal is a full-stack database web application for managing recipes and analyzing nutrition data. It is built with Node.js, Express, vanilla JavaScript/HTML/CSS, and an Oracle database, and demonstrates a range of core SQL operations (insertion, update, deletion, selection, projection, aggregation, and division) through an interactive web interface.

This started as a three-person team project for CPSC 304 (UBC Introduction to Relational Databases), built with Dali and Esther. The version here is the project as submitted, with a light cleanup pass afterward (removed leftover debug markers and starter-template comments, tidied section headers, updated package metadata) for sharing as a personal portfolio piece — see [Origin & contributions](#origin--contributions) below.

## What it does

The app is organized into three feature areas, one per team member, all sharing the same Express backend and Oracle schema:

- **Recipe management** — insert, update, and search recipes with multi-condition filtering (AND/OR).
- **Ingredient & staff statistics** — dynamic column projection on ingredients, recipe deletion (with cascade), and dietitian-level aggregation.
- **Advanced nutrition analysis** — nutrient-based ingredient search, aggregation with `HAVING`, and a relational division query.

## Tech stack

| | |
|---|---|
| Frontend | HTML, CSS, vanilla JavaScript |
| Backend | Node.js, Express.js |
| Database | Oracle Database (via `oracledb` driver, connection pooling) |

## Project structure

```
server.js          entry point: loads .env, mounts middleware and routes, starts the server
appController.js   Express routes / API endpoints
appService.js      Oracle connection pool + all SQL queries
utils/envUtil.js   minimal .env file loader
public/
  index.html       page structure for all three feature sections
  scripts.js       frontend event listeners, fetch calls, and result rendering
  styles.css       styling
NutriPal.sql       schema definition (14 tables) and seed data
scripts/mac, scripts/win, remote-start.sh   helper scripts for connecting to UBC's Oracle/CS infrastructure
```

## Features

### 1. Recipe management (Jiyang)

- **Insert** — add a new recipe (ID, name, cook time, spice level, price, dietitian ID), with live field validation and a check that the referenced dietitian exists.
- **Update** — load all recipes, pick one, and update only the fields filled in; blank fields keep their current value.
- **Selection** — search recipes with multiple conditions on name, cook time, spice level, and price, combinable with AND/OR (consecutive ORs are grouped automatically).

### 2. Ingredient & staff statistics (Dali)

- **Projection** — dynamically choose which Ingredient columns to display (name, calories, origin region, allergen flag), with click-order tracking.
- **Delete** — remove a recipe by ID (cascades to its ingredient and beverage rows); the current max recipe ID is shown as a UI helper.
- **Aggregation** — count recipes per dietitian (`GROUP BY`), and find the dietitian with the lowest average cook time (nested aggregation with `HAVING ... <= ALL`).

### 3. Advanced nutrition analysis (Esther)

- **Nutrient search** — find all ingredients that contain a given nutrient.
- **Aggregation with HAVING** — find ingredients whose total amount of a given nutrient exceeds a threshold.
- **Division** — find ingredients that appear in every beverage recipe (nested `NOT EXISTS`).

## Main API endpoints

| Method & path | Description |
|---|---|
| `GET /check-db-connection` | Checks Oracle connectivity (debugging helper) |
| `POST /insert-recipe` | Inserts a new recipe |
| `GET /recipes` | Fetches all recipes |
| `POST /update-recipe` | Updates an existing recipe |
| `POST /search-recipes` | Multi-condition recipe search |
| `GET /api/dali/projection?cols=...` | Dynamic ingredient column projection |
| `GET /api/dali/recipe/max-id` | Current max recipe ID |
| `DELETE /api/dali/recipe/:id` | Deletes a recipe by ID |
| `GET /api/dali/dietitian-recipe-count` | Recipe count per dietitian |
| `GET /api/dali/dietitian/fastest` | Dietitian with lowest average cook time |
| `POST /search-ingredient-by-nutrient` | Ingredients containing a given nutrient |
| `POST /aggregation-nutrient` | Ingredients exceeding a nutrient threshold |
| `GET /division-common-beverages` | Ingredients common to all beverages |

## Database schema

`NutriPal.sql` defines 14 tables covering recipes, ingredients, nutrients, dietitians, members, and meal planning (`Recipe`, `Ingredient`, `Nutrient`, `Dietitian`, `Member`, `Beverage` as a `Recipe` subtype, `MealSet`, `MealType` with `ChildrenMeal`/`VeganMeal` subtypes, plus junction tables for many-to-many relationships), with seed data and foreign-key/cascade rules documented inline.

## Setup

This project was built against UBC CS's Oracle Database instance and is meant to run on the department's servers (or through its SSH tunnel scripts in `scripts/mac` / `scripts/win`) — it isn't set up to run against a generic local or cloud Oracle instance.

1. Copy `.env` and fill in your Oracle credentials (see comments in the file).
2. Install dependencies: `npm install`
3. Run: `./remote-start.sh` (assigns a port and starts the server), or `node server.js` directly if your `.env` is already fully configured.
4. Load `NutriPal.sql` into your Oracle schema to create the tables and seed data.

## Origin & contributions

This was a team project for CPSC 304, split into three independently developed sections sharing one schema and backend: Jiyang (recipe management & filtering), Dali (ingredient statistics & recipe deletion), and Esther (advanced nutrition analysis). The version in this repo is the project as submitted on the course's GitHub Enterprise instance, with a light cleanup pass done afterward for portfolio purposes — removing leftover debug comments and starter-template instructions, normalizing section headers, and updating package metadata. The application logic and SQL queries are unchanged from the submitted version.
