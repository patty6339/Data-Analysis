# Project 1 – Sales Data Cleaning and Preparation

**Client:** Soko Fresh Mini-Marts (fictional) **Programme:** HerTech Pathway Programme – Learnly Africa, Excel for Data Analytics **Analyst:** \[Your full name] · \[LinkedIn / portfolio link] **Date completed:** \[DD Month YYYY] **Tools:** Microsoft Excel (Power Query, PivotTables, text and date functions)

\---

## 1\. Business problem

Soko Fresh runs six mini-marts in Western Kenya: Kisumu, Yala, Siaya, Bondo, Busia and Kakamega. The owner exported a full year of sales (2025) from the point-of-sale (POS) system and wants to know whether the numbers can be trusted before anyone analyses them.

The export is known to contain duplicates, typing errors, inconsistent names, text that should be numbers and missing values. My job was to turn it into a clean, analysis-ready dataset and document every change.

**Question to answer:** *Can the owner trust this data, and what did it take to make it reliable?*

## 2\. Dataset

|Item|Detail|
|-|-|
|File|`P1\\\_SokoFresh\\\_Raw\\\_POS\\\_Export\\\_2025.xlsx` (sheet `Raw\\\_Export`)|
|Period|1 January – 31 December 2025|
|Size|6,354 rows × 10 columns (raw)|
|Grain|One row = one product line on a receipt. One order can have several lines.|

 

|Column|Description|
|-|-|
|OrderID|Receipt number|
|Date|Date of sale|
|Branch|Mini-mart branch|
|Salesperson|Cashier who served the customer|
|Product|Product sold|
|Category|Product category|
|Quantity|Units sold on this line|
|UnitPrice|Selling price per unit (KES)|
|LineTotal|Quantity × UnitPrice (KES)|
|PaymentMethod|M-Pesa, Cash or Card|

 

All businesses and people in the data are fictional.

## 3\. What the project requires

1. Keep the original `Raw\\\_Export` sheet untouched; work on a copy.
2. Profile every column for blanks, spelling variants, text stored as numbers or dates, and unusual values.
3. Remove exact duplicates and test/void transactions.
4. Standardise branch, category and product names.
5. Convert every date to a real Excel date (Kenyan format: dd/mm/yyyy).
6. Fix prices stored as text, prices typed incorrectly and missing quantities.
7. Recalculate LineTotal = Quantity × UnitPrice and note where the old value was wrong.
8. Handle missing values with a clear rule (fill from the same OrderID where possible; otherwise `Unknown`, never a guess).
9. Log every issue and fix in an `Issues\\\_Log` sheet.

## 4\. Files in this project

|File / sheet|Contents|
|-|-|
|`P1\\\_\\\[YourName]\\\_Cleaning.xlsx` → `Raw\\\_Export`|Original data, unchanged|
|→ `Clean\\\_Data`|Final analysis-ready table|
|→ `Issues\\\_Log`|Issue · Column · How found · Rows affected · Fix|
|→ `Summary`|Row counts and revenue before vs after|
|`P1\\\_\\\[YourName]\\\_DataQuality\\\_Summary.pdf`|One-page summary for the shop owner|
|`screenshots/`|Issues log, before/after PivotTable of branch names|

 

## 5\. My method

*\[Describe in bullets how you profiled and cleaned the data. Name the Excel features you used, e.g. "Used a PivotTable on Branch to reveal 11 spellings for 6 branches", "Used Power Query 'Using Locale' to convert text dates".]*

* Converted dates into correct dates using locale for Kenyan time
*  For branches, I trimmed, cleaned and capitalized each word to correct spacing and capitalization errors. Then I replaced the branches I had flagged in the screenshots. Branches before cleaning 8, after 6
*  For categories, i corrected capitalization errors which in effect ensured only correct categories remained
* The products column was the messiest so I applied tools like trim, clean, capitalization and replace values to ensure we only had valid products from 54 to  46. Got rid of VOID and TEST entries in products by unchecking them in Power Query. 
* Blanks in salesperson and Payment Method replaced with Unknown
*  Null and blanks in numerical columns replaced with 0
*  Some figures in the Unit Price column have KES, I removed this by first converting the column to text, then hit replace values and I replaced KES with nothing. This sorted the issue, then I reconverted the values on this column to currency. LineTotal before cleaning 2,833,375; after cleaning 2,735,395
*  Finally, i recalculated the Line Total by use of a helper column (Quantity \* Unit Price) and then converted the results to data type currency and deleted the initial Line Total. I then closed and loaded the cleaned file back to Excel and it is presented as Clean Data File

## 6\. Results

|Check|Before cleaning|After cleaning|
|-|-|-|
|Rows|6,354|6,201|
|Distinct branches|8|6|
|Distinct products|54|46|
|Total revenue (KES)|2,833,375|2,735,395|

 

**Issues found:** *See before and after screenshots attached*

## 7\. Key takeaways for the owner

*\[Three plain-language sentences. What would have gone wrong if the owner had used the raw file? What should change in how data is captured at the till?]*

1\. There was no uniform way in which date is captured in the POS, reconfigure to capture dates according to Kenyan time. This will ensure the daily sales totals tally. 

2\. Duplicate values persisted in the original data which inflated total sales and could easily mislead when calculating sales and profits for the business. 

3\. Standardize how branches, categories and products are captured in the POS to avoid duplication which can mislead in final calculations and eventual decision making. 

## 8\. Limitations and assumptions

*\[What could you not fix with certainty? Which rules did you choose, and why?]*

* In the numerical columns such as quantity, I replaced null values with 0 to make it possible for calculations
* For columns with text data such as Payment Methods, I replaced blanks and null with Unknown to standardize it. 

## 9\. Skills demonstrated

Data profiling · duplicate removal · text standardisation (TRIM, PROPER, Find \& Replace) · date and number conversion · Power Query transformations · data validation · documenting data quality for a non-technical audience

