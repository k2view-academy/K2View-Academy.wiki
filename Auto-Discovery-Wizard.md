## Auto Discovery Wizard Overview 
The Fabric Studio Auto Discovery Wizard enables you to automatically generate (or edit) a new LU DB schema based on predefined database constraints like a Primary Key or a Foreign Key. 
The Auto Discovery Wizard can run in two modes:
* Fast, the Auto Discovery Wizard generates a new Logical Unit schema based on Foreign Keys only.
* Medium, the Auto Discovery Wizard generates a new Logical Unit schema based on Primary Keys, Foreign Keys and Virtual Primary Keys. This mode allows you to be more involved in certain aspects of the process. 

## How Do I Use the Auto Discovery Wizard?

### STEP 1: Define the DB Interface
The first screen displays a list of all DB interfaces defined in a Fabric project. You need to select the required DB interface for the Auto Discovery process.

![image](https://k2vacademy.s3.amazonaws.com/Fabric/1_LU_Schema_and_Overview/1.6_Auto_Discovery_Wizard/1.6_auto_discovery_step_1.png)


1. Click the **DB interface** to display its connection string.
1. To validate the connection settings, click **Test Connection**. 
1. Click **Next**.

### STEP 2: Define the Root Table and Field
In this step you will select a table and field as the root of the new DB interface and its primary key whereby the root is populated with information about the Logical Unit’s root table and the Instance ID of the LU.

![image](https://k2vacademy.s3.amazonaws.com/Fabric/1_LU_Schema_and_Overview/1.6_Auto_Discovery_Wizard/1.6_auto_discovery_step_2.png)


1. Go to the **Tables** list and click the **root table** and then click the **Instance ID.**
1. Optional: In the **File Name Prefix** field, enter a **string prefix** for the LU **table names**. By default, the LU table name receives the name of the original source DB table.
1. Optional: Uncheck **Add schema name to the generated files**. When checked, the Schema Name is concatenated to the LU Table Name.  
1. Click **Next**.

### STEP 3: Define the Auto Discovery Mode and Settings
This screen allows you to select the Auto Discovery mode (auto discovery type) and add additional settings to it.

![image](https://k2vacademy.s3.amazonaws.com/Fabric/1_LU_Schema_and_Overview/1.6_Auto_Discovery_Wizard/1.6_auto_discovery_step_3.png)

## Auto Discovery Mode (Type):  
Auto Discovery supports the following modes:
* **Fast mode** - the default mode. Follow the connections of the physical foreign keys as defined in the selected database to identify the relationships between the database tables. 
* **Medium mode** – allows you to be more involved in certain aspects of the process and checks the primary key fields in the tables to search for a link between the tables.  

Click for more information about Medium Mode Settings. 

### Auto Discovery Settings
<table>
<tbody>
<tr>
<td width="160">
<p>Tables Regular Expression Checkbox</p>
</td>
<td colspan="2" width="444">
<p>Optional. To limit the number of tables included in the Auto Discovery Wizard, define a subset of the source DB tables to be connected.</p>
<p>A subset is defined using a regular expression that matches the names of the tables to be included. By default, it is populated by the schema name of the selected DB.</p>
<p>Example 1: if the schema name is CRM_DB, then this field is populated by default by ^CRM_DB\. &nbsp;</p>
<p>Example 2: if the regular expression ^CUSTOMER is defined, the Auto Discovery Wizard searches for relationships only within tables whose name begins with CUSTOMER.</p>
</td>
</tr>
<tr>
<td width="160">
<p>Enable Backwards Discovery Checkbox</p>
<p>&nbsp;</p>
</td>
<td colspan="2" width="444">
<p>By default, this checkbox is unchecked. When checked, the tables, identified by Auto Discovery as the parent tables of the selected root table, are added to the LU schema as children tables instead of being filtered out the schema.</p>
<p>See the example in Step 4 below.</p>
</td>
</tr>
<tr>
<td width="160">
<p>Medium Mode Parameters</p>
</td>
<td colspan="2" width="444">
<p>These settings are optional and are only displayed when Medium Mode is checked in the left pane.</p>
</td>
</tr>
<tr>
<td width="160">
<p>&nbsp;</p>
</td>
<td width="123">
<p>Column Aliases Collections</p>
</td>
<td width="321">
<p>Define the relationship between fields within different tables.</p>
<p>You can drag columns from the tables of the selected DB or edit this field manually.</p>
<p>For example:&nbsp; If you populate the alias using CUSTOMER_ID, CUST_ID, CUST_NO, then Auto Discovery links between these fields even though they have different names.</p>
</td>
</tr>
<tr>
<td width="160">
<p>&nbsp;</p>
</td>
<td width="123">
<p>Virtual Primary Keys</p>
</td>
<td width="321">
<p>Fields that were not originally defined as primary keys that are recognized and treated as a primary key by the Auto Discovery Wizard in addition to the originally defined primary keys.</p>
</td>
</tr>
<tr>
<td width="160">
<p>&nbsp;</p>
</td>
<td width="123">
<p>Primary Keys that are Skipped</p>
</td>
<td width="321">
<p>Primary keys that need to be ignored or skipped by the Auto Discovery Wizard.</p>
</td>
</tr>
</tbody>
</table>

<table>
<tr>
   <td>
     <ul>TABLES REGULAR EXPRESSION CHECKBOX</ul>
   </td>
   <td>
     <ol>Optional. To limit the number of tables included in the Auto Discovery Wizard, define a subset of the source DB tables to be connected. 
A subset is defined using a regular expression that matches the names of the tables to be included. By default, it is populated by the schema name of the selected DB. 
Example 1: if the schema name is CRM_DB, then this field is populated by default by ^CRM_DB\.  
Example 2: if the regular expression ^CUSTOMER is defined, the Auto Discovery Wizard searches for relationships only within tables whose name begins with CUSTOMER.</ol>
   </td>
</tr>
<tr>
   <td>
     <ul>ENABLE BACKWARDS DISCOVERY CHECKBOX</ul>
   </td>
   <td>
     <ol>By default, this checkbox is unchecked. When checked, the tables, identified by Auto Discovery as the parent tables of the selected root table, are added to the LU schema as children tables instead of being filtered out the schema. 
See the example in Step 4 below.</ol>
   </td>
</tr>
<tr>
<tr>
   <td>
     <ul>MEDIUM MODE PARAMETERS</ul>
   </td>
   <td>
     <ol colspan="2">These settings are optional and are only displayed when Medium Mode is checked in the left pane.</ol>
   </td>
</tr>
<tr>
   <td>
     <ul></ul>
   </td>
   <td>
     <ol>Column Aliases Collections</ol>
   </td>
<td>
     <ol>Define the relationship between fields within different tables. 
You can drag columns from the tables of the selected DB or edit this field manually. 
For example:  If you populate the alias using CUSTOMER_ID, CUST_ID, CUST_NO, then Auto Discovery links between these fields even though they have different names.</ol>
   </td>
</tr>
<tr>
   <td>
      <img src="https://www.k2view.com/hubfs/K2View_February2020/Image/Logo.png"/>
   </td>
   <td>
      <a href="https://github.com/k2view-academy/K2View-Academy">A link inside a table</a>
   </td>
</tr>
</table>

Tables Regular Expression Checkbox | Optional. To limit the number of tables included in the   Auto Discovery Wizard, define a subset of the source DB tables to be connected.      A subset is defined using a regular expression that   matches the names of the tables to be included. By default, it is populated   by the schema name of the selected DB.    Example 1: if the schema name is CRM_DB, then this   field is populated by default by ^CRM_DB\.     Example 2: if the regular expression ^CUSTOMER is   defined, the Auto Discovery Wizard searches for relationships only within   tables whose name begins with CUSTOMER.
-- | --
Enable Backwards Discovery Checkbox | By default, this checkbox is unchecked. When checked,   the tables, identified by Auto Discovery as the parent tables of the selected   root table, are added to the LU schema as children tables instead of being filtered   out the schema.    See   the example in Step 4 below.
Medium Mode Parameters | These settings are optional and are only displayed when   Medium Mode is checked in the left pane.
  | Column Aliases Collections | Define the relationship between fields within different   tables.    You can drag columns from the tables of the selected DB   or edit this field manually.    For example:  If   you populate the alias using CUSTOMER_ID, CUST_ID, CUST_NO, then Auto   Discovery links between these fields even though they have different names.
  | Virtual Primary Keys | Fields that were not originally defined as primary keys   that are recognized and treated as a primary key by the Auto Discovery Wizard   in addition to the originally defined primary keys.
  | Primary Keys that are Skipped | Primary keys that need to be ignored or skipped by the   Auto Discovery Wizard.


### STEP 4: Check the ERD Diagram
Display the suggested ERD diagram and the selected root table (pink) and related tables. Connections are colored:
* Foreign key connection = blue.
* Primary key connection = green.
* Virtual key connection = olive.
If the selected root table is not defined as the root of the identified ERD, consider changing the selected root table or check the Enable Backwards Discovery checkbox. If not, the created LU includes only the selected root table and its subordinate table. 

**For Example** 
![image](https://k2vacademy.s3.amazonaws.com/Fabric/1_LU_Schema_and_Overview/1.6_Auto_Discovery_Wizard/1.6_auto_discovery_step_4.1.png)

The selected root table is CRM_DB.ACTIVITY. However, the Auto Discovery Wizard identifies the CRM_DB.CUSTOMER as the main (root) table of the CRM_DB. 
When saving the CRM_DB.ACTIVITY table as a root table:
1. **If Enable Backwards Discovery** is unchecked (default), then Auto Discovery creates the following LU and filters out the remaining tables of the ERD diagram.

![image](https://k2vacademy.s3.amazonaws.com/Fabric/1_LU_Schema_and_Overview/1.6_Auto_Discovery_Wizard/1.6_auto_discovery_step_4.2.png)

2. When **Enable Backwards Discovery** is checked, Auto Discovery creates the following LU and links the CUSTOMER table and its subordinate table to the ACTIVITY table.

![image](https://k2vacademy.s3.amazonaws.com/Fabric/1_LU_Schema_and_Overview/1.6_Auto_Discovery_Wizard/1.6_auto_discovery_step_4.3.png)

### Create the Logical Unit Diagram 
Display the suggested logical unit diagram and click **Finish** to create the LU. 

![image](https://k2vacademy.s3.amazonaws.com/Fabric/1_LU_Schema_and_Overview/1.6_Auto_Discovery_Wizard/1.6_auto_discovery_create_lu_diagram.png)

Optional: you can check tables out of the LU schema to create them as LU tables and add them manually to your LU if needed. 
