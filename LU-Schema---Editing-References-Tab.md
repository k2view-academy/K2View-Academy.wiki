## What are Reference Tables?
Fabric enables creating reference tables which can be used by all Logical Units in the same project.
A reference table typically contains metadata that is referenced by different instances of a specific LU or by instances from different LU or by web services within the same project. For example, a postal-code table that identifies the postal code of customer addresses in many different applications. 

## LU Schema - Reference Tab
The Reference tab displays a list of the reference (common) tables defined in a project. You can check one or several reference tables in the Reference tab to verify they are synchronized when Fabric synchronizes the LU instance.  

Click for more information about Reference Tables.

## How Do I Edit a Reference Tab? 
1. Open the **LU Schema Window** and click the **References tab** to display the **reference tables** list. 
1. Check the **reference table** to create a **Lookup object** in the **reference table** in the **LU population**.

**Notes** 
* A table must be checked to enable the Lookup option. 
* A reference table can be accessed using code (for example- function) also when the table is not checked in the References tab. 
* It is recommended to limit the number of checked reference tables in the Reference Tab to avoid a massive sync of the reference tables when synchronizing the LU instance and as a result, slow the sync of the LU instance.

Click for more information about using Lookup Objects in a Table Population.
