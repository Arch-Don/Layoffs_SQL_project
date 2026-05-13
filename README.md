# LAYOFF ANALYSIS
### Source data: [Layoff.csv](/layoffs.csv)
### Cleaned Data: [Cleaned_Layoff](/layoffs_data_cleaned.csv)
## DATA CLEANING PROCEDURES📑
- Created staging table to avoid tempering with original data
- copied source data into staging table
- Used Row_NUmber() to  identify unique rows
- FIltered Out duplicate data
- Standardized data in Columns such as  :
    - Industries(set all crypto related to crypto)
    - Country (set all U.S and United States to be United States)
    - NULLS
### sql code
```sql
--Created first stging table to avoid tempering with original data
CREATE TABLE layoffs_staging 
(LIKE layoffs INCLUDING ALL);

 -- copied source data to staging table 
INSERT INTO layoffs_staging 
SELECT *
FROM layoffs;

-- TO identify unique row_number
SELECT *, 
ROW_NUMBER() OVER(
PARTITION BY company,"location",industry,total_laid_off,percentage_laid_off,"date",stage,country,funds_raised_millions) AS row_num
FROM layoffs_staging;

-- TO Identify duplicate data
WITH filter_duplicate AS (
SELECT *,
ROW_NUMBER() OVER(
PARTITION BY company,"location",industry,total_laid_off,percentage_laid_off,"date",stage,country,funds_raised_millions) AS row_num
FROM layoffs_staging
)
SELECT *
FROM filter_duplicate
WHERE row_num > 1;

-- Second staging table
CREATE TABLE layoffs_staging2 (LIKE layoffs_staging INCLUDING ALL);
-- Added row_num Column
ALTER TABLE layoffs_staging2 ADD COLUMN row_num INT;

-- Inserting data into second staging table
INSERT INTO layoffs_staging2 
SELECT *,
ROW_NUMBER() OVER(
PARTITION BY company,"location",industry,total_laid_off,percentage_laid_off,"date",stage,country,funds_raised_millions) AS row_num
FROM layoffs_staging;

-- Delete duplicate column
DELETE 
FROM layoffs_staging2 
WHERE (row_num > 1);

-- Trim company name
UPDATE layoffs_staging2
SET company = TRIM(company);

-- standardize all crypto (industries)
UPDATE layoffs_staging2
SET industry = 'Crypto'
WHERE industry LIKE 'Crypto%';

-- standardize all country name(united states)
UPDATE layoffs_staging2
SET country = 'United States'
WHERE country LIKE 'United States%';

-- change date column from text to date
ALTER TABLE layoffs_staging2
ALTER COLUMN "date" TYPE DATE
USING (
CASE 
	WHEN "date" IS NULL OR "date" = 'NULL' THEN NULL
	ELSE TO_DATE("date",'MM/DD/YYYY')
END
);

-- standardizing null in industry column
UPDATE layoffs_staging2
SET industry = NULL
WHERE industry = '';

UPDATE layoffs_staging2 t1
SET industry = t2.industry
FROM layoffs_staging2 t2
WHERE (
	t1.company = t2.company
	AND t1.industry IS NULL 
	AND t2.industry IS NOT NULL);

DELETE
FROM layoffs_staging2
WHERE total_laid_off = 'NULL' 
AND percentage_laid_off = 'NULL';

ALTER TABLE layoffs_staging2
DROP COLUMN row_num;

```
## ANALYSIS PERFORMED📊

### 1. WHAT ARE THE TOP 10 COUNTRIES WITH MOST LAY_OFFS 💡?
![WHAT ARE THE TOP 10 COUNTRIES WITH MOST LAY_OFFS ? TABLE](/Images/top_10_country_conut1.png)

![WHAT ARE THE TOP 10 COUNTRIES WITH MOST LAY_OFFS ? GRAPH](/Images/Top_10_country_laid_off.png)

### 2. WHAT ARE THE TOP 10 INDUSTRIES WITH MOST LAY_OFFS AND HOW MUCH WAS RAISED(IN $MILLION) 💡?

![WHAT ARE THE TOP 10 INDUSTRIES WITH MOST LAY_OFFS AND HOW MUCH WAS RAISED ? TABLE](/Images/industries_layoffs_table.png)

![WHAT ARE THE TOP 10 INDUSTRIES WITH MOST LAY_OFFS AND HOW MUCH WAS RAISED ? CHART](/Images/industries_layoffs.png)

## 🛠TOOlS USED:
- SQL
- Dbeaver
- EXCEL PIVOT TABLE
- EXCEL CHART


#### Email: Ugwuokerichard40@gmail.com
#### Contact: +234705257511