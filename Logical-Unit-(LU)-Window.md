### Logical Unit (LU) - Related Objects
The following objects are located under each Logical Unit (LU) in the Project Tree:
* [Schema](https://github.com/k2view-academy/K2View-Academy/wiki/Logical-Unit-(LU)-Window#logical-unit-lu-schema)
* Java - 
    * Globals
    * Functions 
* Resources
* Translations
* [Tables](https://github.com/k2view-academy/K2View-Academy/wiki/Adding-a-Table-to-the-LU-Schema)
* Parsers
* Instance Groups: lists of instances to be migrated into Fabric for the LU 
* Broadway
* Jobs
* IIDFinder 

### Opening the Logical Unit (LU) Window
Go to the Project Tree, click the Logical Unit and then click the schema to open the Logical Unit window.

### Logical Unit (LU) Window
![image](https://k2vacademy.s3.eu-west-2.amazonaws.com/Drop%201/Fabric/1_LU_Schema_and_Overview/1.3_Logical_Unit_Schema_Window/1.3_LU_Schema_WIndow.PNG)

The Logical Unit window has three main sections:
* [Logical Unit schema.](https://github.com/k2view-academy/K2View-Academy/wiki/Logical-Unit-(LU)-Window#logical-unit-lu-schema)
* [Logical Unit tabs.](https://github.com/k2view-academy/K2View-Academy/wiki/Logical-Unit-(LU)-Window#logical-unit-lu-tabs)
* [Logical Unit toolbar.](https://github.com/k2view-academy/K2View-Academy/wiki/Logical-Unit-(LU)-Window#logical-unit-lu-schema-window-toolbar) 

### Logical Unit (LU) Schema
The Logical Unit Schema is a work area where you can define the Logical Unit structure. 
* A Logical Unit Schema displays a hierarchical representation of all business entities related to a root table.  
* A Logical Unit contains a root table and a hierarchical structure of the LU tables.
* Each table can have one or several populations where each population is linked to the parent population of the parent table.
[Click for more information about Logical Unit Tables.](https://github.com/k2view-academy/K2View-Academy/wiki/Adding-a-Table-to-the-LU-Schema)
[Click for more information about LU Table Population.](https://github.com/k2view-academy/K2View-Academy/wiki/Building-an-LU-Hierarchy---Linking-Table-Populations)

### Customer LU Schema Example 

![image](https://k2vacademy.s3.eu-west-2.amazonaws.com/Drop%201/Fabric/1_LU_Schema_and_Overview/1.3_Logical_Unit_Schema_Window/1.3_LU_Schema_WIndow.PNG)


* The main display shows the hierarchy of the tables included in the Logical Unit and the relationships between them.
* Each table is displayed with all of its fields in a scrollable table.
* Each field is displayed in a separate line, by name with a small colored icon. The icon color indicates the data type of the field:
    * Grey: Blob
    * Red: Text
    * Green: Real
    * Blue: Integer

### Logical Unit (LU) Tabs



Properties Tab | Contains the properties on a LU level.
-- | --
References Tab | Used to configure  the Reference Tables that are accessible from this   Logical Unit.
Enrichment Order Tab  | * Defines the order of the   Enrichment Functions  execution by using the up and down arrows.    * Only enrichment functions   that are directly related to specific LU tables are included in the display.
DB Objects Tab | ·      Displays the list of   objects in the source database according to the DB Interface selected in the DB   Connection  field.   ·      DB objects can be   refreshed by clicking the Refresh icon adjacent to the DB Connection dropdown   list.    ·      Dragging an object to a diagram   creates a new table in the schema.
Objects Tab | ·      Displays all table   objects  defined under the LU tree that are not in the diagram.   ·      Drag the required table   into the Logical Unit diagram area to add it.
Diagram Outline Tab | Displays an overview of the LU structure and enables   searching for a subset of tables included in the schema.


### Logical Unit (LU) Schema Window Toolbar
By default, the LU Diagram window displays the following toolbar.

![image](https://user-images.githubusercontent.com/61159307/78511902-02e59480-77a9-11ea-9efc-257ac8dfebea.png)

You can customize your window by adding or deleting toolbars to/from diagram windows.

![](C:\Users\User\Documents\K2VIEW\Pictures for GIT)
![image](https://user-images.githubusercontent.com/61159307/78511915-15f86480-77a9-11ea-9a46-80070c80f29b.png)
   | Group SubGraph.
--- | --
![image](https://user-images.githubusercontent.com/61159307/78511915-15f86480-77a9-11ea-9a46-80070c80f29b.png)  | Ungroup SubGraph.
  | Update Tables from Database.   When clicked, the LU tables schema is refreshed from the   source DB. This action is needed if the schema of the LU tables has been updated   in the source DB.   Note: only current tables are updated. Tables are added   or deleted from a LU manually.
  | Refresh Items, refreshes items from an implementation   into the LU schema.

Click for more information about Group and Ungroup SubGraph Objects.
Click for more information about Fabric Studio Diagrams Toolbars.


