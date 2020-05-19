Translations can be used in the Table Population of an LU Table, a Reference Table or a Parser Map when a specific set of Data Transformation rules is required. Translations can also be used in any Fabric Project functions  or Web Services.

**Click for more information about Translations – Code Examples.**

### How do I Add a Translation to a Table Population?
 
1.	Go to the **Project Tree**, click **Logical Units** and then click the **<LU Name>**. 
2.	Click **Tables** and the **<Table Name>** and then click **<Table Population>**
3.	Click the **Objects** tab in the right panel of the **Table Population** working area.
4.	Click **Translations** and then click the **Translation** in the list. The list includes the Translation objects defined under the selected LU and under the Shared Objects.
5.	Drag the **Translation** to the working area.
6.	Connect the **Translation’s Input** and **Output** fields to the **Table Columns**, as follows:\
    a. Translation **Input** fields can be either connected to the **Source Object** or other Fabric objects, attached to the **Table Population** like functions or Lookups.\
    b. Translation **Output** fields can be connected either to the **Target Object** or other Fabric objects, attached to the **Table Population** like functions or Lookups. 

**Click for more information about Creating a New Translation.**\
**Click for more information about Table Population Transformation Objects.**

### How do I Add A Translation to a Parser Map?
 
1.	Go to the **Project Tree**, click **Logical Units** and then click the **<LU Name>**. 
2.	Click **Parsers** and then click **<Parser Map>**.
3.	Click the **Objects** tab in the right panel of the **Parser Map** working area.
4.	Click **Translations** and then click the **Translation** in the list.
5.	Drag the **Translation** into the working area.
6.	Connect the Translation’s **Input** and the **Output** fields. 
    a. Translation **Input** fields can be either connected to the **Source Object**, other Fabric objects or attached to the **map** like functions or Lookups.
    b. Translation **Output** fields can be connected either to the **Target Object,** other Fabric objects or attached to the **map** like functions or Lookups. 


### How do I Use a Translation in a Java File in Fabric?
 
Translations can be used in any Project functions defined in Fabric. 
* Translations used in an LU function can be defined either on an LU level or on a Shared Objects level.
* Translations used in Web Services must be defined on a Shared Objects level.\
When editing a Java file, two built-in functions are available and displayed in the **Objects** tab.


**Click for more information about Translations – Code Examples.**

