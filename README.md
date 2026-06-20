##Mini Project: Weather Data Logger System
Objective
Build a Python application that retrieves weather information from a Weather API and stores the weather details in a MySQL database using PDBC.
This project combines:
Requests Module
JSON Handling
PDBC
MySQL
Exception Handling
Functions
Loops

Prerequisites
Before starting this project, complete the following setup.

Step 1: Create a WeatherAPI Account
Visit:
https://www.weatherapi.com/
Create a free account.

Step 2: Generate API Key
After creating an account:
Login to your WeatherAPI dashboard.
Navigate to your account section.
Locate your API Key.
Example:
abc123xyz456
Your actual API key will be different.

Step 3: Test Your API Key
Open your browser and replace:
YOUR_API_KEY
with your actual API key.
Example:
http://api.weatherapi.com/v1/current.json?key=YOUR_API_KEY&q=Bangalore
If your setup is correct, you should receive a JSON response containing weather information.

Step 4: Install Required Packages
Install Requests Module:
pip install requests
Install MySQL Connector:
pip install mysql-connector-python

Step 5: Create Database
Create a MySQL database named:
weather_db
Students are responsible for creating the required table as part of the assignment.

Step 6: Verify MySQL Connection
Before starting the project, ensure:
MySQL Server is running
Database connection is successful
PDBC can connect to MySQL
Test your database connection separately before beginning the project.

Knowledge Prerequisites
Students should already be comfortable with:
Python Fundamentals
Functions
Loops
Conditions
Lists
Dictionaries
Exception Handling
try
except
finally
PDBC
Connection
Cursor
INSERT
SELECT
DELETE
commit()
fetchall()
Requests Module
GET Requests
Response Object
JSON Responses
Query Parameters
Headers
Status Codes

Scenario
You are working for a weather monitoring company.
Users want to check weather information for different cities.
Every weather search should be stored in a database so that weather history can be tracked.
Your application should:
Ask the user for a city name.
Call the Weather API.
Display weather information.
Save the weather information in MySQL.
Allow multiple weather searches.

Step 1: Create Database
Create a database:
weather_db

Step 2: Create Table
Create a table named:
weather_reports
Design the table yourself.
Suggested columns:
id
city
country
temperature
humidity
wind_speed
condition
search_date
search_time
Students may add additional columns if desired.

Step 3: Get Weather Information
Take city input:
Enter City:
Call Weather API.
Retrieve:
City
Country
Temperature
Humidity
Wind Speed
Condition
Display the information on screen.

Example Output
--------------------------------
Weather Report
--------------------------------

City        : Bangalore
Country     : India
Temperature : 31°C
Humidity    : 65%
Wind Speed  : 12 km/h
Condition   : Sunny

Step 4: Save To MySQL
After displaying the weather report:
Store the weather information in the database.
Each weather search should become a new record.
Example:
ID | CITY      | TEMP
------------------------
1  | Bangalore | 31
2  | Chennai   | 34
3  | Mumbai    | 29

Step 5: Menu Driven Program
Create a menu:
1. Check Weather
2. View Weather History
3. Exit

Option 1: Check Weather
Requirements:
Ask for city
Call API
Display weather
Save weather to database

Option 2: View Weather History
Retrieve all records from MySQL.
Display:
ID
City
Temperature
Condition
Date
Time
This helps practice:
SELECT
fetchall()
Looping through records

Feature 1: Track Date and Time
Store:
Date
Time
for every weather search.
Hint:
Use datetime module.

Feature 2: Search Multiple Cities
Allow users to continue checking weather until they choose Exit.
Hint:
Use loops.

Feature 3: Display Last Weather Search
Create a menu option:
4. View Last Weather Search
Retrieve the most recently inserted record.
Hint:
Use ORDER BY and LIMIT.

Feature 4: Display Hottest City
Create menu option:
5. Hottest City Checked
Display the city with the highest recorded temperature.
Hint:
Use SQL sorting.

Feature 5: Display Coldest City
Create menu option:
6. Coldest City Checked
Hint:
Use SQL sorting.

Feature 6: Weather Search Counter
Display:
Total Weather Searches Stored
Hint:
Use COUNT(*).

Feature 7: Delete Weather History
Menu:
7. Delete Weather History
Allow users to remove records.
This revises:
DELETE Query
commit()

Feature 8: Export Weather History
Create a text file:
weather_history.txt
Read all records from MySQL and save them into the file.
Example:
Bangalore | 31°C | Sunny

Mumbai | 29°C | Cloudy

Chennai | 34°C | Hot
This combines:
PDBC
File Handling

Feature 9: Save Complete API Response
Create another table column:
raw_response
Store the entire JSON response as text.
Hint:
Convert dictionary to string before storing.

Bonus Challenge 1
Store additional weather details:
Feels Like Temperature
Pressure
Visibility
UV Index
Explore the API response to find the keys.

Bonus Challenge 2
Display Statistics
Menu:
8. Statistics
Show:
Total Searches
Highest Temperature
Lowest Temperature
Average Temperature
Hint:
Use SQL aggregate functions.

Bonus Challenge 3
Create Separate Functions For:
Database Connection
Weather API Call
Insert Weather Data
View History
Export History
This makes the code more modular.

