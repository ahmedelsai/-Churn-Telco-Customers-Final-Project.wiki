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
# 5.paginated reports
we wanted to create paginated reports and bin them to power BI service
![image](https://user-images.githubusercontent.com/84546354/158072555-fc2062c7-86ea-484f-9953-3faf92da3657.png)

![image](https://user-images.githubusercontent.com/84546354/158072542-d1d01548-3209-41a1-89ea-fc51c11943bd.png)

***

# dashboards
we built reports on power bi desktop and published them on power bi service
![image](https://user-images.githubusercontent.com/84546354/158072704-8f69e121-ab81-4945-844d-010087a4ee92.png)
![image](https://user-images.githubusercontent.com/84546354/158072720-029c894e-ebad-41e4-9972-75e2df26022c.png)
![image](https://user-images.githubusercontent.com/84546354/158072748-a60d827a-f018-4a3f-a075-b46cf1bcf389.png)
![image](https://user-images.githubusercontent.com/84546354/158072760-0201b9f9-d9e5-4ad7-8779-c0081327d7c2.png)
![image](https://user-images.githubusercontent.com/84546354/158072766-366e9c4a-daed-4bb7-b2c4-768c7cecdc7d.png)

![image](https://user-images.githubusercontent.com/84546354/158072821-998ded64-baec-4220-b060-6a17580faa38.png)


