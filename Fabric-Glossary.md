<table>
<tbody>
<tr>
<td width="200">
<p>Item</p>
</td>
<td width="482">
<p>Descriptions</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Digital Entity<strong>
</td>
<td width="482">
<p>A digital version of a person, place, or a thing which is usually correlated to a business entity.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Logical Unit (LU) / Logical Unit Type (LUT)<strong>
</td>
<td width="482">
<p>A Logical Unit (LU) or Logical Unit Type (LUT) is a blueprint holding a set of definitions / instructions used to create and maintain the data of a digital entity&nbsp;.</p>
<p>An LUT represents a specific logical unit schema&nbsp; / modeling.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>LU Instance (LUI)<strong>
</td>
<td width="482">
<p>Logical Unit Instance (LUI), a specific instance of a logical unit. For example, the data from a specific Customer ID.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Instance ID<strong>
</td>
<td width="482">
<p>The Instance ID is a unique digital entity identifier of each LUI. For example, Customer ID 12345 represents a specific customer of a CUSTOMER logical unit type. This ID is set as the logical unit&rsquo;s Root Table PK column.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Instance group<strong>
</td>
<td width="482">
<p>A list of Instance IDs (LUIs), used as part of a batch data extraction and transformation into Fabric. Usually constructed by a SQL query.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>LU Table<strong>
</td>
<td width="482">
<p>The basic building block of a logical unit which defines a digital entity&rsquo;s data, including columns, PKs, indexes and triggers. A logical unit may have one or many LU tables.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Root Table<strong>
</td>
<td width="482">
<p>The main table in the logical unit. Based on the table&rsquo;s primary key field/s the instance ID is derived in addition to the LU and the schema&rsquo;s relationship. Only one LU table in an LUT can be set as a Root Table.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Table population<strong>
</td>
<td width="482">
<p>Defines the data transformation and mapping rules from a source into a targeted LU table. An LU table can contain several table populations.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Source Object<strong>
</td>
<td width="482">
<p>A population rule, either a query or function, used as a source input to the LU table.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>MDB<strong>
</td>
<td width="482">
<p>Micro-database, a data lake used for the storage of each digital entity instance. An MDB is stored as an SQLite file and also as a Blob field in the Cassandra Entity table, depending on the LU Schema&rsquo;s Store property definition.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Sync<strong>
</td>
<td width="482">
<p>A process that updates / modifies the source data connected within Fabric. The Sync process executes and extracts the transformation logic of a given instance on the LU tables and also populates its data into Fabric.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Sync mode<strong>
</td>
<td width="482">
<p>The synchronization mode of an instance from source systems.</p>
<p>ON - Run the sync based on the sync method. This is the default mode.</p>
<p>OFF - Don&rsquo;t sync.</p>
<p>FORCE - Always sync.</p>
<p>The Fabric Set Sync command is used to set the Sync Mode.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Sync method<strong>
</td>
<td width="482">
<p>Defines how the Sync will be performed (sync policy):</p>
<p>&middot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; NONE - Do not sync.</p>
<p>&middot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Time Interval - Sync is performed automatically at the predefined time. Format = D.HH:DD:MM. Default = 1 Day.</p>
<p>&middot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Inherited - Each LU level inherits the sync rule of its direct parent branch. For example, the LU table population inherits from the LU table and the LU table inherits from the LUT schema.</p>
<p>&middot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Decision function - Sync is performed according to a decision function which returns a True / False Boolean parameter.</p>
<p>The Sync Method can be set on LU Schema, LU Table, or Table Population levels.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>WS<strong>
</td>
<td width="482">
<p>Web Service, a Java function that can be exposed through Fabric&rsquo;s Web Service Layer.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Common (Reference)<strong>
</td>
<td width="482">
<p>A Fabric allocated area for tables defined as Reference (metadata). These tables can be used by all LUI or within a specific LU instances. For example; the postal code of a customer&rsquo;s address.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>ETL<strong>
</td>
<td width="482">
<p>Extract Transform Load.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Data viewer<strong>
</td>
<td width="482">
<p>A Fabric Studio capability, which allows you to view the Logical Unit Instance stored in memory as a database file.</p>
<p>The Data Viewer is also used to debug LUs to improve testing and defect resolution phases.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>CQL<strong>
</td>
<td width="482">
<p>Cassandra Query Language. CQL is used by Fabric&rsquo;s Cassandra DB to query internal key spaces and tables.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>SOR<strong>
</td>
<td width="482">
<p>System of Record, refers to the source system / application. This functionality enables running a single transaction on a specific LU table of the Instance ID, or on the (common) Reference table.&nbsp;This functionality enables Fabric to become the master of the data rather than syncing data from external systems.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Distributed DB<strong>
</td>
<td width="482">
<p>A&nbsp;distributed database is&nbsp;a&nbsp;database&nbsp;that consists of two or more files located in different sites either on the same network or on entirely&nbsp; different networks. Sections of the&nbsp;database are&nbsp;stored in multiple physical locations whereby processing&nbsp;is distributed&nbsp;among multiple&nbsp;database&nbsp;nodes. This make them easy to expand and resilient. Fabric reduces greatly their processing complexity associated to their architecture &nbsp;</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Enrichment order<strong>
</td>
<td width="482">
<p>Defines the order of the Enrichment Functions &nbsp;execution. The order is set in the Logical Unit Schema&rsquo;s properties.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Lookup<strong>
</td>
<td width="482">
<p>A Lookup is an object that is added to a table population to get information from a source DB, LU table or reference table.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>translation<strong>
</td>
<td width="482">
<p>A Fabric object that transforms data from one set of valid values to another and enables the execution of various transformation rules&nbsp;.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Interfaces<strong>
</td>
<td width="482">
<p>An Interface is a data communication channel between Fabric and any external systems.</p>
<p>When multiple data sources are used by a Logical Unit, additional interfaces can be defined. The interface types are:</p>
<p>&middot;&nbsp;&nbsp;&nbsp; DB Interface - enables the connections of the Fabric server to databases like SQL Server, PostgreSQL or Oracle (data and metadata).</p>
<p>&middot;&nbsp;&nbsp;&nbsp; Non-DB Interface - used to define a connection with data provisioning systems that are not databases. For example, search engines, FTP servers or a message queue.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>database types<strong>
</td>
<td width="482">
<p>New database types can be defined without additional enhancement to the product, depending on their specifications and whether they have a &nbsp;JDBC driver. Database types that are part of the Product package can be edited or overridden, but may require customization.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Globals<strong>
</td>
<td width="482">
<p>Globals are used when a variable with the same value is required repeatedly by various Fabric objects. A Global can be defined within a shared scope or locally in the LUT.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>User Jobs<strong>
</td>
<td width="482">
<p>A Fabric mechanism that executes a light-weight function either manually or automatically using a predefined Scheduler. For example, time interval.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Parsers<strong>
</td>
<td width="482">
<p>Graphical map that defines data transformation and mapping rules from a source. For example, a DB table or Input file into&nbsp; Fabric distributed storage (Cassandra). Parsers use the same mechanism as jobs for execution which can be manual or automatic.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Execution order<strong>
</td>
<td width="482">
<p>The order that LU tables are populated in an LU Schema is defined by Fabric when the LU Schema is created. The LU Schema root table is always populated first and by default, its population order is set to 1 since it is the first one to be executed.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Query builder<strong>
</td>
<td width="482">
<p>The Query Builder is an embedded visual query building component in Fabric Studio that allows you to build complex SQL queries using a predefined Fabric interface. Basic knowledge of SQL concepts is required to use the Query Builder.</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Swagger<strong>
</td>
<td width="482">
<p>Fabric Studio supports invocation and testing of Web Services using Swagger. Swagger (Open Source under Apache License 2.0) is a specification and complete framework implementation for describing, producing, consuming, and visualizing RESTful Web Services.</p>
<p>To connect to Swagger:</p>
<p>&middot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Go to the following URL and specify the IP address of your Fabric server: http://&lt;Fabric server&gt;:3213/api</p>
<p>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; or</p>
<p>&middot;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Set the Web Service invoke path template in your User preferences - Server configuration to static/swaggerUI/dist/index.html#/&lt;CATEGORY&gt;/&lt;WS_VERB&gt;_&lt;WS_PATH&gt;</p>
</td>
</tr>
<tr>
<td width="123">
<h3><strong>Deployment<strong>
</td>
<td width="482">
<p>The action of applying the Fabric Studio component into the Fabric server (DB). A newly created Fabric component or an updated one will not be reflected in the Fabric DB until they are deployed to the Fabric Server.</p>
<p>Deployment is needed for each implementation change. For example, LU Schema definition changes, transformation rules changes to Functions, Globals and Translations.</p>
</td>
</tr>
</tbody>
</table>