Concepts Practiced
Requests Module
GET Requests
Query Parameters
JSON Responses
Status Codes
PDBC
Connection
Cursor
INSERT
SELECT
DELETE
commit()
fetchall()
MySQL
Tables
Records
Queries
Aggregations
Python
Functions
Loops
Conditions
Exception Handling

Real World Flow
User
   ↓
Python Application
   ↓
Weather API
   ↓
JSON Response
   ↓
PDBC
   ↓
MySQL Database
This is very similar to how real backend systems collect and store data from external APIs.

Submission Requirements
Submit:
weather_app.py
Database:
weather_db
weather_reports
Optional:
weather_history.txt
if export functionality is implemented.





Weather Data Logger System - Phase 2
Regex Validation Upgrade

Objective
In the previous assignment, you built a Weather Data Logger System that:
Retrieved weather data from WeatherAPI
Displayed weather information
Stored weather information in MySQL using PDBC
Allowed users to view weather history
In this phase, you will enhance the project by introducing Regex-based validation before data is stored in the database.
This simulates how real backend applications validate incoming data before saving it.

Existing Flow
Your current application works like this:
User
 ↓
Weather API
 ↓
JSON Response
 ↓
MySQL

New Flow
After this enhancement, your application should work like this:
User
 ↓
Weather API
 ↓
JSON Response
 ↓
Regex Validation
 ↓
MySQL

Why Validation?
Imagine the API returns:
City        : Bangalore123
Country     : India123
Temperature : Hot
Humidity    : High
Should this be stored?
No.
Before saving data, every field should be validated.

Task 1: Create Validation Functions
Create separate functions:
validate_city()
validate_country()
validate_temperature()
validate_humidity()
validate_wind_speed()
validate_condition()
Each function should:
Return True if valid
Return False if invalid

Task 2: Validate City Name
Examples:
Bangalore
Mumbai
New Delhi
Los Angeles
Valid
Examples:
12345
Mumbai123
@@Mumbai
Invalid
Rules:
Alphabets allowed
Spaces allowed
Use Regex.

Task 3: Validate Country Name
Examples:
India
United States
United Kingdom
Valid
Examples:
India123
12345
@@India
Invalid
Rules:
Alphabets allowed
Spaces allowed
Use Regex.

Task 4: Validate Temperature
Examples:
31
25
-5
42
Valid
Examples:
31C
Hot
Thirty
Invalid
Rules:
Numeric values only
Negative values should also be accepted
Use Regex.

Task 5: Validate Humidity
Examples:
65
80
95
Valid
Examples:
65%
High
abc
Invalid
Rules:
Numeric values only
Use Regex.

Task 6: Validate Wind Speed
Examples:
12
25
50
Valid
Examples:
12km
Fast
abc
Invalid
Rules:
Numeric values only
Use Regex.

Task 7: Validate Weather Condition
Examples:
Sunny
Cloudy
Mist
Partly Cloudy
Valid
Examples:
Sunny123
12345
@@@
Invalid
Rules:
Alphabets allowed
Spaces allowed
Use Regex.

Task 8: Master Validation Function
Create:
validate_weather_data()
This function should call:
validate_city()
validate_country()
validate_temperature()
validate_humidity()
validate_wind_speed()
validate_condition()
If every validation passes:
Return True
Else:
Return False


Task 9: Prevent Invalid Inserts
Before executing:
INSERT INTO weather_reports
Validate all fields.
If validation succeeds:
Save record to MySQL
Else:
Display:

Validation Failed
Record Not Saved

Feature 1: Validation Report
Display:
City Validation        : Passed
Country Validation     : Passed
Temperature Validation : Passed
Humidity Validation    : Passed
Wind Speed Validation  : Passed
Condition Validation   : Passed
before inserting into MySQL.

Feature 2: Validation Logging
Create:
validation_log.txt
Store:
Date
Time
City
Validation Status
Example:
15-06-2026 10:30 AM
Bangalore
PASSED
or
15-06-2026 10:32 AM
Mumbai123
FAILED

Feature 3: Count Failed Validations
Display:
Total Failed Validations
during the current execution.
Hint:
Use a counter variable.

Bonus Challenge 1
Allow:
St. Louis
Rio de Janeiro
New York
as valid city names.
Modify your Regex accordingly.

Bonus Challenge 2
Store Validation Status
Add a column:
validation_status
in MySQL.
Store:
PASSED
or
FAILED
for every weather search.

Bonus Challenge 3
Export Invalid Records
Create:
invalid_weather_records.txt
Store any records that fail validation.

Concepts Practiced
Regex
fullmatch()
Character Classes
Quantifiers
Validation Functions
Requests
API Calls
JSON Responses
PDBC
INSERT
SELECT
Database Design
File Handling
Write Validation Logs
Export Invalid Records

Submission Requirements
Submit:
weather_app.py
Database:
weather_db
weather_reports
Files:
validation_log.txt
Optional:
invalid_weather_records.txt

Real World Backend Flow
User
   ↓
Weather API
   ↓
JSON Response
   ↓
Regex Validation
   ↓
Business Rules
   ↓
MySQL Database
This is much closer to how production backend systems process and validate data before storing it permanently.
