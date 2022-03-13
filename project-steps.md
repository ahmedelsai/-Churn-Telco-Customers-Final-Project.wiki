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



