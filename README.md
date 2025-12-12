**🦠 COVID-19 Data Exploration Using SQL**

A Complete End-to-End Exploratory Data Analysis Project

This project is my end-to-end SQL-based exploratory analysis on the global COVID-19 dataset from Our World in Data.
I used SQL to transform raw pandemic data into meaningful insights—covering infection trends, death rates, and vaccination progress across countries and continents.

The goal was to analyze how COVID-19 spread around the world, compare country-level impacts, and prepare datasets for future dashboard visualizations.

**📌 Project Overview**

In this project, I worked with real-world COVID-19 data and applied advanced SQL techniques to:

Analyze infection, mortality, and vaccination trends

Compare metrics across countries and continents

Build rolling vaccination metrics using window functions

Prepare visualization-ready tables and views for BI dashboards

This project highlights my ability to handle complex datasets, build optimized SQL queries, and derive insights used for decision-making or reporting.

**🎯 Key Objectives**

Analyze global cases, deaths, and vaccination progress

Compare infection & mortality rates at country and continent levels

Track vaccination rollouts and population coverage over time

Build SQL views for future visualizations

Demonstrate strong SQL query writing and data modeling skills

**🛠️ Skills & SQL Concepts Used**

Data Filtering & Sorting

Aggregations (SUM, MAX, GROUP BY)

Joins (Deaths + Vaccinations datasets)

CTEs (Common Table Expressions)

Window Functions (OVER / PARTITION BY)

Temporary Tables

Data Type Conversions (CAST, CONVERT)

Views creation for dashboards

Trend & ratio calculations

**📂 Dataset**

Dataset	Description
CovidDeaths	Daily COVID-19 cases, deaths, population, demographics
CovidVaccinations	Daily vaccination counts by country
Source	Our World in Data – COVID-19 Dataset
Format	CSVs imported into SQL Server
📊 Key SQL Queries & Insights

Below is a summary of all the SQL queries used in this analysis, along with what each accomplishes.

**1️⃣ Preview Raw Data**

