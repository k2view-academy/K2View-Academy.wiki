## Table Population Links Overview
* The LU Schema structure displays a hierarchical representation of the data related to the root table. 
* Each table population must be linked to a parent table via its input arguments (input fields).  
* An LU table can be added to an LU schema without a population whereby the table is not populated by the sync of the instance, but is populated in a separate transaction. 
* A table can have several populations and each population of the table can have a different connection to a different parent table. 
* Each population must be linked to the same parent table. A link can be based on several fields which are all linked to **the same** parent table.
* The data in each table population is fetched from the source system based on the parent columns connected to each table’s Population object.

Click for more information about Table Population.

Click for more information about Fabric as a System of Records.

**For example:** an ADDRESS LU table is populated by two populations: 
* Population 1, populates the customer’s billing address. It is linked to the CUSTOMER table and selects source address records using the customer_id setting connected to this population.

![image](https://k2vacademy.s3.amazonaws.com/Fabric/1_LU_Schema_and_Overview/1.12_%20Link%20table%20populations_knowledge_Item/1_12_Population_Link_Address_to_Customer.png)

* Population 2,  populates the the installation address of each subscription. It is linked to the SUBSCRIBER table and selects the source address records via the subscriber_id setting connected to this population.

![image](https://k2vacademy.s3.amazonaws.com/Fabric/1_LU_Schema_and_Overview/1.12_%20Link%20table%20populations_knowledge_Item/1_12_Population_Link_Address_to_Subscriber.png)

## What are the Table Population's input Arguments?
There are two types of population objects:
* DB query
* Root function

**Root Function**
* Each root function must have at least one input parameter.
* A population can be linked to a parent table via its input parameters based on a root function. 
* The root function of a root LU table can have only one input parameter and is populated by the Instance ID.

**DB Query**
* A DB query population can be linked by an object to a parent table via its input argument fields. Only input arguments that are defined as True can be linked to parent tables.
* In the DB query of a root table only one field can be defined as True in the input DB query which is populated by the instance ID.
* Other LU tables can have several fields defined as input arguments. 
Click for more information about Table Population Types.

## How Do I Edit the Input Arguments In a DB Query?
When creating a DB query, by default all input fields are set to True.  To edit an input argument, do the following: 

Click the left part of the population window (the DB query) and verify that the fields that should be linked to the **parent table** are set to **True**. Other fields which do not need to be linked to a parent table, can be set to or **False**. 

## How Do I Link a Table Population to the LU Schema? 
A link can be added in both directions:
* **Child to parent**, linking the child population to a parent table.
* **Parent to child**, linking a parent table to a selected child population.

## How Can I Link the Child Population to a Parent Table? 
1. Click the **child population** header.
1. Connect each **input field** to a **parent table** using one of the following methods:\
  a. Drag the **connection line** to the **parent table** and **field**.\
  b. Right click, select **Add link** from and then click the **parent table** and **field**.

**Note:** Link all the input fields of the selected population object to one parent table. A table population object cannot be linked to several parent tables. 

## How can I Link a Parent Table to a Child Population?
1. Click the **parent table**.
1. Connect each **parent field** to the **child population** using one of the following methods:
  a. Click the **child population** header and drag the **connection line** to the **parent table** and **field**.
  b. Right click, select **Add link** to and then select the **child population** and **field**.

**Note:** Link all input fields of the selected population object to one parent table. A table population object cannot be linked to several parent tables. 

## How Can I Delete Table Population Links?
Click the **link** and press the **Delete key**, or right click and select **Delete**.

