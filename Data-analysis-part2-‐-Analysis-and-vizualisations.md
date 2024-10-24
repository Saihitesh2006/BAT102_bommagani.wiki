## Research Aims: 
Understand the evolution from 1995 to now of databases creations and discontinuations.

## Research questions: 

1. What is the evolution over time of the number of new databases published each year?

What did you calculate? How did you calculate it?

What are your main results?

What are your conclusions/final observations?

2. What is the evolution over time of the number of databases discontinued each year?

What did you calculate? How did you calculate it?

What are your main results?

What are your conclusions/final observations?

3. NAR requires published databases to be maintained for at least 5 years after publication. For databases that are currently discontinued, how long did these databases were available?

What did you calculate? How did you calculate it?

What are your main results?

What are your conclusions/final observations?


## Dataset description:

2091 entries (1 entry per database). Excluded the Databases never online and the Databases never archived in Wayback Machine.

## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- currently_available: TRUE if the database is available online in 2024, FALSE if not
- last_accessible_year : If the database is not accessible in 2024, date of the last accessible year archived in the wayback machine
- lifespan: Difference between creation date and last accessible date
