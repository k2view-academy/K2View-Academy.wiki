### How do I Define the Root Table and Instances ID Column in an LU Schema?
Tables in a Logical Unit schema are displayed according to hierarchy, where all tables are related to the same root table.  
When creating a logical unit using the Auto Discovery Wizard, the root table is defined according to the selected root table in the Wizard. 
If you are not using the [Auto Discovery Wizard](https://github.com/k2view-academy/K2View-Academy/wiki/Auto-Discovery-Wizard), do the following:
1. Go to the **Project Tree**, select the **Logical Unit** and double click the **Schema** to open the **Logical Unit** screen.
2. Create the **LU table** and add the **table** to the **LU schema**.
3. Right click the **table header** and then click **Set as:** **Root**.
4. Double click the **table header** of the **root table** and then edit the **table settings**.
5. Click the **Instance PK Column** settings, and then click the **table column** defining the **main identifier** of the table.

**NOTE**

In the **Input Arguments** of the root table only one field can be defined as **True**. This field is populated by the **[Instance ID](https://github.com/k2view-academy/K2View-Academy/wiki/Building-an-LU-Hierarchy---Linking-Table-Populations)**. 

[Click for more information about the Auto Discovery Wizard.](https://github.com/k2view-academy/K2View-Academy/wiki/Auto-Discovery-Wizard)

Click for more information about creating LU tables.

Click for more information about [Adding](https://github.com/k2view-academy/K2View-Academy/wiki/Adding-a-Table-to-the-LU-Schema) / [Deleting](https://github.com/k2view-academy/K2View-Academy/wiki/LU-Schema---Deleting-a-Table-from-the-LU-Schema) a Table to / from an LU Schema.

[Click for more information about building LU Hierarchy and Linking Table Populations.](https://github.com/k2view-academy/K2View-Academy/wiki/Building-an-LU-Hierarchy---Linking-Table-Populations)
