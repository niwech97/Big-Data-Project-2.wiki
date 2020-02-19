Welcome to the Big-Data-Project-2 wiki!

Big Data Challenge: Children Measles Vaccine rates and GDP
Nick Chang, Sam Morassutti & Anna Talman

Project Description
Available since the 1960’s the measles vaccine has proved to be an incredibly effective form of treatment against the measles (Markowitz et al, 1990). However, the vaccination rate of children under 1 year of age has been observed to vary between countries (Masia et al, 2018). 
There are many known factors that influence vaccine rates, however for the purpose of this study we will examine the relationship between vaccination rates and time between 44 countries from 1980-2018. Research Question: Do vaccination rates vary over time and between countries? 

R-Script Workflow
The workflow of this project is broken up into two attempts. The first attempt (Attempt 1) consisted of examining the relationship between GDP and vaccine rates, overtime by country. However, this analysis proved to be beyond the scope of this project. This unsuccessfulness led us to the second attempt of this project which investigated if the measles vaccination rate changes over time and between countries. 
To begin our workflow (again), we set up a working directory and uploaded it to GitHub. In the directory, each folder created had a specific practical purpose, that was reflected in the folder name.  The data was selected and downloaded from the Organization of Economic Co-operation and Development (OECD), and ranged from 1980-2018. The data reflects the percentage of children, approximately 1 year of age in 44 different countries that have received the measles vaccine. Children at this particular age are the most likely to be receiving this vaccine in part because contracting measles at this age is associated with many complications and also because at this age vaccines are more likely to be subsidized by governments or NGOs (Orenstein, 1986). The date range was chosen to encompass all the available data surrounding children vaccine rates. 
Next, this data set was imported into Github. Following this, our data was cleaned of any variables that were not of interest as well as any missing data points. Then the cleaned data set was visualized (Figure 1). Next, a for loop was created in order to separate each country and plot the rate of vaccination over time simultaneously. Lastly, we created a for loop that performed our linear regression on each country over time. The results were saved into a .csv file as well as an object that can be read within our script file.

Summary of Results
	The visualization of global child measles vaccination rate demonstrates a global increase in the rate of vaccinated children under 1 year old (Figure 1). However, further analysis of linear regression had varied results. The initial attempt was unsuccessful due to the number of variables. The second linear regression attempt was successful, and a data frame that consists of the countries and their respective coefficients is in the clean folder located in the repository. However, strong conclusions from these regressions cannot be made due to the small number of values per country (<40). 


Repository Link:
https://github.com/niwech97/Big-Data-Project-2

Work Cited 
Markowitz, L. E., & Orenstein, W. A. (1990). Measles vaccines. Pediatric Clinics of North America, 37(3), 603-625.
Masia, N. A., Smerling, J., Kapfidze, T., Manning, R., & Showalter, M. (2018). Vaccination and GDP Growth Rates: Exploring the Links in a Conditional Convergence Framework. World Development, 103, 88–99. https://doi.org/10.1016/j.worlddev.2017.10.013
Orenstein, W. A., Markowitz, L., & Preblud, S. R. (1986). Appropriate age for measles vaccination in theUnited States. Dev Biol Stand, 65, 13-21.


