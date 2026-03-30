#  Power BI 

## Views in Power BI

### 1. Table View
- Displays data in a tabular format (rows & columns)
- Used to inspect raw data
- Helps validate data after loading

---

### 2. Report View
- Main canvas to create visualizations
- Used for building:
  - Charts
  - Tables
  - Cards
  - Slicers
- Supports drag-and-drop functionality

---

### 3. Model View
- Shows relationships between tables
- Used for:
  - Managing relationships
  - Designing data models
- Provides a visual representation of table connections

---

### Power Query Editor
- Used for data transformation and cleaning
- Works before loading data into Power BI
- Common operations:
  - Remove duplicates
  - Filter rows
  - Rename columns
  - Change data types
  - Merge & append tables

> Also known as ETL layer (Extract, Transform, Load)

---

## Data Modeling

### Cardinality

#### 1. One-to-One (1:1)
- Both tables contain unique values
- No duplicates in the related column

**Example:**
- Employee Table ↔ Employee Details Table

---

#### 2. One-to-Many (1:M)
- One table has unique values
- Other table contains duplicate values

**Example:**
- Customer Table (unique CustomerID)
- Orders Table (multiple records per customer)

> Most commonly used relationship

---

#### 3. Many-to-Many (M:M)
- Both tables contain duplicate values
- Can create ambiguity if not handled properly

**Example:**
- Students ↔ Courses

---

### Active vs Inactive Relationship

#### Active Relationship
- Default relationship used in calculations
- Represented by a solid line in Model View
- Only one active relationship allowed between two tables

---

#### Inactive Relationship
- Not used by default
- Represented by a dotted line
- Can be activated using DAX:

```DAX
USERELATIONSHIP(column1, column2)
```

####  Merging Tables - Join Types
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)
![alt text](image-4.png)
![alt text](image-5.png)
![alt text](image-6.png)


#### DAX (Data Analysis Expressions)
- Formula language used in Power BI
    Used for:
    - Calculations
    - Measures
    - Calculated Columns
    - Calculated Tables
```bash
# Measure
Total_Sales = SUM(Sales[Amount])

# Calculated Column
Full_Name = Customers[FirstName] & " " & Customers[LastName]

# With Filter
High_Sales = CALCULATE(SUM(Sales[Amount]), Sales[Amount] > 1000)

# Works on columnar data
Supports aggregation (SUM, COUNT, AVERAGE)
Context-based (Row Context & Filter Context)
Similar to Excel formulas but more powerful
```
### Languages Used in Power BI
- DAX
   - Used for calculations and business logic
- M Language (Power Query)
   - Used for data transformation (ETL)
    ```bash  
    Example:
    Table.SelectRows(Source, each [Sales] > 1000)
    ```
- SQL
  - Used for data extraction from databases
Helps filter data at source level


## Power BI: Web vs Desktop


**Power BI Service (Web)** is a cloud-based platform by Microsoft used to:
- Share reports and dashboards
- Collaborate with teams
- Access reports from anywhere via browser

-  It is hosted on cloud and accessed through browser (no installation needed)

---



| Feature | Power BI Desktop | Power BI Service (Web) |
|--------|----------------|------------------------|
| Installation | Required | Not required |
| Usage | Report development | Sharing & collaboration |
| Data Modeling | Full support | Limited |
| DAX Creation | Yes | Limited |
| Data Transformation | Full (Power Query) | Limited |
| Access | Local machine | Anywhere (browser) |
| Sharing | Manual export | Easy sharing & dashboards |
| Scheduling Refresh | Not available | Available |
| Collaboration | No | Yes |

---



Power BI Desktop → Create Report → Publish → Power BI Service → Share & Monitor






