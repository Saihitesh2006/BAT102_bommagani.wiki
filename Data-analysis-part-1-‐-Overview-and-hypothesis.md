#Project 0. Evolution of databases names and impact on database availability
## Research Aim:
Understand the evolution of database names and the impact of the database name on the database availability.
## Research questions:

1. What is the evolution over time of the number of databases with a pun as a name?

**Hypothesis** : Over time, puns have been used more in database names because of a growing trend in the tech and academic circles for names to be more casual or funny.

**Methods** : Number of Databases published every year with a pun name vs a normal name

**Potential visualizations**: barchat

2. How many databases with a very high number of citations (more than 100 citations), medium number of citations (100-25) or few citations (less than 25) have a pun as a name?

**Hypothesis**: Databases with pun names are cited less frequently on average, as they may be perceived as less formal or scholarly.

**Methods** : Compare the number of pun-named vs. non-pun-named databases in each citation category.

**Potential visualizations**: boxplot or historgram

3. What is the proportion of available/unavailable databases with pun as name?

**Hypothesis**: Databases with pun names are more likely to become unavailable over time, as they may not be viewed as seriously by maintainers or users.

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


