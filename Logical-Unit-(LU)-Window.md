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
Go to the **Project Tree**, click the **Logical Unit** and then click the **schema** to open the **Logical Unit** window.

### Logical Unit (LU) Window
![image](https://k2vacademy.s3.amazonaws.com/Fabric/1_LU_Schema_and_Overview/1.3_Logical_Unit_Schema_Window/1.3_LU_Schema_WIndow.png)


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

![image](https://user-images.githubusercontent.com/61159307/79056884-ab8d6b80-7c63-11ea-8170-5c64e03544ed.png)



* The main display shows the hierarchy of the tables included in the Logical Unit and the relationships between them.
* Each table is displayed with all of its fields in a scrollable table.
* Each field is displayed in a separate line, by name with a small colored icon. The icon color indicates the data type of the field:
    * Grey: Blob
    * Red: Text
    * Green: Real
    * Blue: Integer

### Logical Unit (LU) Tabs

<table style="width: 547px;">
<tbody>
<tr style="mso-yfti-irow: 0; mso-yfti-firstrow: yes; mso-prop-change: 'Einav Velan' 20200412T1629;">
<td style="width: 119px;">
<p><strong>Properties Tab&nbsp;</strong></p>
</td>
<td style="width: 414px;">
<p>Contains the properties on a LU level.</p>
</td>
</tr>
<tr style="mso-yfti-irow: 1; mso-prop-change: 'Einav Velan' 20200412T1629;">
<td style="width: 119px;">
<p><strong>References Tab</strong></p>
</td>
<td style="width: 414px;">
<p>Used to configure&nbsp; the Reference Tables that are accessible from this Logical Unit.</p>
</td>
</tr>
<tr style="mso-yfti-irow: 2; mso-prop-change: 'Einav Velan' 20200412T1629;">
<td style="width: 119px;">
<p><strong>Enrichment Order Tab &nbsp;</strong></p>
</td>
<td style="width: 414px;">
<p>&middot;&nbsp;&nbsp;&nbsp; Defines the order of the Enrichment Functions&nbsp; execution by using the up and down arrows.</p>
<p>&middot;&nbsp;&nbsp;&nbsp; Only enrichment functions that are directly related to specific LU tables are included in the display.</p>
</td>
</tr>
<tr style="mso-yfti-irow: 3; mso-prop-change: 'Einav Velan' 20200412T1629;">
<td style="width: 119px;">
<p><strong>DB Objects Tab</strong></p>
</td>
<td style="width: 414px;">
<p>&middot;&nbsp;&nbsp;&nbsp; Displays the list of objects in the source database according to the DB Interface selected in the DB Connection &nbsp;field.</p>
<p>&middot;&nbsp;&nbsp;&nbsp; DB objects can be refreshed by clicking the Refresh icon adjacent to the DB Connection dropdown list.</p>
<p>&middot;&nbsp;&nbsp;&nbsp; Dragging an object to a diagram creates a new table in the schema. &nbsp;</p>
</td>
</tr>
<tr style="mso-yfti-irow: 4; mso-prop-change: 'Einav Velan' 20200412T1629;">
<td style="width: 119px;">
<p><strong>Objects Tab</strong></p>
</td>
<td style="width: 414px;">
<p>&middot;&nbsp;&nbsp;&nbsp; Displays all table objects &nbsp;defined under the LU tree that are not in the diagram.</p>
<p>&middot;&nbsp;&nbsp;&nbsp; Drag the required table into the Logical Unit diagram area to add it.</p>
</td>
</tr>
<tr style="mso-yfti-irow: 5; mso-yfti-lastrow: yes; mso-prop-change: 'Einav Velan' 20200412T1629;">
<td style="width: 119px;">
<p><strong>Diagram Outline Tab</strong></p>
</td>
<td style="width: 414px;">
<p>Displays an overview of the LU structure and enables searching for a subset of tables included in the schema.</p>
</td>
</tr>
</tbody>
</table>


### Logical Unit (LU) Schema Window Toolbar
By default, the LU Diagram window displays the following toolbar.

![image](https://user-images.githubusercontent.com/61159307/78511902-02e59480-77a9-11ea-9efc-257ac8dfebea.png)

You can customize your window by adding or deleting toolbars to/from diagram windows.

![image](https://user-images.githubusercontent.com/61159307/78574496-bcd51300-7832-11ea-8d51-45b3e1e3486d.png)

[Click for more information about Group and Ungroup SubGraph Objects.](https://github.com/k2view-academy/K2View-Academy/wiki/LU-Schema---Group-and-Ungroup-Tables)

Click for more information about Fabric Studio Diagrams Toolbars.