### Digital Entity
A digital version of a person, place, or a thing which is usually correlated to a business entity.

### [Logical Unit (LU)](https://github.com/k2view-academy/K2View-Academy/wiki/Logical-Units-Overview) / Logical Unit Type (LUT)
A Logical Unit (LU) or Logical Unit Type (LUT) is a blueprint holding a set of definitions / instructions used to create and maintain the data of a digital entity.<br /> 
An LUT represents a specific [Logical Unit schema](https://github.com/k2view-academy/K2View-Academy/wiki/Logical-Unit-Schema-Window) / modeling.

### LU Instance (LUI)
Logical Unit Instance (LUI), a specific instance of a logical unit. For example, the data from a specific Customer ID.

### Instance ID
The Instance ID is a unique digital entity identifier of each LUI. For example, Customer ID 12345 represents a specific customer of a CUSTOMER logical unit type. This ID is set as the logical unit’s Root Table PK column.

### Instance Group
A list of Instance IDs (LUIs), used as part of a batch data extraction and transformation into Fabric. Usually constructed by a SQL query.

### LU Table 
The basic building block of a logical unit which defines a digital entity’s data, including columns, PKs, indexes and triggers. A logical unit may have one or many LU tables.

### [Root Table](https://github.com/k2view-academy/K2View-Academy/wiki/LU-Schema---Defining-the-Root-Table-and-Instances-ID-Column)
The main table in the logical unit. Based on the table’s primary key field/s the instance ID is derived in addition to the LU and the schema’s relationship. Only one LU table in an LUT can be set as a Root Table.

### Table Population
Defines the data transformation and mapping rules from a source into a targeted LU table. An LU table can contain several table populations.

### Source Object
A population rule, either a query or function, used as a source input to the LU table. 

### MDB
Micro-database, a data lake used for the storage of each digital entity instance. An MDB is stored as an SQLite file and also as a Blob field in the Cassandra Entity table, depending on the LU Schema’s Store property definition.

### Sync
A process that updates / modifies the source data connected within Fabric. The Sync process executes and extracts the transformation logic of a given instance on the LU tables and also populates its data into Fabric.

### Sync Mode
The synchronization mode of an instance from source systems.<br /> 
* ON - Run the sync based on the sync method. This is the default mode.<br /> 
* OFF - Don’t sync.<br /> 
* FORCE - Always sync.<br /> 
The Fabric Set Sync command is used to set the Sync Mode.

### Sync Method
Defines how the Sync will be performed (sync policy):<br /> 
* NONE - Do not sync.<br /> 
* Time Interval - Sync is performed automatically at the predefined time. Format = D.HH:DD:MM. Default = 1 Day.<br /> 
* Inherited - Each LU level inherits the sync rule of its direct parent branch. For example, the LU table population inherits from the LU table and the LU table inherits from the LUT schema.  
* Decision function - Sync is performed according to a decision function which returns a True / False Boolean parameter.

The Sync Method can be set on LU Schema, LU Table, or Table Population levels.

### WS
Web Service, a Java function that can be exposed through Fabric’s Web Service Layer.

### Common (Reference)
A Fabric allocated area for tables defined as Reference (metadata). These tables can be used by all LUI or within a specific LU instances. For example; the postal code of a customer’s address.

### ETL
Extract Transform Load.

### Data Viewer
A Fabric Studio capability, which allows you to view the Logical Unit Instance stored in memory as a database file.
The Data Viewer is also used to debug LUs to improve testing and defect resolution phases. 

### CQL
Cassandra Query Language. CQL is used by Fabric’s Cassandra DB to query internal key spaces and tables.

### SOR
System of Record, refers to the source system / application. This functionality enables running a single transaction on a specific LU table of the Instance ID, or on the (common) Reference table. This functionality enables Fabric to become the master of the data rather than syncing data from external systems.

### Distributed DB
A distributed database is a database that consists of two or more files located in different sites either on the same network or on entirely different networks. Sections of the database are stored in multiple physical locations whereby processing is distributed among multiple database nodes. This make them easy to expand and resilient. Fabric reduces greatly their processing complexity associated to their architecture 

### Enrichment Order
Defines the order of the Enrichment Functions execution. The order is set in the Logical Unit Schema’s properties.

### Lookup
A Lookup is an object that is added to a table population to get information from a source DB, LU table or reference table.

### Translation 
A Fabric object that transforms data from one set of valid values to another and enables the execution of various transformation rules. 

### Interfaces
An Interface is a data communication channel between Fabric and any external systems.  
When multiple data sources are used by a Logical Unit, additional interfaces can be defined.<br />  
The interface types are:
* DB Interface - enables the connections of the Fabric server to databases like SQL Server, PostgreSQL or Oracle (data and metadata).
* Non-DB Interface - used to define a connection with data provisioning systems that are not databases. For example, search engines, FTP servers or a message queue.

### Database Types
New database types can be defined without additional enhancement to the product, depending on their specifications and whether they have a  JDBC driver. Database types that are part of the Product package can be edited or overridden, but may require customization.

### Globals
Globals are used when a variable with the same value is required repeatedly by various Fabric objects. A Global can be defined within a shared scope or locally in the LUT.


### User Jobs
A Fabric mechanism that executes a light-weight function either manually or automatically using a predefined Scheduler. For example, time interval.


### Parsers
Graphical map that defines data transformation and mapping rules from a source. For example, a DB table or Input file into  Fabric distributed storage (Cassandra). Parsers use the same mechanism as jobs for execution which can be manual or automatic.

### Execution Order
The order that LU tables are populated in an LU Schema is defined by Fabric when the LU Schema is created. The LU Schema root table is always populated first and by default, its population order is set to 1 since it is the first one to be executed. 

### Query Builder
The Query Builder is an embedded visual query building component in Fabric Studio that allows you to build complex SQL queries using a predefined Fabric interface. Basic knowledge of SQL concepts is required to use the Query Builder.

### Swagger
Fabric Studio supports invocation and testing of Web Services using Swagger. Swagger (Open Source under Apache License 2.0) is a specification and complete framework implementation for describing, producing, consuming, and visualizing RESTful Web Services.<br /> 
To connect to Swagger:
* Go to the following URL and specify the IP address of your Fabric server: http://<Fabric server>:3213/api 
       **or** 
* Set the Web Service invoke path template in your User preferences - Server configuration to static/swaggerUI/dist/index.html#/<CATEGORY>/<WS_VERB>_<WS_PATH>

### Deployment
The action of applying the Fabric Studio component into the Fabric server (DB). A newly created Fabric component or an updated one will not be reflected in the Fabric DB until they are deployed to the Fabric Server.
Deployment is needed for each implementation change. For example, LU Schema definition changes, transformation rules changes to Functions, Globals and Translations.





















