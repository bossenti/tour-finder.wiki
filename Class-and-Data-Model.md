# Class and Data Model
This section covers all information about the backend's data class structure. Each class is explained in detail.
<br>
* [Entities](#entities)
  - [1) Entity](#1--entity)
  - [2) Activity](#2--activity)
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
Represents a concrete outdoor activity and all corresponding information, e.g. `Elbsandsteingebirge.
<br>
Variables:
* `name` `[String]` `NOT NULL`: Short name of the activity, usually the headline
* `description` `[Text]`: Description of the activity, optional
* `activity_type_id` `[Integer]` `FOREIGN KEY`, `NOT NULL`: Reference to activity type
* `source` `[String]` `NOT NULL`: Source of the article, gen. zine and number
* `save_path` `[String]` `NOT NULL`: Path to directory, under which the PDF file can be be fetched