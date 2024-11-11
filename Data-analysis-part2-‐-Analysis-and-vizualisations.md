## Research Aims: 
Understand the evolution from 1995 to now of databases creations and discontinuations.

## Research questions: 

1. What is the evolution over time of the number of new databases published each year?

The evolution of the number of new databases published each year has shown both growth and variability over time. Analyzing the dataset reveals a steady increase in database creation with occasional fluctuations. This trend reflects the expanding need for data storage and organization as scientific and technological advancements drive more research data production.The number of new databases published annually peaked in 2018, with 119 new databases, indicating a particularly active year for database creation. On average, around 65 new databases have been published per year over the last 32 years, suggesting a consistent level of effort within the research community to support data accessibility. This growth trend is likely influenced by factors such as advancements in data collection technologies, increased emphasis on data sharing, and evolving funding opportunities that support database infrastructure.


What did you calculate? How did you calculate it?

To analyze the evolution of new database publications over time, I calculated the total number of databases published each year with guidance from my professor, who helped me approach some of the calculations for both database creation and discontinuation trends. I extracted data from the "Nb databases created" column, aggregating counts by year to observe the publication trends over time. By plotting these values, I identified notable patterns, such as steady annual averages and specific years of heightened activity, including the peak in 2018. This combined effort provided a comprehensive view of the average publication rate of around 65 databases per year, helping to reveal broader trends in database development within the research community.


What are your main results?

**Total databases created**: 2,090 across 32 years

**Peak year of database creation**: 2018, with 119 new databases

What are your conclusions/final observations?

The number of new databases published each year shows a trend of growth with fluctuations, peaking in 2018. This likely reflects an increase in research data production and database creation efforts, influenced by technological advances and funding trends in specific years. The steady average suggests ongoing interest and commitment to database development in the research community. ​

2. What is the evolution over time of the number of databases discontinued each year?

Over time, I observed that the number of discontinued databases has generally trended upward, with some notable fluctuations across the years. In the early years, very few databases were discontinued, but starting from the early 2000s, the numbers began to rise. There’s a particularly sharp peak around 2022, indicating that a significant number of databases were discontinued in recent years.

I think this trend likely reflects the challenges involved in maintaining databases over the long term. As research priorities shift and funding is reallocated, some databases lose relevance or can no longer be supported. The increasing number of discontinuations also seems to parallel the growth in new databases, suggesting that while many new resources are created, not all can be sustained indefinitely. This highlights the ongoing difficulty in balancing the creation of new databases with the maintenance of existing ones.



What did you calculate? How did you calculate it?

To analyze the evolution of discontinued databases over time, I calculated the number of databases discontinued each year. I did this by summing up the values in the "Nb of databases discontinued" column for each year and then plotting these values to visualize any trends or patterns. This approach revealed periods with low discontinuation rates and highlighted specific years with spikes, such as 2022. By tracking these annual discontinuation counts, I was able to gain insights into the lifecycle of databases and the external factors that may affect their long-term sustainability.



What are your main results?

**Total Discontinuations:** A cumulative total of 862 databases have been discontinued, highlighting the substantial turnover within the research database landscape.
**Peak Discontinuation Year**: The year 2022 saw the highest number of discontinued databases, with 122, marking a significant peak compared to other years.
**Overall Trend**: There is a noticeable upward trend in the rate of database discontinuation, suggesting that database obsolescence has become more common over time.

What are your conclusions/final observations?

The rising trend in database discontinuation over the years suggests that sustaining databases presents significant challenges. While many new databases are created, factors like funding, relevance, and maintenance costs contribute to the gradual phasing out of older resources. The peak in 2022 may indicate recent shifts in research funding or priorities, possibly exacerbated by changing technological needs or budget constraints. This pattern underscores the importance of not only investing in the creation of new databases but also developing strategies for the long-term maintenance of valuable resources. The upward trend also raises questions about how research databases can be better managed to ensure sustainability and continuous accessibility for the scientific community.

3. NAR requires published databases to be maintained for at least 5 years after publication. For databases that are currently discontinued, how long did these databases were available?

For databases that are currently discontinued, their availability varied significantly. On average, these databases remained accessible for approximately 7.75 years, indicating that most met or exceeded the NAR’s 5-year maintenance requirement. However, there was considerable variation, with some databases lasting up to 29 years, while around 32% of them were discontinued before reaching the 5-year threshold. This variability suggests that, although many databases are maintained as required, a notable proportion faces challenges that prevent them from meeting the minimum duration set by NAR. This highlights the importance of addressing factors that impact database longevity, such as funding, relevance, and technological support, to ensure sustained accessibility.



What did you calculate? How did you calculate it?


To determine how long discontinued databases were available, I calculated the lifespan of each database by subtracting its "first_publication" year from its "last_accessible_year." This allowed me to assess whether these databases met the NAR’s 5-year maintenance requirement. I then calculated the average, minimum, and maximum lifespan of the discontinued databases, as well as the percentage that were discontinued before reaching 5 years. By aggregating these values, I was able to identify the typical duration these databases remained accessible and observe any trends in their availability. This approach provided insights into how well databases adhered to the 5-year guideline and highlighted the variability in their longevity.


What are your main results?

**Average Lifespan**: Discontinued databases were accessible for an average of 7.75 years, indicating that many exceeded the NAR’s 5-year maintenance requirement.
**Range of Lifespan**: The availability duration varied widely, with some databases lasting up to 29 years. However, there was also a minimum recorded lifespan of -5 years, likely due to data entry error.
**Proportion Below 5 Years**: Approximately 37% of discontinued databases were available for less than 5 years, meaning that nearly a third did not meet the NAR's minimum requirement.


What are your conclusions/final observations?

The analysis of discontinued databases reveals that, while most databases meet or exceed NAR’s 5-year maintenance requirement, a significant 37% are discontinued before reaching this threshold. This finding suggests that sustaining databases for the required duration remains a challenge for a portion of published resources. The broad range in lifespans, from less than 5 years to nearly 30 years, underscores the variability in long-term database maintenance, likely influenced by factors such as funding limitations, changing research priorities, and technological shifts. These results emphasize the need for stronger support systems and sustainable funding structures to help databases remain accessible beyond the initial years following publication. Ensuring long-term accessibility is crucial for maximizing the value of these research resources, highlighting the importance of dedicated efforts to address the factors that impact database longevity.


## Dataset description:

2091 entries (1 entry per database). Excluded the Databases never online and the Databases never archived in Wayback Machine.

## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- resource_name : Name of the database
- first_publication : Date of the first article publication of the database
- currently_available: TRUE if the database is available online in 2024, FALSE if not
- last_accessible_year : If the database is not accessible in 2024, date of the last accessible year archived in the wayback machine
- lifespan: Difference between creation date and last accessible date
