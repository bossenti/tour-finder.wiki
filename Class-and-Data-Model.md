
This section covers all information about the backend's data class structure. Each class is explained in detail.
<br>
* [Entities](#entities)
  - [1) Entity](#entities)
  - [2) Activity](#2-activity)
  - [3) Activity-Type](#3-activity-type)
  - [4) Country](#4-country)
  - [5) Location](#5-location)
  - [6) Location-Activity](#6-location-activity)
  - [7) Region](#7-region)

<br>

## Entities
All entity files can be found under the directory `backend\src\entities`.
Each file contains the correspondingly named class, which represents also a table in the database, and a schema to parse a `JSON` accordingly in a class instance. Therefore, the variables are designed as well as database columns with the help of `sqlalchemy`. `Entity` serves as abstract mother class for all others and thus is not represented in the database. You can see the class hierarchy in the figure below:
![](https://user-images.githubusercontent.com/50115603/82247467-b57f4a00-9946-11ea-8efe-2dc2e602aba4.png)
<br>

### 1) Entity
Abstract class as basis for all other entities-classes, contains also the database credentials and connection.
<br>
Variables:
* `id` `[Integer]` `PRIMARY KEY`
* `createad_at` `[Datetime]` `NOT NULL`: Timestamp the instance was created
* `updated_at` `[Datetime]` `NOT NULL`: Timestamp the instance was lastly modified
* `last_updated_by` `[String]` `NOT NULL`: User name which conducted the last change

### 2) Activity
Represents a concrete outdoor activity and all corresponding information, e.g. `Elbsandsteingebirge`.
<br>
Variables:
* `name` `[String]` `NOT NULL`: Short name of the activity, usually the headline
* `description` `[Text]`: Description of the activity, optional
* `activity_type_id` `[Integer]` `FOREIGN KEY`, `NOT NULL`: Reference to activity type
* `source` `[String]` `NOT NULL`: Source of the article, gen. zine and number
* `save_path` `[String]` `NOT NULL`: Path to directory, under which the PDF file can be be fetched

### 3) Activity-Type
Denotes categories of activities, e.g. `Wandern`.
<br>
Variables:
* `name` `[String]` `NOT NULL`: Name of the activity type

### 4) Country
Contains different countries.
<br>
Variables:
* `name` `[String]` `NOT NULL`: Name of the country

### 5) Location
Models a concrete location, so where the activity is located. Can be a village, city, POI etc.
<br>
Variables:
* `lat` `[Decimal]` `NOT NULL`: latitude of location
* `long` `[Decimal]` `NOT NULL`: longitude of location
* `name` `[String]` `NOT NULL`: name of the location
* `region_id` `[Integer]` `FOREIGN KEY`, `NOT NULL`: relation to the corresponding region
* `country_id` `[Integer]` `FOREIGN KEY`, `NOT NULL`: relation to the country the location is

### 6) Location-Activity
As location and activity are connected by an `n:n`-relationship, this serves as mapping table between both.
<br>
Variables:
* `activity_id` `[Integer]` `FOREIGN KEY`, `NOT NULL`: relation to the activity table
* `location_id` `[Integer]` `FOREIGN KEY`, `NOT NULL`: relation to the location table

### 7) Region
Represents a region, e.g. `Schwarzwald`
<br>
Variables:
* `name` `[String]` `NOT NULL`: region's name
* `country_id` `[Integer]` `FOREIGN KEY`, `NOT NULL`: relation to the country table