Filter rows with continent information and review dataset structure.
```sql
SELECT *
FROM PortfolioProject..CovidDeaths
WHERE continent IS NOT NULL
ORDER BY 3, 4;
```
**2️⃣ Select Key Analytical Columns**
```sql
SELECT Location, date, total_cases, new_cases, total_deaths, population
FROM PortfolioProject..CovidDeaths
WHERE continent IS NOT NULL
ORDER BY 1, 2;
```
**3️⃣ Total Cases vs Total Deaths (Death Percentage)**
```sql
SELECT Location, date, total_cases, total_deaths, 
       (total_deaths/total_cases)*100 AS DeathPercentage
FROM PortfolioProject..CovidDeaths
WHERE location LIKE '%states%'
  AND continent IS NOT NULL
ORDER BY 1, 2;
```
**4️⃣ Infection Percentage Over Time**
```sql
SELECT Location, date, Population, total_cases,  
       (total_cases/population)*100 AS PercentPopulationInfected
FROM PortfolioProject..CovidDeaths
ORDER BY 1, 2;
```
**5️⃣ Countries with Highest Infection Rates**
```sql
SELECT Location, Population, 
       MAX(total_cases) AS HighestInfectionCount,  
       MAX((total_cases/population))*100 AS PercentPopulationInfected
FROM PortfolioProject..CovidDeaths
GROUP BY Location, Population
ORDER BY PercentPopulationInfected DESC;
```
**6️⃣ Countries with Highest Death Count**
```sql
SELECT Location, MAX(CAST(Total_deaths AS int)) AS TotalDeathCount
FROM PortfolioProject..CovidDeaths
WHERE continent IS NOT NULL
GROUP BY Location
ORDER BY TotalDeathCount DESC;
```
**7️⃣ Continent-Level Death Comparison**
```sql
SELECT continent, MAX(CAST(Total_deaths AS int)) AS TotalDeathCount
FROM PortfolioProject..CovidDeaths
WHERE continent IS NOT NULL
GROUP BY continent
ORDER BY TotalDeathCount DESC;
```
**8️⃣ Global Case & Death Totals**
```sql
SELECT SUM(new_cases) AS total_cases, 
       SUM(CAST(new_deaths AS int)) AS total_deaths, 
       SUM(CAST(new_deaths AS int))/SUM(new_cases)*100 AS DeathPercentage
FROM PortfolioProject..CovidDeaths
WHERE continent IS NOT NULL;
```
**9️⃣ Rolling Vaccination Counts (Using Window Function)**
```sql
SELECT dea.continent, dea.location, dea.date, dea.population, vac.new_vaccinations,
       SUM(CONVERT(int,vac.new_vaccinations)) 
       OVER (PARTITION BY dea.Location ORDER BY dea.location, dea.Date) AS RollingPeopleVaccinated
FROM PortfolioProject..CovidDeaths dea
JOIN PortfolioProject..CovidVaccinations vac
  ON dea.location = vac.location
 AND dea.date = vac.date
WHERE dea.continent IS NOT NULL
ORDER BY 2, 3;
```
**🔟 CTE for Vaccination Percentage**
```sql
WITH PopvsVac (Continent, Location, Date, Population, New_Vaccinations, RollingPeopleVaccinated) AS (
    SELECT dea.continent, dea.location, dea.date, dea.population, vac.new_vaccinations,
           SUM(CONVERT(int,vac.new_vaccinations)) 
           OVER (PARTITION BY dea.Location ORDER BY dea.location, dea.Date)
    FROM PortfolioProject..CovidDeaths dea
    JOIN PortfolioProject..CovidVaccinations vac
      ON dea.location = vac.location
     AND dea.date = vac.date
    WHERE dea.continent IS NOT NULL
)
SELECT *, (RollingPeopleVaccinated/Population)*100 AS VaccinatedPercentage
FROM PopvsVac;
```
**1️⃣1️⃣ Temporary Table for Vaccination Percentage**
```sql
DROP TABLE IF EXISTS #PercentPopulationVaccinated;

CREATE TABLE #PercentPopulationVaccinated (
    Continent NVARCHAR(255),
    Location NVARCHAR(255),
    Date DATETIME,
    Population NUMERIC,
    New_vaccinations NUMERIC,
    RollingPeopleVaccinated NUMERIC
);

INSERT INTO #PercentPopulationVaccinated
```sql
SELECT dea.continent, dea.location, dea.date, dea.population, vac.new_vaccinations,
       SUM(CONVERT(int,vac.new_vaccinations)) 
       OVER (PARTITION BY dea.Location ORDER BY dea.location, dea.Date)
FROM PortfolioProject..CovidDeaths dea
JOIN PortfolioProject..CovidVaccinations vac
  ON dea.location = vac.location
 AND dea.date = vac.date;

SELECT *, (RollingPeopleVaccinated/Population)*100 AS VaccinatedPercentage
FROM #PercentPopulationVaccinated;
```
**1️⃣2️⃣ View for BI Dashboard**
```sql
CREATE VIEW PercentPopulationVaccinated AS
SELECT dea.continent, dea.location, dea.date, dea.population, vac.new_vaccinations,
       SUM(CONVERT(int,vac.new_vaccinations)) 
       OVER (PARTITION BY dea.Location ORDER BY dea.location, dea.Date) AS RollingPeopleVaccinated
FROM PortfolioProject..CovidDeaths dea
JOIN PortfolioProject..CovidVaccinations vac
  ON dea.location = vac.location
 AND dea.date = vac.date
WHERE dea.continent IS NOT NULL;
```
**📁 Project Structure**

📦 Covid-SQL-Analysis

├── 📜 queries.sql

├── 📄 CovidDeaths.csv

├── 📄 CovidVaccinations.csv

├── 📘 README.md

└── 📂 assets/ (screenshots and visuals)

**📈 Key Outcomes**

Built a complete SQL-based exploratory analysis workflow

Derived insights on global infections, deaths, and vaccinations

Created reusable SQL views for dashboards

Demonstrated strong ability in joins, window functions, CTEs, and data modeling

Prepared ready-to-use datasets for Power BI / Tableau visualizations

**🤝 Contributions**

Feel free to fork, submit issues, or suggest improvements!

If you want, I can also create:
✨ A short project description for GitHub sidebar
✨ Badges (SQL, Data Analysis, EDA, COVID-19)
✨ A visual banner for the README
