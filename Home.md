# Welcome to the -Churn-Telco-Customers-Final-Project wiki!
![image](https://user-images.githubusercontent.com/84546354/158067363-e7856052-b58e-464d-b0c0-a61466c02621.png)

In this project, I will build dashboards that will Analyze telecommunication company's data To determine the reasons of churning out from it!

***


# project steps :
1. question under analysis
2. data acquisition
3. data cleaning
4. data warehouse design and ETL
5. cubes
6. paginated reports
7. dashboards
8. recommendations

***
# 1.question under analysis:
what is the main reasons for churning out from our company?

***
# 2. data acquisition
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

***
# 4.data warehouse design and ETL
## dimensional modelling 
### business process(event)
customer churns from the company.
measure (count of churned customers) , event details(customer , services , offers , status , date , payment method , contract type , location , branch).
![image](https://user-images.githubusercontent.com/84546354/158070691-093e4086-0fd7-4242-a6f1-86a27d1b37fa.png)
### dimension keys
all dimension tables contained surrogate keys(separate key from source system natural key) , in our case we didn't need durable key in the data warehouse.
### dimension types
* role-playing dimension  : dimension date (churn date and join date). 
* conformed dimension : there weren't data marts so there was only one fact table and we didn't need conformed dimension.
* junk dimension : there wasn't a need for it in our case.
* slowly changing dimension : there wasn't a need for it in our case.
* Outrigger Dimension : there wasn't a need for it in our case.
* Snowflake Dimension : dim location and dim branch

 ![image](https://user-images.githubusercontent.com/84546354/158071333-6a213fbb-dcb8-4902-99a4-a213557f04d1.png)
* Fast Changing Dimension (Mini Dimension) :  there wasn't a need for it in our case.
* Shrunken Rollup Dimension :  there wasn't a need for it in our case.
* Multi-valued dimension :  there wasn't a need for it in our case.
* Swappable Dimension : there wasn't a need for it in our case.
* Heterogeneous Dimension : there wasn't a need for it in our case.

### fact type
* transactional fact ✔
* periodic snapshot fact ❌
* accumulating snapshot fact ❌
* factless fact ❌

### measure type
* additive ✔
* semi additive ❌
* non additive ❌

***



## ETL

* 
![image](https://user-images.githubusercontent.com/84546354/158072277-b64f3552-c24b-459e-8b57-df881acb69d0.png)
![image](https://user-images.githubusercontent.com/84546354/158072282-abcd527d-2877-4fcf-a601-5ea8ab6e2b7f.png)
* 
![image](https://user-images.githubusercontent.com/84546354/158072302-d4b6ef08-d0aa-42a5-82dc-b218213405ef.png)
![image](https://user-images.githubusercontent.com/84546354/158072308-bb2ea25f-e0dd-4d00-8302-e2e4fd1d1911.png)
* 
![image](https://user-images.githubusercontent.com/84546354/158072321-1a6e0c57-40fb-4271-94ce-6d0e2627a8a1.png)
![image](https://user-images.githubusercontent.com/84546354/158072323-a261c036-b4f6-4bb1-9855-e4e033e70c6e.png)

***




# 5.CUBES
![image](https://user-images.githubusercontent.com/84546354/158072371-f40fcf15-c94c-4df0-91a3-524a08bea91d.png)
![image](https://user-images.githubusercontent.com/84546354/158072377-8a0292bd-811d-4fb2-a961-3f7a0dc497a4.png)

***
# 6.paginated reports
we wanted to create paginated reports and bin them to power BI service
![image](https://user-images.githubusercontent.com/84546354/158072555-fc2062c7-86ea-484f-9953-3faf92da3657.png)

![image](https://user-images.githubusercontent.com/84546354/158072542-d1d01548-3209-41a1-89ea-fc51c11943bd.png)

***

# 7.dashboards
we built reports on power bi desktop and published them on power bi service
![image](https://user-images.githubusercontent.com/84546354/158072704-8f69e121-ab81-4945-844d-010087a4ee92.png)
![image](https://user-images.githubusercontent.com/84546354/158072720-029c894e-ebad-41e4-9972-75e2df26022c.png)
![image](https://user-images.githubusercontent.com/84546354/158072748-a60d827a-f018-4a3f-a075-b46cf1bcf389.png)
![image](https://user-images.githubusercontent.com/84546354/158072760-0201b9f9-d9e5-4ad7-8779-c0081327d7c2.png)
![image](https://user-images.githubusercontent.com/84546354/158072766-366e9c4a-daed-4bb7-b2c4-768c7cecdc7d.png)

![image](https://user-images.githubusercontent.com/84546354/158072821-998ded64-baec-4220-b060-6a17580faa38.png)

***



# 8. recommendations
* 
![image](https://user-images.githubusercontent.com/84546354/158073019-39ec393a-b7ce-4c1a-aca3-820b0bbbf29b.png)
* 
![image](https://user-images.githubusercontent.com/84546354/158073026-e11c7909-95fa-4150-b427-2806cbd0abaf.png)
* 
![image](https://user-images.githubusercontent.com/84546354/158073030-85650c3a-6be5-40e9-acbe-1e26cff0c5e5.png)
* 
![image](https://user-images.githubusercontent.com/84546354/158073038-c90c175f-d262-433d-b05b-101e3d6bd363.png)
* 
![image](https://user-images.githubusercontent.com/84546354/158073042-0806f924-d4eb-452a-b9b2-c06cd201129e.png)
* 
![image](https://user-images.githubusercontent.com/84546354/158073049-f0ff7eee-6319-4029-8f24-005175fd2319.png)
* 
![image](https://user-images.githubusercontent.com/84546354/158073055-f7f3becf-e06c-48ac-85c8-285e4fa24a36.png)
* 
![image](https://user-images.githubusercontent.com/84546354/158073071-35b24853-329f-457c-9a7e-9839492022fa.png)
* 
![image](https://user-images.githubusercontent.com/84546354/158073082-67779492-0c2c-4e2a-aa6f-4e5f36009776.png)

# presentation
you can have a look at it , i put the file in code section 
![image](https://user-images.githubusercontent.com/84546354/158073720-0202d367-a4e3-452e-96a5-8bdc10b3036b.png)


