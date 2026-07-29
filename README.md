
📊 Data Loading, Transformation & Modeling

Data Loading

- Imported the dataset into Power BI Desktop.
- Verified successful loading of data in the Power Query Editor.

Data Type Validation

The following column data types were reviewed and standardized:

Text
- Customer ID  
- Gender  
- Country  
- State  
- Funnel Stage  
- Product Category  
- Product Name  
- Sales Channel  
- Campaign Source  
- Return Flag  
- Return Reason  

Whole Number
- Age  
- Units Sold  
- Discount (%)  

Date
- Date  

Currency
- Unit Price  
- Cost Price  

Calculated Columns

The following calculated columns were created to support analysis:

Sale Price
- Computed by applying the discount to the Unit Price and multiplying by Units Sold.

text
Sale Price = (Unit Price * (1 - Discount (%) / 100)) * Units Sold


Profit/Loss
- Computed by subtracting total cost from the Sale Price.

text
Profit/Loss = Sale Price - (Cost Price * Units Sold)


Both calculated columns were formatted as **Currency**.

Data Modeling

A relationship was established between the tables as follows:

| From Table          | To Table       | Relationship       | Key         |
|---------------------|----------------|--------------------|-------------|
| Sales_Transactions  | Customer_Info  | Many-to-One (*:1)  | Customer ID |

This relationship enables accurate filtering, aggregation, and customer-level insights across the Power BI report.

