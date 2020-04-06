## Auto Discovery Wizard Overview 
The Fabric Studio Auto Discovery Wizard enables you to automatically generate (or edit) a new LU DB schema based on predefined database constraints like a Primary Key or a Foreign Key. 
The Auto Discovery Wizard can run in two modes:
* Fast, the Auto Discovery Wizard generates a new Logical Unit schema based on Foreign Keys only.
* Medium, the Auto Discovery Wizard generates a new Logical Unit schema based on Primary Keys, Foreign Keys and Virtual Primary Keys. This mode allows you to be more involved in certain aspects of the process. 

## How Do I Use the Auto Discovery Wizard?

**STEP 1: Define the DB Interface**
The first screen displays a list of all DB interfaces defined in a Fabric project. You need to select the required DB interface for the Auto Discovery process.


1. Click the **DB interface** to display its connection string.
1. To validate the connection settings, click **Test Connection**. 
1. Click **Next**.

**STEP 2: Define the Root Table and Field**
In this step you will select a table and field as the root of the new DB interface and its primary key whereby the root is populated with information about the Logical Unit’s root table and the Instance ID of the LU.

1. Go to the **Tables** list and click the **root table** and then click the **Instance ID.**
1. Optional: In the **File Name Prefix** field, enter a **string prefix** for the LU **table names**. By default, the LU table name receives the name of the original source DB table.
1. Optional: Uncheck **Add schema name to the generated files**. When checked, the Schema Name is concatenated to the LU Table Name.  
1. Click **Next**.

**STEP 3: Define the Auto Discovery Mode and Settings**
This screen allows you to select the Auto Discovery mode (auto discovery type) and add additional settings to it.

## AUTO DISCOVERY MODE (TYPE):  
Auto Discovery supports the following modes:
* **Fast mode** - the default mode. Follow the connections of the physical foreign keys as defined in the selected database to identify the relationships between the database tables. 
* **Medium mode** – allows you to be more involved in certain aspects of the process and checks the primary key fields in the tables to search for a link between the tables.  

Click for more information about Medium Mode Settings. 

### Auto Discovery Settings


