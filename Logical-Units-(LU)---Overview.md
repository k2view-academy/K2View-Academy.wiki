# What is a Logical Unit (LU)?
Logical Units (LU) are hierarchical presentations of the data related to a defined business entity. Data in an LU can be extracted from different sources. For example, a customer’s data could be derived from CRM, DW, Usage, Billing, Ordering or Collection systems. The data collected from all a customer’s sources is encapsulated into one micro-database so that data can be efficiently accessed.
In each LU one business entity is defined as the single Main Business Object while the remaining entities are considered as its related Subordinate Entities. 

For example: 
### Scenario 1-  Customer Services in a Phone Company:
Most data is related to customer queries, for example about invoices and billing. 

![Overview_schema_example_1](https://user-images.githubusercontent.com/61159307/78473017-14498500-7746-11ea-92b2-6b486238aee6.png)

* Logical Unit = Customer.
* Main Object = Customer.
* Subordinate Entity 1 = Subscriber holding data related to Offers and Devices.
* Subordinate Entity 2 = Account holding data related to Invoices and Payments. 

### Scenario 2- Device LU:  
Services are provided in a phone lab and most data is stored on a device.

![Overview_Schema_example_2](https://user-images.githubusercontent.com/61159307/78473020-17447580-7746-11ea-988d-68fa73fa39b3.png)

* Logical Unit = Device.
* Main Object = Device.
* Subordinate Entity 1 = Subscriber holding data related to Account and Customer. 
* Subordinate Entity 2 = Offer holding data related to Invoices and Payments.

[Click to learn how to Define a Logical Unit.](https://github.com/k2view-academy/K2View-Academy/wiki/Create-a-Logical-Unit-(LU)-Overview)


## What are Logical Unit Types (LUT) and Logical Unit Instances (LUI)?
* An LUT specifies the type of LU representing business-oriented data like Customer, Product or Patient. An LUT is defined and configured in Fabric Studio.
* An LUI is an instance of an LUT like Customer 123, Product N23RX or Patient 2344433456. Each LUI is stored in a separate SQLite file micro-database.
* LU data is accessed at an LU instance level. The SQL statements executed on the LU tables return the data of the instance in the scope of the Fabric session. Therefore, the Get instance command must be executed before executing SQL statements on the LU.

[Click for more information about LU Schema window.](https://github.com/k2view-academy/K2View-Academy/wiki/Logical-Unit-(LU)-Window)

Click for more information about the Get Instance Command.

Click for more information about the Storage and Management of LU Instances.

## What Should I Know Before Building an LU?
When defining an LU, carefully analyze the requirements of the project and the number of LU needed for each business entity. 
* Define the business need and the level of data that is exposed. 
* Analyze the main business entity of the source.

## Business Needs and the Level of Data Exposed
1. Learn about the project requirements. For example:
    * Most common data retrieval scenarios.
    * Types of information required. 
    * Level of the information, like customer, location or device. 
2. Check that the LU structure will provide the required data. For example:
    * If the majority of data needed is on a customer level, define the **Customer**as the **Root Entity**. 
    * If the majority of data needed is about the device, define the **Device**as the **Root Entity**.

## Following the Inner Structure of the Source
When building an LU, consider the logical structure and the main entity of each source. 
For example: if the main entity of the **Ordering DB** is the **Order ID**, select the **Order**as the **Main Business Entity** when building an LU above the Ordering DB.  

 
## General Recommendations for Designing a Logical Unit (LU)  
1.	Define the LU to be as small as possible to enable more efficiency during: 
    * Maintenance of LU holding multiple tables.
    * Data synchronization of tables when updating data. 
    * Tuning the migration process - working on small LU simultaneously in comparison to large LU. 
2.	Build a separate LU for each source and get the data from several LU types if needed.
3.	Incorporate several source systems into one LU, for example in the following scenarios:
    * Small amount of data per instance in each source system. 
    * API extracting data from Fabric need data from multiple sources. 
    * When implementing a real-time action based on an event like a Golden Gate update, and the action depends on multiple data systems.




