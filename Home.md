# Welcome to the -Churn-Telco-Customers-Final-Project wiki!
![image](https://user-images.githubusercontent.com/84546354/158067363-e7856052-b58e-464d-b0c0-a61466c02621.png)

In this project, I will build dashboards that will Analyze telecommunication company's data To determine the reasons of churning out from it!

***


# project steps :
1. question under analysis
2. data acquisition
3. data cleaning
4. data base design
5. data warehouse design and ETL
6. analysis and cubes
7. paginated reports
8. dashboards
9. recommendations

***
# 1.question under analysis:
what is the main reasons for churning out from our company?

***
# 2. data acquistion
## * selecting data sources
This project uses freely available data from kaggle.
**the first data source** is **https://www.kaggle.com/yeanzc/telco-customer-churn-ibm-dataset**Context
A fictional telco company that provided home phone and Internet services to 7043 customers in California in Q3.

Data Description
7043 observations with 33 variables

CustomerID: A unique ID that identifies each customer.

Count: A value used in reporting/dashboarding to sum up the number of customers in a filtered set.

Country: The country of the customer’s primary residence.

State: The state of the customer’s primary residence.

City: The city of the customer’s primary residence.

Zip Code: The zip code of the customer’s primary residence.

Lat Long: The combined latitude and longitude of the customer’s primary residence.

Latitude: The latitude of the customer’s primary residence.

Longitude: The longitude of the customer’s primary residence.

Gender: The customer’s gender: Male, Female

Senior Citizen: Indicates if the customer is 65 or older: Yes, No

Partner: Indicate if the customer has a partner: Yes, No

Dependents: Indicates if the customer lives with any dependents: Yes, No. Dependents could be children, parents, grandparents, etc.

Tenure Months: Indicates the total amount of months that the customer has been with the company by the end of the quarter specified above.

Phone Service: Indicates if the customer subscribes to home phone service with the company: Yes, No

Multiple Lines: Indicates if the customer subscribes to multiple telephone lines with the company: Yes, No

Internet Service: Indicates if the customer subscribes to Internet service with the company: No, DSL, Fiber Optic, Cable.

Online Security: Indicates if the customer subscribes to an additional online security service provided by the company: Yes, No

Online Backup: Indicates if the customer subscribes to an additional online backup service provided by the company: Yes, No

Device Protection: Indicates if the customer subscribes to an additional device protection plan for their Internet equipment provided by the company: Yes, No

Tech Support: Indicates if the customer subscribes to an additional technical support plan from the company with reduced wait times: Yes, No

Streaming TV: Indicates if the customer uses their Internet service to stream television programing from a third party provider: Yes, No. The company does not charge an additional fee for this service.

Streaming Movies: Indicates if the customer uses their Internet service to stream movies from a third party provider: Yes, No. The company does not charge an additional fee for this service.

Contract: Indicates the customer’s current contract type: Month-to-Month, One Year, Two Year.

Paperless Billing: Indicates if the customer has chosen paperless billing: Yes, No

Payment Method: Indicates how the customer pays their bill: Bank Withdrawal, Credit Card, Mailed Check

Monthly Charge: Indicates the customer’s current total monthly charge for all their services from the company.

Total Charges: Indicates the customer’s total charges, calculated to the end of the quarter specified above.

Churn Label: Yes = the customer left the company this quarter. No = the customer remained with the company. Directly related to Churn Value.

Churn Value: 1 = the customer left the company this quarter. 0 = the customer remained with the company. Directly related to Churn Label.

Churn Score: A value from 0-100 that is calculated using the predictive tool IBM SPSS Modeler. The model incorporates multiple factors known to cause churn. The higher the score, the more likely the customer will churn.

CLTV: Customer Lifetime Value. A predicted CLTV is calculated using corporate formulas and existing data. The higher the value, the more valuable the customer. High value customers should be monitored for churn.

Churn Reason: A customer’s specific reason for leaving the company. Directly related to Churn Category.
![image](https://user-images.githubusercontent.com/84546354/158068335-e996f62d-056a-4f6d-b3e5-07f3b685d541.png)
so we needed  **the second data source** which was data of company's employees and  **the third data source** which was data of company's branches
![image](https://user-images.githubusercontent.com/84546354/158068498-2b114f74-f60a-44b2-b3a3-6944457317ed.png)

## * exporting data into sql server
tables were in csv format and techniques used to export them were s**ql server export and import wizard** and **bulk insert** statement

***
# 3.data cleaning
## * filtering unwanted columns
there were really many columns that wouldn't be useful for analysis 
##  * cleaning strings
## *  handling null values
##  * handling duplicated values