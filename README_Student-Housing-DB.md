# Student Housing Database

A relational database design for tracking student housing options, built as a database course project. Students can compare on-campus and off-campus housing by cost, size, building type and reviews from other students.

## Entities

| Entity | Description |
|---|---|
| Student | Name, student ID, credits and one or more email addresses. Freshmen must live on campus. |
| Housing options | A student's choice between on-campus and off-campus housing, with the year. |
| On-campus room | Room number, cost, and number of bedrooms and bathrooms. Belongs to a building. |
| Off-campus room | Room number (unique), address (composite), rent, and number of bedrooms and bathrooms. |
| Building | On-campus building identified by name, either a dorm or an apartment. |
| Review | A student's rating and comments. A weak entity that depends on the student. |

Key rules: one student can write many reviews, and each review has exactly one author. A student can have several emails. Many students can view many housing options. A building is on one campus, and each on-campus room belongs to a building.

## Schema

The schema was normalized to Boyce-Codd normal form (BCNF). The final relations are:

```
Student(Stuid, name, Credits)
Email(Stuid, email)
Housing options(On campus/yes, year, Room_Num, Buildname, on-campus RoomNum)
On campus rooms(Buildname, on-campus Room_Num, # of Rooms, # of Bathrooms, Cost)
Off Campus rooms(off-campus Room_num, # of Rooms, # of Bathrooms, Rent, Address)
Building(BuildName, Apartment, Dorm, On campus/yes)
Review(Stuid, Rating, Comments)
Views(Stuid, On campus/yes)
```

The project document also contains the ER diagram, the integrity constraints table and the basic (pre-BCNF) schema.

## Setup

The DDL script uses Oracle syntax (`varchar2`, `number`), so run it in Oracle SQL*Plus, SQL Developer or Oracle Live SQL.

1. Run the `CREATE TABLE` statements in order: `student`, `off_campus_room`, `review`, `building`, `housing_options`, `on_campus_rooms`.
2. Run the `ALTER TABLE` statements. They add the circular foreign keys between `building`, `housing_options` and `on_campus_rooms`, so they must come after all of those tables exist.
3. Create the remaining tables (`veiw`, `email`).
4. Load the sample data: ten students (`s1001` to `s1010`) and their email addresses.

## Known issues to fix

- The `review` table uses `stuid` alone as its primary key, so each student can write only one review. That conflicts with the requirement that a student can write many. Use a composite key such as `(stuid, housing key)` or add a review ID.
- The table is named `veiw`, which is a typo for `view`. Because VIEW is a reserved word, you could also pick a different name such as `student_views`.
- One sample email, `kitb@15@gmail.com`, is not a valid address.
- The script has not been run end to end in this repository. Test it in Oracle before submitting.

## What's in this repository

- `DB_Project.docx`: requirements, ER diagram, basic and BCNF schemas, integrity constraints and the DDL script with sample data.

Splitting the DDL and sample data into `schema.sql` and `data.sql` would make the project easier to run.
