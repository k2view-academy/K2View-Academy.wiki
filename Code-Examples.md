### Example of Using a Translation in a Fabric Function

1.	Create a **Translation**.

2.	Create the **Function** that uses the **Translation**:\
 if (fabricErrorID != null) {
	Map <String,String> rs = getTranslationValues("trnApplicationErrorList",new Object[]{fabricErrorID});
	result.put("p_errno", rs.get("ErrorID"));
	result.put("p_message", rs.get("ErrorMsg"));
}

Click **fnErrorCheck.java** to open an example of a Fabric Java function that retrieves the Translation’s Output values based on the Input value using the getTranslationValues built-in function.  

### Example of Using a Translation in a Population
 
1.	Create a **Translation**.
2.	Create a **Table Population** that uses the **Translation** to transform data from one set of values to another.

This example displays how to apply the Data Transformation Rule in a Table Population. The Translation **trnOrderType** defines a list of Input / Output combinations. When the target table is populated, Fabric populates the **ORDER_TYPE ** in the target table’s **ORDERS** column using the **trnOrderType** Translation and a value in the **query_public_orders.order_type** source field.

### Example of Using a Translation with Type = SQL
  
1.	Create a **Translation** where an **Output** column’s **Type = SQL**.


2.	Do the following:\
    a. In the **SQL** column, add SQL queries and then validate each query in the column by clicking the adjacent **SQL** icon.\
    b. Populate other Translation data as needed


3.	Create a function that uses this Translation to execute the relevant SQL query.\
 
```java Map<String, Map<String, String>> tranData = getTranslationsData("trnCheckAnalysisQueries");

if(tranData.size() > 0) {
	// do something
}```


Click **fnEnrichment_CUSTOMER.java**  to open an example of a Fabric Java function that retrieves Translation Output values based on the Input value using the **getTranslationsData** built-in function.

