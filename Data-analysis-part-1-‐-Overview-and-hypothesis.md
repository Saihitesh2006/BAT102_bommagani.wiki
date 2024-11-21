#Project 1. Evolution of databases creations and discontinuations
## Research Aim:
Understand the evolution from 1995 to now of databases creations and discontinuations.
## Research questions:

1.  What is the evolution over time of the number of new databases published each year?

**Hypothesis** :  The number of new databases published each year will show an increasing trend over time, reflecting the growing reliance on data sharing and open-access resources in biological sciences.

**Methods** : Number of Databases published every year with a pun name vs a normal name

**Potential visualizations**: barchat

2. What is the evolution over time of the number of databases discontinued each year?

**Hypothesis**: The number of databases discontinued each year will also increase over time, driven by challenges in maintaining older databases and shifts in research priorities.

**Methods** : Compare the number of pun-named vs. non-pun-named databases in each citation category.

**Potential visualizations**: boxplot or historgram

3.NAR requires published databases to be maintained for at least 5 years after publication. For databases that are currently discontinued, how long did these databases were available?

**Hypothesis**:Most discontinued databases will meet or exceed the NAR’s 5-year maintenance requirement, but a notable proportion will fall short due to funding limitations, technological obsolescence, or changes in research needs.

**Methods**: Calculate the proportion of available and unavailable databases for both pun-named and non-pun-named databases.

**Potential visualizations**: piechart or barchart

## Dataset description:

2343 entries (1 entry per databases in DB_JL dataset).
Databases never available online were excluded from the dataset.
## Variables included:

- db id: Unique identifier for the database in JL_DB dataset
resource_name: Name of the database
- is a pun: TRUE if the database name is a pun, FALSE if not
- available_2022 : TRUE if the database is available online in 2022, FALSE if not
- first_publication: Date of the first article publication of the database 
- total citations: Total number of citations of the article(s) describing the database


